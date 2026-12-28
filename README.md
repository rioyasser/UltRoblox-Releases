# UltRoblox

A desktop companion for Roblox built with **Tauri v2** (Rust and React), focused on multi-account workflows, friend tracking, game discovery, automation tools, and UI customization.

## Key Features

- **Automation & FastFlags**
  - Built-in **Auto Clicker** for quick in-game clicking.
  - **Macro** support to record and replay repetitive actions effortlessly.
  - **FastFlags** management to tweak Roblox performance and client settings.
- **Friends & Profile Hub**
  - Browse Friends, Pinned accounts, and Search with instant status indicators (In Game, Online, Offline).
  - Fixed horizontal profile action bar for quick actions: Pin, Copy ID, Roblox.com, Join Game, Join with ALT.
  - Favorite Games displayed as horizontal game cards with arrow navigation and a View All toggle.
  - Friends Preview presented as clean circular avatars with names underneath and horizontal scrolling.
- **Games & Charts**
  - Discover trending and top-playing experiences, with Favorites and History tabs plus quick search.
- **Multi-Instance & Alt Workflows**
  - Toggle Multi-Instance mode and join a friend's game directly or with an alt account.
- **UI & Customization**
  - Theme-reactive backgrounds (including Matrix Rain), custom app icon/banner presentation, and a What's New release history modal.
- **Auto-Update**
  - In-app update notifications powered by `latest.json` and `.sig` signature files for smooth updates.

## Installation

1. Open the project **Releases** page.
2. Download and run `UltRoblox_x.x.x_x64-setup.exe` only (no extra manual files required).
3. If **Windows SmartScreen** appears on first launch, select **More info** then **Run anyway**.
4. Right-click `Ultroblox.exe`, open **Properties** > **Compatibility**, and enable **Run this program as an administrator** so the app runs without issues.

> Existing installations can also update directly from the in-app update notification.

## Tech Stack

- **Desktop Shell:** Tauri v2 (Rust)
- **Frontend:** React
- **Installer:** NSIS (`setup.exe`)
