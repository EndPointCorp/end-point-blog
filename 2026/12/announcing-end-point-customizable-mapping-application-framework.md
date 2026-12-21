---
author: "Alejandro Ramon"
title: "Announcing End Point’s Customizable Mapping Application Framework"
description: "A simple, easy-to-host, modular mapping application framework built with MapLibre, React, and Supabase, with a demo of Broadway shows in Midtown Manhattan you can try."
featured:
  endpoint: true
  image_url: /blog/2026/12/announcing-end-point-customizable-mapping-application-framework/cover.webp
date: 2026-12-21
github_issue_number: 2216
tags:
- gis
- maps
- react
- javascript
- aws
- visionport
---

![A layered rocky mountain with patches of snow under a clear blue sky, rising above slopes covered in bare winter shrubs, with a snow-covered peak behind it.](/blog/2026/12/announcing-end-point-customizable-mapping-application-framework/cover.webp)

<!-- Photo by Zed Jensen, 2022. -->

Many of the software solutions End Point has developed over the years fit into two categories: custom applications tailored to specific client needs, and GIS and mapping solutions centered around VisionPort. Earlier this year, a new client of ours requested a project that was both: a custom mapping application. The result is a software framework that is simple, easy to host, and modular, so we can reuse it for other client needs — which came in handy recently for an ongoing project.

To illustrate the application’s ease of use, we created a [demo app](https://d1iiqc6oebaf6r.cloudfront.net/) that you can try out. More information on the demo app can be found at the bottom of this post.

In this article we explain the overall framework, our approach, and the insights gained from our work.

### Project Overview

The client approached us with a vision in mind: a platform to visualize and interact with various locations they manage, complete with detailed data overlays. Initially, we considered building on [VisionPort](https://www.visionport.com/) for this project, but quickly decided that the better approach was to create a simpler, streamlined custom solution we could quickly deploy and manage.

### The Technology Stack

To meet our client’s needs, we crafted a solution using several key technologies:

* **MapLibre**: While Mapbox GL JS was a potential option, we chose [MapLibre](https://maplibre.org/) because it’s flexible and open-source, and would let us extensively customize the map experience. MapLibre provided an ideal balance of features and adaptability.
* **React**: The front end was developed using React, which enabled dynamic interaction with the map and seamless integration with data sources.
* **Supabase**: [Supabase](https://supabase.com/) is a robust backend solution with built-in authentication and edge functions for handling data updates efficiently.

### Implementation Details

**Data Handling:** Our original client was using [Smartsheet](https://www.smartsheet.com/) as a data repository for their information. We tailored the application to fetch data from Smartsheet and update the Supabase Postgres tables every five minutes using Supabase's edge functions. This setup ensures that the application displays the latest data without relying on Smartsheet's API for real-time access, which we determined could pose a security risk.

**Mapping Features:** Our MapLibre-based application allows users to interact with map points, and displays detailed information for each selected point. Users can choose data filters and the map dynamically adjusts to show, for example, aggregated data views such as average or total metrics. The frontend filters and other map information were developed alongside the client and to their specifications.

**Hosting and Deployment:** We host the application on AWS CloudFront, with static assets stored in S3. Continuous integration is handled through GitLab CI, ensuring seamless updates and deployments. Users log in at a custom URL, and maintenance and hosting are cheap.

### Challenges and Solutions

One of the primary challenges was to manage image assets for map markers. The client wanted each location pin’s (e.g. a point on the map) icon to be that of the logo of the owner of the address in question. They also wanted to be able to change the pin icon when the owner of the space changed. These logos were uploaded to the client’s data repository and linked to the proper owner in their data tables.

We preloaded these images to create a texture atlas that enabled efficient rendering and interactions on the client side application. This approach ensures synchronous image loading, and allows the user to dynamically update the owner in the repository to see changes on the map.

### Flexibility and Future Applications

While we developed this architecture to meet our client’s specific vision, we can adapt the framework for other clients and projects. Because we designed the app using modular, open-source components, we can quickly tailor similar applications for different data sources and user requirements. This came in handy when we recently began work on a new custom mapping application, which we hope to share more information about soon.

Our work on this project highlights the value of good design in custom solutions not only for meeting specific project objectives, but for creating flexible frameworks and tools that can satisfy a range of use cases. We are excited to continue developing this platform, and to see how future iterations can help other clients!

### Demo

You can access our demo [here](https://d1iiqc6oebaf6r.cloudfront.net/) to visualize what a mapping application might look like. The demo application is a very simple demonstration, but serves as an example of how a custom application could operate and perform.

![The mapping demo app showing an angled street map of Midtown Manhattan with Broadway show posters pinned at their theaters, a Filters panel on the left with show name, theater, price, and star rating filters, and a Data sidebar on the right listing shows with their theater, price, address, and rating.](/blog/2026/12/announcing-end-point-customizable-mapping-application-framework/demo-app.webp)

When you first load the site, you should see a view of Midtown Manhattan, NYC, with a number of pins and thumbnails of Broadway shows. On the right is a sidebar titled “Data”, and on the upper left is a “Filters” menu. Select any Broadway Show from the sidebar to fly to that point on the map, or select a show on the map to highlight the info card in the sidebar. Search for a show name, theatre name, or change the values in the sliders to filter the shows on the map. Left click and drag the mouse to pan, or right click and drag to tilt and rotate. Use the scroll wheel to zoom in and out.

If you are interested in a customized mapping application as we described, please contact us via [our contact form](/contact/), or at [ask@endpointdev.com](mailto:ask@endpointdev.com).
