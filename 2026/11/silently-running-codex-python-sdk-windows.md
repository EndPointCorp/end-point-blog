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

The SDK starts `codex app-server --listen stdio://` and exchanges JSON-RPC messages with it over standard input and output. It also reads standard error through a separate pipe. So what was the console window for?

On Windows, a console program normally inherits its parent's console. If you run a Python script from a terminal, there's already a console to share. If you run the same script with `pythonw.exe`, the parent has no console, and Windows can open one for the child. Redirecting the child's output changes where the text goes. It doesn't decide whether Windows creates a console.

When you control the launch, you can pass [`creationflags=subprocess.CREATE_NO_WINDOW`](https://docs.python.org/3/library/subprocess.html#subprocess.CREATE_NO_WINDOW) to `Popen()`. The child can still use all three pipes. For the app server, [this flag alone prevents Windows from opening a console window](https://learn.microsoft.com/en-us/windows/win32/procthread/process-creation-flags). There's no need to set `SW_HIDE` as well.

In `openai-codex` 0.170.0, [`CodexClient.start()`](https://github.com/openai/codex/blob/rust-v0.170.0/sdk/python/src/openai_codex/client.py#L242-L281) calls `subprocess.Popen()` directly. `CodexConfig` lets me change the executable and its arguments, but it has no option for Windows process creation flags.

### Giving one function its own globals

One way to get the flag into that call is to monkeypatch `subprocess.Popen` with a wrapper. But even if I restored the original as soon as `start()` returned, another thread could launch an unrelated program while the wrapper was in place.

Instead, I took advantage of how Python looks up the name `subprocess`. A function defined in Python has a [`__globals__` attribute](https://docs.python.org/3/reference/datamodel.html#function.__globals__) that points to the dictionary where it looks up global names. With [`types.FunctionType`](https://docs.python.org/3/library/types.html#types.FunctionType), I can reuse the code from `start()` and give the new function its own copy of that dictionary.

Here's a simplified version of my workaround. Save it as `windows_process.py`.

```python
import os
import subprocess
from types import FunctionType, SimpleNamespace

from openai_codex.client import CodexClient


def background_popen(*args, **kwargs):
    flags = kwargs.get("creationflags", 0)
    kwargs["creationflags"] = flags | subprocess.CREATE_NO_WINDOW
    return subprocess.Popen(*args, **kwargs)


class BackgroundCodexClient(CodexClient):
    def start(self):
        if os.name != "nt":
            return super().start()

        original = CodexClient.start
        bindings = original.__globals__.copy()
        bindings["subprocess"] = SimpleNamespace(
            PIPE=subprocess.PIPE,
            Popen=background_popen,
        )
        launch = FunctionType(original.__code__, bindings)
        return launch(self)
```

Why replace the whole `subprocess` entry? The copy of the dictionary is shallow. If I wrote `bindings["subprocess"].Popen = background_popen`, I'd still be changing the shared module. The `SimpleNamespace` gives this version of `start()` the two attributes it uses, `PIPE` and `Popen`, without changing the module.

`FunctionType` returns an unbound function, so I pass it the client instance explicitly. When `launch(self)` reaches `subprocess.Popen()`, it calls `background_popen()`. That function looks up `subprocess` in `windows_process.py`, so it calls the real `Popen()` with the extra flag. There's nothing to restore, even if the launch fails.

### Checking that the server started

A script run with `pythonw.exe` can fail without showing you a traceback. To tell a successful launch from a silent failure, we can log the result of the app server's initialization handshake. This check doesn't send a prompt.

Save this as `check_codex.py` next to `windows_process.py`.

```python
import logging
import sys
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
except Exception:
    logging.exception("Codex startup failed")
    raise
else:
    logging.info("%s initialized", client_type.__name__)
```

Open PowerShell in that directory and run the following commands with Python 3.10 or later.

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

The first run uses the SDK's original client. The second uses the subclass. On a machine that exhibits the problem, you should see a console window only during the first run.

Look for `CodexClient initialized` and `BackgroundCodexClient initialized` in the log. In both cases, entering the `with` block starts the process, `initialize()` waits for the server to reply, and leaving the block closes the client.

### What to check when upgrading

This workaround depends on the implementation of the low-level `CodexClient`. The [high-level `Codex()` constructor](https://github.com/openai/codex/blob/rust-v0.170.0/sdk/python/src/openai_codex/api.py#L78-L92) creates its own client, so simply importing the subclass won't change its behavior.

Before upgrading, check that `start()` still takes only `self` and calls `subprocess.Popen()` directly. If the launch moves into a helper function, that helper will look up `subprocess` in its own globals. If the SDK adds a supported way to pass creation flags, I'll use that and drop the subclass.

The flag applies to the app server process. If a window appears later, when Codex runs a command, check which executable opened it. That's a separate launch.
