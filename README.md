# Launch Render Remote — Distributed Blender Rendering

Render Remote offloads rendering from one Blender instance (the **source**) to another Blender instance on the same local network (the **target**), syncing the project and its dependencies, running the render remotely, and streaming the output back.

Render Remote was originally a feature inside [Launch Render Kit](https://github.com/jeinselen/Blender-RenderKit) and is now a stand-alone extension. The codebase is largely generated, and should not be explicitly trusted. Use at your own risk and only on a safe local network.

## Features:

- ### Network Discovery

  - Automatically discovers other Blender instances running Render Remote on the local network, or connect manually by IP address and port

- ### Sorta-Secure Connections

  - Connections are authenticated with a shared passcode (PBKDF2 challenge/response) and are restricted to LAN addresses only (loopback, private, and link-local ranges)
  - Blender stores protected passwords as plain text, so this is more about the formality than real security

- ### Project Sync

  - Scans the current project for its file dependencies, warns about external or missing references, and syncs everything inside the project folder to the target's local cache

- ### Remote Rendering

  - Starts a render on the target machine and monitors progress, then syncs rendered output back to the source
  - Additional files generated during and after rendering, such as FFmpeg outputs from a rendered sequence, will most likely fail to transfer back, but it tries

- ### Source / Target Modes

  - Each machine can act as a render source or a render target; the mode is stored per-host and does not modify your .blend files
  - Source/Target mode and project files are stored in a location specified in the extension preferences

## Preferences:

- **Cache Directory** — local directory where synced remote projects and outputs are stored
- **Panel Category** — the 3D View sidebar tab the Remote Render panel appears in (leave empty to hide it)
- **Authentication Passcode** — global passcode required for other machines to connect to this computer
- **Discovery / Communication Ports** — UDP discovery and TCP communication ports (defaults 5001 / 5002)
- **Allow Embedded Scripts on Remote Renders** — security-sensitive; when enabled, auto-executing Python embedded in received .blend files will run on this computer. Leave disabled unless you fully trust every peer

## Permissions:

- **Network** — discovery and render coordination with other Blender instances on the LAN
- **Files** — caching synced project files and receiving rendered output



## Installation via Extensions Platform:

- Go to Blender Preferences > Get Extensions > Repositories > **＋** > Add Remote Repository
- Set the URL to `https://jeinselen.github.io/Launch-Blender-Extensions/index.json`
- Enable `Check for Updates on Start`
- Filter the available extensions for "Launch" and install as needed



## Installation via Drag-and-Drop:

- Click and drag one of the file links from the [repository list page](https://jeinselen.github.io/Launch-Blender-Extensions/) into Blender



## Installation via Download:

- Download the extension .zip file
- Drag-and-drop the file into Blender



These latter two methods will not connect to the centralised repository here on GitHub and updates will not be automatically available. If you don't need easy updates, don't want GitHub servers to be pinged when you start up Blender, or would just like to try some extensions without adding yet another repository to your Blender settings, this is the option for you.



## Notes:

Software is provided as-is with no warranty or provision of suitability. These are internal tools and are shared because we want to support an open community. Bug reports are welcomed, but we cannot commit to fixing or adding features. Not all features may be actively maintained, as they're updated on an as-needed basis.
