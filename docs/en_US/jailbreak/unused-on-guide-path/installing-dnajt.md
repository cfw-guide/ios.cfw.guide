---
lang: en_US
title: Installing Def1nit3lyN0tAJa1lbr3akTool
description: Guide to installing Def1nit3lyN0tAJa1lbr3akTool
permalink: /installing-notajb
pkgman: sileo
extra_contributors:
 - Alriceee
---

Def1nit3lyN0tAJa1lbr3akTool is a <router-link to="/types-of-jailbreak/#semi-untethered-jailbreaks">semi-untethered jailbreak</router-link>, meaning it requires an app to re-apply the exploit after a reboot.

The tool is capable of jailbreaking A11 and earlier devices on iOS/iPadOS versions 16.0 to 16.6.1.

We will first use iloader to sideload TrollInstallerX, then use TrollInstallerX to install TrollStore, and then install Def1nit3lyN0tAJa1lbr3akTool from there.

::: warning

if you are currently using *rootful* palera1n, you need to first <router-link to="/removing-palera1n">Remove rootful palera1n</router-link> before proceeding.

If you are using *rootless* palera1n, while you won't have to do anything, note that you **will lose your existing jailbreak setup** by following these steps.

:::

## Installing TrollStore

### Requirements

<div class="custom-container tip" id="ifJailbreaksAppSigned"><p>
TrollInstallerX is currently signed at <a href="https://jailbreaks.app/" target="_blank">jailbreaks.app</a> for easy installation without a computer.
</p></div>

- The latest version of [iloader](https://github.com/nab138/iloader/releases/tag/next-v0.2.0)
- The latest version of [iTunes](https://www.apple.com/itunes/download/win64) if on Windows.

::: details (Alternative) Direct TrollInstallerX Download

While iloader will automatically download the latest version of TrollInstallerX when you sideload it, if you are choosing to use a different sideloading utility to install TrollInstallerX, you'll need to manually download the latest version of [TrollInstallerX](https://github.com/alfiecg24/TrollInstallerX/releases/latest/).

If you are following this guide using iloader, you should just proceed as normal.

:::

### Installing the application

1. Plug your iOS/iPadOS device into your computer
    - Make sure your computer is trusted and allowed to view the contents of your device
1. Open iloader
1. Select the device that you are trying to sideload TrollInstallerX to, then click `Next`
1. Enter in your Apple Account and Password, then click `Login`
    - If you are planning to use iloader to sideload on a different device, it is also recommended to toggle on `Save Credentials` before logging in
1. Click `TrollInstallerX`, then click `Install App`

The app will now install to your iOS/iPadOS device.

### Trusting the application

1. Go to `Settings` -> `General` -> `Device Management` -> `<Your Apple ID>`
    - Depending on your usage, `Device Management` may be labeled `Profiles and Device Management`
1. Tap `Trust "<Your Apple ID>"`

The TrollInstallerX application can now be opened from home screen.

::: danger

If you're on iOS 16.0 or later, and did not use jailbreaks.app to install TrollInstallerX, you'll also need to enable Developer Mode.

To do so, go into `Settings` -> `Privacy & Security` and then scroll down until you see `Developer Mode`, tap that option, toggle Developer Mode on, and follow the on-screen instructions

:::

### Installing TrollStore

1. Open TrollInstallerX
1. Tap `Install TrollStore`
    - If your device is stuck on "Exploiting Kernel", reboot your device
1. When prompted to select an app to install the persistence helper into, select an app you care about **the least**
    - If you don't know what app to select, select `Tips`
    - If your device reboots *before* getting to this step, try again

Both TrollStore and its persistence helper should now be installed.

## Installing Def1nit3lyN0tAJa1lbr3akTool

### Downloads

- The latest version of [Def1nit3lyN0tAJa1lbr3akTool](https://github.com/KpwnZ/Def1nit3lyN0tAJa1lbr3akTool/releases/latest)
    - Make sure to download the Def1nit3lyN0tAJa1lbr3akTool `.ipa` file **onto your iOS device**

### Installing the jailbreak

1. Open `TrollStore`
1. Press the `+` on the top right
1. Go to where you saved the Def1nit3lyN0tAJa1lbr3akTool `.tipa` file
1. Tap on the Def1nit3lyN0tAJa1lbr3akTool `.tipa` file
1. Tap `Install`

The Def1nit3lyN0tAJa1lbr3akTool app will now be installed onto your device.

## Running Def1nit3lyN0tAJa1lbr3akTool

1. Reboot your phone
    - This is not necessary but recommended
1. Open the Def1nit3lyN0tAJa1lbr3akTool application from your home screen immediately afterwards
1. Tap "Start"

::: tip

If the app or your device crashes/restarts unexpectedly and the jailbreak isn't installed, simply try rebooting and running the exploit again until it does work.

:::

You should now be jailbroken with Sileo installed on your home screen. You can use Sileo to install <router-link to="/faq/#what-are-tweaks">tweaks</router-link>, themes and more.
