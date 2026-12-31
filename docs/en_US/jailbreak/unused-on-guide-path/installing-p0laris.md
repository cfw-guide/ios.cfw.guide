---
lang: en_US
title: Installing p0laris
description: Guide to installing p0laris
permalink: /installing-p0laris
redirect_from:
  - /p0laris
  - /polaris
discordNoticeText: For support in English, ask for help on the LegacyJailbreak [Discord Server](http://discord.legacyjailbreak.com/).
pkgman: cydia
extra_contributors:
  - TheHacker894
  - Alriceee
---

p0laris is capable of jailbreaking A5(X) devices on firmware versions 9.3.5 and 9.3.6.

Note that the p0laris jailbreak is not “persistent” (meaning it does not remain installed after a reboot). You will need to re-run the exploit after every reboot. You will be instructed on how to do this.

Due to how custom applications are installed to the device, in most cases you will need to reinstall the p0laris jailbreak application to your device every 7 days from your computer.

We will use the iloader tool to install the p0laris jailbreak application to your iOS device for use in the next step.

## Downloads

- The latest version of [p0laris](https://p0laris.dev/)
- The latest version of [iloader](https://github.com/nab138/iloader/releases/tag/next-v0.2.0)
- The latest version of [iTunes](https://www.apple.com/itunes/download/win64) if on Windows.

## Installing the application

1. Plug your iOS device into your computer
    - Make sure your computer is trusted and allowed to view the contents of your device
1. Open iloader
1. Select the device that you are trying to sideload Amethyst to, then click `Next`
1. Enter in your Apple Account and Password, then click `Login`
    - If you are planning to use iloader to sideload on a different device, it is also recommended to toggle on `Save Credentials` before logging in
1. Drag and drop the p0laris `.ipa` file into iloader
1. Click `Install App`

The p0laris app will now install to your iOS device.

## Trusting the application

1. Go to `Settings` -> `General` -> `Device Management` -> `<Your Apple Account>`
    - Depending on your iOS version, `Device Management` may be labeled `Profiles and Device Management`
1. Tap `Trust "<Your Apple Account>"`

The p0laris application can now be opened from home screen.

## Running p0laris

1. Open the p0laris application from your home screen
1. Tap `Jailbreak`

::: warning

If your device crashes or restarts unexpectedly and the jailbreak isn't installed, simply try running the exploit again until it does work.

:::

You should now be jailbroken with Cydia installed on your home screen. You can use Cydia to install <router-link to="/faq/#what-are-tweaks">tweaks</router-link>, themes and more.

## Updating Certificates

::: warning

While this section is *technically* optional, many modern repositories **will not work** without these updated certificates.

:::

1. Open Safari on your iOS device
1. Go to the [http://tlsroot.litten.ca](http://tlsroot.litten.ca) website
1. Tap `Signed iOS Bundle (iOS 5+)`
1. Tap `Install` -> `Install` -> `Install` -> Done

::: tip

If you wish to use a more modern package manager, continue to <router-link to="/installing-zebra">Installing Zebra</router-link>

:::
