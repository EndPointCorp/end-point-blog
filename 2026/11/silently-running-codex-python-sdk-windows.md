---
author: "Constante “Tino” Gonzalez"
title: "Preventing Windows console pop-ups in the Codex Python SDK"
date: 2026-11-19
description: "How to pass CREATE_NO_WINDOW to the Codex app server without changing how other Python code launches subprocesses."
featured:
  image_url: /blog/2026/11/silently-running-codex-python-sdk-windows/cover.webp
tags:
- python
- artificial-intelligence
- windows
- programming
---

![A red rock overhang frames a valley and steep cliffs under a clear blue sky.](/blog/2026/11/silently-running-codex-python-sdk-windows/cover.webp)

I wrote a Python program that waits for messages and wakes up a Codex session when there's work to do. On Windows, I could tell when it started the Codex app server without looking at the logs. A black console window would pop up in front of whatever I was working on.

I knew how to prevent that when I called Python's `subprocess.Popen()` myself. The catch was that the [Codex Python SDK](https://pypi.org/project/openai-codex/0.170.0/) was making that call for me.

### Why piping the output didn't help

By default, the SDK starts `codex app-server --listen stdio://` and exchanges JSON-RPC messages with it over standard input and output. It also reads standard error through a separate pipe. So what was the console window for?

On Windows, a console program normally inherits its parent's console. If you run a Python script from a terminal, there's already a console to share. If you run the same script with `pythonw.exe`, the parent has no console, and Windows can open one for the child. Redirecting the child's output changes where the text goes. It doesn't decide whether Windows creates a console.

