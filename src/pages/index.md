---
title: WebXR on Node.js
description: WebXR-style Babylon.js code running in Node.js, rendered through OpenXR (Monado) and streamed to a standalone headset with WiVRn.
---

# WebXR on Node.js

In short, you write ordinary Babylon.js/WebXR code in TypeScript or JavaScript. It runs on your desktop
as a native OpenXR application with full access to the desktop GPU, the file system and npm. The headset
only displays the stream.

Technically, WebXR-style code (Babylon.js) running in Node.js, rendered through OpenXR (Monado runtime),
and streamed to a standalone headset with WiVRn.

### Stack for building and debugging VR/AR applications on a Linux desktop

- Your TypeScript/JavaScript application running inside Node.js
- **[Babylon.js](https://www.babylonjs.com/)** as framework to abstract away technical details and use WebXR in TypeScript applications
- **[IWER](https://meta-quest.github.io/immersive-web-emulation-runtime/)** as WebXR layer
- **[Node.js](https://nodejs.org)** as runtime environment running on Linux
- **[Koffi](https://koffi.dev/)** as way to enable binding for WebGL2, WebGPU
- **[Dawn](https://dawn.googlesource.com/dawn)** (patched) as necessary step to efficiently use WebGPU
- **[Monado](https://monado.dev/)** runtime as OpenXR runtime
- **[WiVRn Server](https://github.com/WiVRn/WiVRn)** as OpenXR compatible streaming solution
- **[WiVRn Android](https://github.com/WiVRn/WiVRn)** as OpenXR streaming client (on VR Headset)


## Sample

A 360° photo of the stack running. Drag to look around, or press the VR button to view it in a headset.

<iframe
  src="/vr/node-openxr-sample.html"
  title="Node.js OpenXR sample, 360° photo"
  allow="xr-spatial-tracking; fullscreen"
  style={{width: '100%', aspectRatio: '16 / 9', border: 0, borderRadius: 8}}
/>

[Open full screen](pathname:///vr/node-openxr-sample.html) (best in a headset browser) · [Full-resolution photo, 8192×4096](pathname:///img/node-openxr-sample-8k.jpg)

## Run on VR headset and Linux Desktop

- **[WiVRn Client](https://github.com/wlx-team/wayvr)** on VR headset as OpenXR streaming client
- Linux desktop with a Vulkan-capable GPU and drivers ((Tested on Linux Mint 22.3 Cinnamon 64-bit).
- **[WiVRn Server](https://github.com/WiVRn/WiVRn)** server (with embedded Monado OpenXR runtime) on the desktop and client on the headset. WiVRn ships its own Monado-based OpenXR runtime. Hardware encoding: NVENC (NVIDIA), VA-API (AMD/Intel), Vulkan Video on newer versions; software x264 as a fallback.
- **[WayVR](https://github.com/wlx-team/wayvr)** (optional), for desktop windows and overlays inside VR next to the application.
- Node.js 24 LTS (tested with v24.22.0).

## Debug without VR headset on Linux Desktop (physical machine or VM)

- Linux desktop with a Vulkan-capable GPU and drivers (Tested on Linux Mint 22.3 Cinnamon 64-bit running on QEMU/KVM VM, Display Spice, Video VirtIO with 3D acceleration enabled)
- **Standalone [Monado OpenXR runtime](https://monado.dev/)**
- For headset-free testing with the remote driver (optional, controlled by [node-openxr-monado-remote](https://github.com/kirknock/node-openxr-monado-remote)).
- Node.js 24 LTS (tested with v24.22.0).

Everything can run in a VM, but expect low performance unless you use GPU passthrough.
Monado OpenXR runtime can run without hardware. Its remote driver exposes a virtual HMD and controllers whose poses and
inputs are set by a client connected to `127.0.0.1`. Monado's own GUI and [remote-mndset](https://github.com/kwahoo2/remote-mndset)
are such clients, and so is our [node-openxr-monado-remote](https://github.com/kirknock/node-openxr-monado-remote), which works from a web browser.

## Packaging

- The standard approach to packaging any Linux desktop application applies
- In most cases your application can be packaged as an AppImage


### Core NPM modules

Latest version: 0.3.9

| Module                                                           | Purpose |
|------------------------------------------------------------------|---|
| [node-openxr-core](https://github.com/kirknock/node-openxr-core) | OpenXR session, frame loop and input bindings for Node.js. It exposes them as a WebXR-compatible `navigator.xr`, built on [IWER](https://github.com/meta-quest/immersive-web-emulation-runtime) (Immersive Web Emulation Runtime). |
| [node-openxr-webgl](https://github.com/kirknock/node-openxr-webgl)                                            | WebGL2 context for Babylon.js, backed by native OpenGL/OpenXR calls through [koffi](https://koffi.dev/) (FFI). |
| [node-openxr-dawn](https://github.com/kirknock/node-openxr-dawn)                                             | Patched build of [Dawn](https://dawn.googlesource.com/dawn), Google's native WebGPU implementation. |
| [node-openxr-webgpu](https://github.com/kirknock/node-openxr-webgpu)                                           | WebGPU device for Babylon.js on top of Dawn, connected through koffi. |
| [node-openxr-babylonjs](https://github.com/kirknock/node-openxr-babylonjs)                                        | Glue that lets Babylon.js and its WebXR experience helpers run inside Node.js. |

Two rendering backends are available and both are stable: **WebGL2** (`node-openxr-webgl`) and
**WebGPU** (`node-openxr-webgpu` on Dawn). WebGL2 is the default for wider compatibility.

### Demo project

| Module                                                                      | Purpose |
|-----------------------------------------------------------------------------|---|
| [node-openxr-demo-scene](https://github.com/kirknock/node-openxr-demo-scene) | Demo application showing the stack end to end. |

### Better navigation for remote driver

| Module                                                                      | Purpose |
|-----------------------------------------------------------------------------|---|
| [node-openxr-monado-remote](https://github.com/kirknock/node-openxr-monado-remote) | Alternative GUI for Monado's remote driver, used from a web browser. It connects to the driver on `127.0.0.1` and sets HMD and controller poses and inputs through the driver's existing API, without a keyboard. Similar to [remote-mndset](https://github.com/kwahoo2/remote-mndset). |

### Babylon.js tests

- See [xr-babylonjs-verify](https://github.com/kirknock/xr-babylonjs-verify) for more details about testing (use Babylon.js to use WebGL2 and WebGPU via Koffi binding)

### Reasons for this approach

- **Fast loop.** The app runs on your development machine, so a restart takes seconds and there is no APK build.
- **Fast iteration.** Edit, save and see the change in the headset within seconds, without building and installing an APK.
- **One language for client and server.** TypeScript end to end.
- **Client and server in one process,** or in separate processes, as you prefer.
- **Familiar stack.** TypeScript/JavaScript, Node.js tooling, and a standard debugger in VS Code or WebStorm.
- **Proven 3D engine.** Babylon.js, with its GUI, materials, physics plugins and loaders.
- **WebXR-compatible code.** The application uses the WebXR API surface, so most of it can later run as a regular browser WebXR app.
- **Desktop hardware.** You get the full GPU, CPU and RAM of the workstation, not a mobile SoC.
- **Beyond the browser.** Use any npm package, native addons, the file system, sockets and child processes.
- **Browser running side by side.** Since applications run on Desktop, it is easy to use headless Chromium to render complex GUI inside WebXR app.
- **Development tools inside the headset.** [WayVR](https://github.com/wlx-team/wayvr) runs next to the application, so the desktop, IDE and terminal stay reachable without taking the headset off. This only works when the application runs on the desktop and is streamed.
- **With Node.js + OpenXR + WiVRn**, the headset receives one encoded video stream: the rendered view.
  All other media ends on the desktop, for example camera feeds, RTSP/WebRTC sources or remote screens shown as
  portals. The desktop decodes them and composes them into the scene, so the headset's bandwidth and decoding
  load stay the same however many feeds the user watches.

### WebXR feature support

The WebXR API comes from [IWER](https://github.com/meta-quest/immersive-web-emulation-runtime) 2.7.0,
which provides `navigator.xr` and the `XR*` classes. The native OpenXR session feeds it real data every
frame, so the WebXR surface is what IWER provides, limited to what OpenXR can back, plus a few patches.

| Feature | Status |
|---|---|
| `inline`, `immersive-vr` | ✅ Supported |
| `immersive-ar` (passthrough) | ✅ When passthrough is enabled. The OpenXR blend mode provides the see-through view, plus `XR_FB_passthrough` where the runtime supports it. Tested over WiVRn on the Pico 4. |
| Reference spaces `viewer`, `local`, `local-floor` | ✅ Always floor-anchored: LOCAL_FLOOR, then STAGE, then LOCAL shifted down by eye height |
| `getOffsetReferenceSpace` (teleport, snap turn) | ✅ Includes a fix for an IWER bug |
| Per-eye views | ✅ Each eye gets its exact OpenXR pose and its own off-centre projection (stock IWER uses one symmetric projection) |
| Controllers | ✅ Left and right, using the aim pose (grip as fallback) and the `oculus-touch` profile (`generic-trigger` as fallback). Standard gamepad layout: trigger/select, squeeze, thumbstick axes, X/Y and A/B buttons. The thumbstick click always reads 0. |
| Haptics | ✅ `pulse()` and `reset()` |
| `layers`, `webgpu` (`XRGPUBinding`, `XRProjectionLayer`) | ✅ WebGPU backend only, with projection layers only (no quad or cylinder layers) |
| WebGL2 `XRWebGLLayer` | ✅ WebGL2 backend |
| `hit-test`, `anchors`, `depth-sensing`, `dom-overlay`, plane/mesh detection | ❌ Not supported |
| `hand-tracking`, eye gaze, transient/screen input | ❌ Not supported |
| `bounded-floor`, `unbounded` | ❌ Not supported |
| `supportedFrameRates` / `updateTargetFrameRate`, `visibilityState` | ❌ Not supported |

The demo app enters `immersive-ar` when it is offered, otherwise `immersive-vr`, always with `local-floor`.
It uses Babylon's default experience (pointer selection and teleportation) and turns on Babylon's Layers
feature on WebGPU.

### Optional NPM modules

| Module                                                                                           | Purpose                                                                                                |
|--------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| [node-openxr-inputs](https://github.com/kirknock/node-openxr-inputs)                             | Keyboard and mouse input from the Linux desktop, passed into the XR scene.                             |
| [node-openxr-inputs-layouts](https://github.com/kirknock/node-openxr-inputs-layouts)             | Keyboard Layout change event the Linux desktop, passed into the XR scene.                              |
| [node-openxr-video-source](https://github.com/kirknock/node-openxr-video-source)                 | Receives video feeds over WebSocket (custom protocol) and shows them as textures.                      |
| [node-openxr-headless](https://github.com/kirknock/node-openxr-headless)                         | Renders web pages with a headless browser (Puppeteer) and shows them, interactively, inside the scene. |


### Optional Android App

| Module                                                                                           | Purpose                                                             |
|--------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|
| [node-openxr-android-camera-server](https://github.com/kirknock/node-openxr-android-camera-server) | Video source server (Android 12+) to provide source of video stream.|

 

## Reference development environment

| Component           | Notes                                                    |
|---------------------|----------------------------------------------------------|
| OS                  | Linux Mint 22.3 Cinnamon, 64-bit                         |
| CPU / RAM           | AMD Ryzen 9 3950X, 32 GB                                 |
| GPU                 | NVIDIA RTX 4070, 12 GB VRAM (proprietary driver, NVENC)  |
| Headset             | Pico 4                                                   |
| Network             | Wi-Fi 5 (802.11ac, 5 GHz)                                |
| Node.js             | v24.22.0                                                 |
| WiVRn               | 26.9                                                     |
| Monado (standalone) | 21.0.0 (distribution package `21.0.0+git2905.e26a272c1`) |
| Dawn                | `chromium/8144` branch                                   |
| Babylon.js          | 9.33.2                                                   |

## Links

**Standards and specs**
- [OpenXR (Khronos)](https://www.khronos.org/openxr/) · [OpenXR 1.1 specification](https://registry.khronos.org/OpenXR/specs/1.1/html/xrspec.html)
- [WebXR Device API](https://immersive-web.github.io/webxr/) · [Immersive Web Working Group](https://immersiveweb.dev/)
- [WebGPU specification](https://www.w3.org/TR/webgpu/)

**Runtimes, streaming and Linux XR**
- [Monado](https://monado.freedesktop.org/) · [source](https://gitlab.freedesktop.org/monado/monado)
- [WiVRn](https://github.com/WiVRn/WiVRn)
- [ALVR](https://github.com/alvr-org/ALVR), an alternative streamer
- [Envision](https://gitlab.com/gabmus/envision), a GUI to build and run Monado/WiVRn
- [remote-mndset](https://github.com/kwahoo2/remote-mndset), an alternative GUI for Monado's remote driver
- [Linux VR Adventures wiki (LVRA)](https://lvra.gitlab.io/), the main community reference for VR on Linux
- [WayVR](https://github.com/wlx-team/wayvr), desktop overlays in VR
- [Stardust XR](https://stardustxr.org/), an XR display server for Linux

**Building blocks used here**
- [Babylon.js](https://www.babylonjs.com/) · [WebXR docs](https://doc.babylonjs.com/features/featuresDeepDive/webXR) · [Babylon GUI](https://doc.babylonjs.com/features/featuresDeepDive/gui)
- [IWER, Immersive Web Emulation Runtime](https://github.com/meta-quest/immersive-web-emulation-runtime) · [Immersive Web Emulator extension](https://github.com/meta-quest/immersive-web-emulator)
- [Dawn (WebGPU)](https://dawn.googlesource.com/dawn) · [koffi FFI](https://koffi.dev/)
- [headless-gl](https://github.com/stackgl/headless-gl) · [Puppeteer](https://pptr.dev/)

**Alternative engines**
- [Babylon Native](https://github.com/BabylonJS/BabylonNative)
- [StereoKit](https://stereokit.net/) · [LÖVR](https://lovr.org/) · [bevy_oxr](https://github.com/awtterpip/bevy_oxr)
- [Godot XR documentation](https://docs.godotengine.org/en/stable/tutorials/xr/index.html)
- [Wolvic](https://wolvic.com/), an open-source WebXR browser for headsets

**Directories**
- [Open-source XR/AR/VR projects directory (Reality Atlas)](https://www.reality-atlas.com/blog/open-source-xr-ar-vr-projects-directory)


