# VR Project Bazarmap

![Unreal Engine](https://img.shields.io/badge/Unreal%20Engine-5.6-black?style=for-the-badge&logo=unrealengine)
![Pixel Streaming](https://img.shields.io/badge/Pixel%20Streaming-Enabled-blue?style=for-the-badge)
![VR](https://img.shields.io/badge/VR-Controller%20Support-red?style=for-the-badge)
![Organization](https://img.shields.io/badge/Org-infinity--void--metaverse-purple?style=for-the-badge)

---

## Overview

**VR Project Bazarmap** is an Unreal Engine 5.6 project developed under the **Infinity Void Metaverse** organization. This project delivers an immersive **Virtual Reality experience** where users can freely roam inside a detailed Bazar (marketplace) map using **VR controllers**. The project combines the power of **Unreal Engine 5.6** and **Pixel Streaming** to deliver a stunning, real-time VR experience accessible through a browser-based streaming session — no high-end local hardware required.

---

## Experience

Step into a fully interactive Bazar environment and explore every corner of the map at your own pace. Using VR controllers, users can:

- **Freely roam** through the Bazar map in all directions
- Experience **smooth locomotion** powered by Unreal Engine 5.6's VR framework
- Enjoy **high-fidelity visuals** rendered in real-time via Pixel Streaming
- Interact with the environment through intuitive **VR controller inputs**

The combination of Unreal Engine's rendering capabilities and Pixel Streaming brings a **fascinating and seamless VR experience** directly to the user — whether on a headset or a browser.

---

## Tech Stack

| Technology | Details |
|---|---|
| Engine | Unreal Engine 5.6 |
| XR Framework | Unreal Engine VR / OpenXR |
| Streaming | Pixel Streaming Plugin |
| Platform | Windows (VR + Browser) |
| Version Control | Git + Git LFS |
| Organization | infinity-void-metaverse |

---

## Key Features

### 🥽 Free Roam in VR
- Users can **freely navigate** through the Bazar map using VR controllers
- Full 360° movement support — walk, turn, and explore every area of the map

### 🕹️ VR Controller Support
- Full support for **VR controller inputs** for movement and interaction
- Intuitive locomotion system for a natural and comfortable VR experience

### 🌐 Pixel Streaming Integration
- The entire VR scene is **streamed in real-time** via Pixel Streaming
- Users can experience the VR environment through a browser without needing a local GPU
- Combines the best of **cloud rendering** and **VR immersion**

### 🏪 Bazar Map Environment
- A richly detailed **Bazar (marketplace) map** built in Unreal Engine 5.6
- Designed to showcase high-quality assets, lighting, and environmental storytelling

---

## Project Structure

```
VR_Project_Bazarmap/
├── Config/                        # Project configuration files
├── Content/                       # All game assets (managed via Git LFS)
│   ├── Maps/                      # Bazar map levels
│   ├── VR/                        # VR pawn, controller blueprints
│   └── Assets/                    # Meshes, textures, materials
├── Source/                        # C++ source files (if applicable)
├── Plugins/                       # Pixel Streaming & VR plugins
├── VR_Project_Bazarmap.uproject   # Unreal Engine project file
├── .gitignore                     # Excludes build artifacts and temp files
└── .gitattributes                 # Git LFS tracking for binary assets
```

---

## Getting Started

### Prerequisites

- **Unreal Engine 5.6** installed via Epic Games Launcher
- **VR Headset** (e.g., Meta Quest, HTC Vive, Valve Index) or compatible OpenXR device
- **Git** and **Git LFS** installed
- Access to the `infinity-void-metaverse` GitHub organization

### Clone the Repository

```bash
git clone https://github.com/infinity-void-metaverse/VR_Project_Bazarmap.git
cd VR_Project_Bazarmap
```

### Open the Project

1. Double-click `VR_Project_Bazarmap.uproject`
2. If prompted, click **"Yes"** to rebuild modules
3. Ensure the following plugins are enabled:
   - **Pixel Streaming** → Edit → Plugins → Search "Pixel Streaming" → Enable
   - **OpenXR** or your VR platform plugin → Enable
4. Restart the editor if required

### Launch with Pixel Streaming

1. Launch the project with the following arguments:
```
-PixelStreamingURL=ws://localhost:8888 -RenderOffScreen -vr
```
2. Start the **Signalling Server** from the Pixel Streaming infrastructure
3. Open the **Stream Pixel Dashboard** in your browser
4. Put on your VR headset and begin exploring the Bazar map!

---

## Git LFS

This project uses **Git Large File Storage (LFS)** to manage large binary files:

- `.uasset` — Unreal Engine assets
- `.umap` — Level/map files
- Textures (`.png`, `.jpg`, `.tga`, `.psd`)
- Audio (`.wav`, `.mp3`)
- Videos (`.mp4`, `.mov`)

Make sure Git LFS is installed before cloning:
```bash
git lfs install
```

---

## Contributing

1. Create a new branch for your feature or fix:
```bash
git checkout -b feature/your-feature-name
```
2. Make your changes and commit:
```bash
git add .
git commit -m "Describe your changes"
git push origin feature/your-feature-name
```
3. Open a **Pull Request** into `main` for review

---

## Organization

This project is maintained by the [**Infinity Void Metaverse**](https://github.com/infinity-void-metaverse) organization on GitHub.

---

## License

This project is private and intended for internal development and testing within the Infinity Void Metaverse organization.
