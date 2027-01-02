---
lang: en_US
title: Installing TrollStore (TrollInstallerMDC)
description: Guide to installing TrollStore via TrollInstallerMDC
permalink: /installing-trollstore-trollinstallermdc
sidebar: false
redirect_from:
extra_contributors:
  - opa334
  - Alriceee
---

## Requirements

- A device running iOS/iPadOS 15.0 to 15.7.1 or 16.0 to 16.1.2
- The Tips app installed to your device
- The latest version of [iloader](https://github.com/nab138/iloader/releases/tag/next-v0.2.1)
- The latest version of [iTunes](https://www.apple.com/itunes/download/win64) if on Windows.

::: details (Alternative) Direct TrollInstallerMDC Download

While iloader will automatically download the latest version of TrollInstallerMDC when you sideload it, if you are choosing to use a different sideloading utility to install TrollInstallerMDC, you'll need to manually download the latest version of [TrollInstallerMDC](https://dhinakg.github.io/apps.html).

If you are following this guide using iloader, you should just proceed as normal.

:::

## Installing the application

1. Plug your iOS/iPadOS device into your computer
    - Make sure your computer is trusted and allowed to view the contents of your device
1. Open iloader
1. Select the device that you are trying to sideload TrollInstallerMDC to, then click `Next`
1. Enter in your Apple Account and Password, then click `Login`
    - If you are planning to use iloader to sideload on a different device, it is also recommended to toggle on `Save Credentials` before logging in
1. Click `TrollInstallerMDC`, then click `Install App`

The app will now install to your iOS/iPadOS device.

## Trusting the application

1. Go to `Settings` -> `General` -> `Device Management` -> `<Your Apple ID>`
    - Depending on your usage, `Device Management` may be labeled `Profiles and Device Management`
1. Tap `Trust "<Your Apple ID>"`

The TrollInstallerMDC application can now be opened from home screen.

::: danger

If you're on iOS 16.0 to 16.1.2, you'll also need to enable Developer Mode.

To do so, go into `Settings` -> `Privacy & Security` and then scroll down until you see `Developer Mode`, tap that option, toggle Developer Mode on, and follow the on-screen instructions

:::

## Injecting TrollStore Helper

::: warning

If you've already opened Tips, reboot your device before following these steps

:::

1. Open TrollInstallerMDC
1. Once it says "Successfully replaced Tips binary", close the `TrollInstallerMDC` app
    - If it gives an error, close TrollInstallerMDC and re-open it 

## Installing TrollStore

1. Open the `Tips` app
1. Tap `Install TrollStore`

Your device should respring, and TrollStore should now be installed.

## Installing Persistence Helper

1. Open the `TrollStore` app on your home screen
1. Press `Settings`, then press `Install Persistence Helper`
1. Select `Tips` from the list of apps