When you control the launch, you can pass [`creationflags=subprocess.CREATE_NO_WINDOW`](https://docs.python.org/3/library/subprocess.html#subprocess.CREATE_NO_WINDOW) to `Popen()`. The child can still use all three pipes. For the app server, [this flag alone prevents Windows from opening a console window](https://learn.microsoft.com/en-us/windows/win32/procthread/process-creation-flags). There's no need to set `SW_HIDE` as well.

### What changed on December 27

In `openai-codex` [0.170.0](https://github.com/openai/codex/blob/rust-v0.170.0/sdk/python/src/openai_codex/client.py#L242-L281) and [0.180.0](https://github.com/openai/codex/blob/rust-v0.180.0/sdk/python/src/openai_codex/client.py#L242-L281), `CodexClient.start()` calls `subprocess.Popen()` directly. My first workaround changed how `start()` looked up `subprocess`.

On December 27, 2026, OpenAI merged [pull request #71105](https://github.com/openai/codex/pull/71105) into `main`. It added support for custom connections and moved the local `Popen()` call into a static method, [`CodexClient._launch_local()`](https://github.com/openai/codex/blob/56706f727ecafdd39961fd98bf3c2bc76be74763/sdk/python/src/openai_codex/client.py#L388-L426). The default launch still omits `CREATE_NO_WINDOW`, and `CodexConfig` still has no setting for Windows process creation flags.

With that change, my original subclass could still start the server and complete the handshake, yet the window could come back. The reason is that `_launch_local()` looks up `subprocess` in its own globals. It never sees the replacement I gave `start()`.

### One workaround for both SDK versions

One way to get the flag into that call is to monkeypatch `subprocess.Popen` with a wrapper. But even if I restored the original as soon as `start()` returned, another thread could launch an unrelated program while the wrapper was in place.

I only need to change how one function looks up `subprocess`. Each Python function has a [`__globals__` attribute](https://docs.python.org/3/reference/datamodel.html#function.__globals__) that points to the dictionary where it looks up global names. With [`types.FunctionType`](https://docs.python.org/3/library/types.html#types.FunctionType), I can reuse the code of whichever function calls `Popen()` and give it a separate dictionary.

Here's how I handle both SDK layouts in `windows_process.py`.

```python
import os
import subprocess
from types import FunctionType, SimpleNamespace

from openai_codex.client import CodexClient


def background_popen(*args, **kwargs):
    flags = kwargs.get("creationflags", 0)
    kwargs["creationflags"] = flags | subprocess.CREATE_NO_WINDOW
    return subprocess.Popen(*args, **kwargs)


def without_console(original):
    if os.name != "nt":
        return original

    bindings = original.__globals__.copy()
    bindings["subprocess"] = SimpleNamespace(
        PIPE=subprocess.PIPE,
        Popen=background_popen,
    )
    return FunctionType(original.__code__, bindings)


class BackgroundCodexClient(CodexClient):
    if hasattr(CodexClient, "_launch_local"):
        _launch_local = staticmethod(without_console(CodexClient._launch_local))
    else:
        start = without_console(CodexClient.start)
```

Why replace the whole `subprocess` entry? The copy of the dictionary is shallow. If I wrote `bindings["subprocess"].Popen = background_popen`, I'd still be changing the shared module. The `SimpleNamespace` supplies the two attributes both launchers use. It keeps the original `PIPE` and substitutes `background_popen` for `Popen`. The wrapper looks up `subprocess` in `windows_process.py`, so it calls the real `Popen()`.

The `hasattr()` check runs once, when Python defines the subclass. If the SDK launches the server in `start()`, Python binds the replacement to the client and passes `self`. If the SDK has `_launch_local()`, I leave `start()` alone and use `staticmethod()` to keep Python from passing an extra argument to the helper.

The helper's signature has already changed once. The December 27 merge called `self._launch_local(config)`. A [later revision](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/sdk/python/src/openai_codex/client.py#L424) calls `self._launch_local(config, env)`. Reusing the installed function's code lets the SDK supply the arguments in both cases.

### Checking that the server started

A script run with `pythonw.exe` can fail without showing you a traceback. To tell a successful launch from a silent failure, we can log the result of the app server's initialization handshake. This check doesn't send a prompt.

Save this as `check_codex.py` next to `windows_process.py`.

```python
import logging
import sys
import time
from pathlib import Path

logging.basicConfig(
    filename=Path(__file__).with_suffix(".log"),
    level=logging.INFO,
    format="%(asctime)s %(message)s",
)

try:
    from openai_codex.client import CodexClient
    from windows_process import BackgroundCodexClient

    client_type = CodexClient if "--stock" in sys.argv else BackgroundCodexClient
    with client_type() as client:
        client.initialize()
        time.sleep(3)  # Keep the server open long enough to spot a window.
except Exception:
    logging.exception("Codex startup failed")
    raise
else:
    logging.info("%s initialized", client_type.__name__)
```

To reproduce the test with 0.170.0, open PowerShell in that directory and run these commands with Python 3.10 or later.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install openai-codex==0.170.0

$run = @{
    FilePath = ".\.venv\Scripts\pythonw.exe"
    WorkingDirectory = $PWD.Path
    Wait = $true
}
Start-Process @run -ArgumentList "check_codex.py --stock"
Start-Process @run -ArgumentList "check_codex.py"
Get-Content .\check_codex.log -Tail 2
```

The first run uses the original client. The second uses the subclass. Look for `CodexClient initialized` and `BackgroundCodexClient initialized` in the log. Entering the `with` block starts the process, `initialize()` waits for a reply, and leaving the block closes the client.

In my Windows test with 0.170.0, both clients initialized. I counted one new console window with the stock client and none with the original `start()` workaround. The log alone can't tell you that, which is why I keep each server open for three seconds.

To exercise the `_launch_local()` path, use the [SDK source checkout instructions](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/sdk/python/docs/getting-started.md#developing-from-this-repository). Point `$run.FilePath` at that checkout's `sdk\python\.venv\Scripts\pythonw.exe` and repeat the two `Start-Process` commands. Installing 0.180.0 still exercises the `start()` path.

### When to use `transport_factory`

The December 27 merge also added [`CodexConfig(transport_factory=open_connection)`](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/sdk/python/docs/api-reference.md#connecting-to-a-separately-managed-app-server). This option is available in the linked source revision. Neither 0.170.0 nor 0.180.0 accepts it.

I'd consider it if my application already managed the app server. The SDK calls `open_connection()` with no arguments and expects a dedicated connection with `send()`, `recv()`, and `close()` methods.

Your factory can connect to a running server or launch one itself. If you launch it, you can pass `CREATE_NO_WINDOW` directly to `Popen()` and skip the subclass. Your code then owns the pipes and process cleanup. Leave local launch options such as `codex_bin`, `cwd`, and `env` out of `CodexConfig` when supplying a factory.

If your application handles approvals, there's another consideration. On custom connections, the SDK declines requests for permission to run commands or change files.

### What to check when upgrading

I use the subclass because I want the SDK to manage the local process and its pipes. That choice ties my code to the SDK's implementation. When upgrading, check which function calls `Popen()` and which attributes it reads from `subprocess`. The two-argument `FunctionType` call above also assumes the launcher has no default arguments or closure.

The [high-level `Codex()` constructor](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/sdk/python/src/openai_codex/api.py#L270-L285) creates its own client, so importing the subclass alone won't change its behavior.

The flag applies to the app server process. If a window appears later, when Codex runs a command, check which executable opened it. That's a separate launch.
