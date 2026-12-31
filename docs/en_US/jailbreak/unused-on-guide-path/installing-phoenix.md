---
lang: en_US
title: Installing Phœnix
description: Guide to installing Phoenix
permalink: /installing-phoenix
redirect_from:
  - /installing-phœnix
  - /phœnix
  - /phoenix
  - /pn
discordNoticeText: For support in English, ask for help on the LegacyJailbreak [Discord Server](http://discord.legacyjailbreak.com/).
pkgman: cydia
extra_contributors:
  - TheHacker894
  - Alriceee
---

Phœnix is capable of jailbreaking 32bit iOS devices on firmware version 9.3.5 and 9.3.6.

Note that the Phœnix jailbreak is not “persistent” (meaning it does not remain installed after a reboot). You will need to re-run the exploit after every reboot. You will be instructed on how to do this.

Due to how custom applications are installed to the device, in most cases you will need to reinstall the Phœnix jailbreak application to your device every 7 days from your computer.

We will use the iloader tool to install the Phœnix jailbreak application to your iOS device for use in the next step.

## Downloads

- The latest version of [Phœnix](https://phoenixpwn.com/)
- The latest version of [iloader](https://github.com/nab138/iloader/releases/tag/next-v0.2.0)
- The latest version of [iTunes](https://www.apple.com/itunes/download/win64) if on Windows.

## Installing the application

1. Plug your iOS device into your computer
    - Make sure your computer is trusted and allowed to view the contents of your device
1. Open iloader
1. Select the device that you are trying to sideload Amethyst to, then click `Next`
1. Enter in your Apple Account and Password, then click `Login`
    - If you are planning to use iloader to sideload on a different device, it is also recommended to toggle on `Save Credentials` before logging in
1. Drag and drop the Phœnix `.ipa` file into iloader
1. Click `Install App`

The Phœnix app will now install to your iOS device.

## Trusting the application

1. Go to `Settings` -> `General` -> `Device Management` -> `<Your Apple Account>`
    - Depending on your iOS version, `Device Management` may be labeled `Profiles and Device Management`
1. Tap `Trust "<Your Apple Account>"`

The Phœnix application can now be opened from home screen.

## Running Phœnix

1. Open the Phœnix application from your home screen
1. Tap `Prepare for Jailbreak` -> `Accept` -> `Dismiss` -> `Proceed with Jailbreak` -> `Begin Installation` -> `Use Provided Offsets`

When jailbreaking for a second time, an option called "Kickstart Jailbreak" will replace "Prepare for Jailbreak". Tap that instead.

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