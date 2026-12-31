---
lang: en_US
title: Installing kok3shi9
description: Guide to installing kok3shi9
permalink: /installing-kok3shi9
redirect_from:
  - /installing-kokeshi
  - /installing-kokeshi9
  - /installing-kok3shi
  - /kok3shi
  - /kokeshi
  - /kok3shi9
  - /kokeshi9
discordNoticeText: For support in English, ask for help on the LegacyJailbreak [Discord Server](http://discord.legacyjailbreak.com/).
pkgman: cydia
extra_contributors:
  - TheHacker894
  - Alriceee
---

kok3shi9 is capable of jailbreaking 64-bit devices on 9.2 to 9.3.5.

::: warning

If you are using a 32-bit device, you should instead follow <router-link to="/using-carbon">Using Carbon</router-link>.

:::

## Downloads

<div class="custom-container tip" id="ifJailbreaksAppSigned"><p>
kok3shi9 is currently signed at <a href="https://jailbreaks.app/" target="_blank">jailbreaks.app</a> for easy installation without a computer.
</p></div>

- The latest version of [iloader](https://github.com/nab138/iloader/releases/tag/next-v0.2.0)
- The latest version of [iTunes](https://www.apple.com/itunes/download/win64) if on Windows.

::: details (Alternative) Direct kok3shi9 Download

While iloader will automatically download the latest version of kok3shi9 when you sideload it, if you are choosing to use a different sideloading utility to install kok3shi9, you'll need to manually download the latest version of [kok3shi9](https://web.archive.org/web/20250831054016/https://kok3shidoll.github.io/download/kokeshi/v5/kok3shi9_v5.0.3.ipa).

If you are following this guide using iloader, you should just proceed as normal.

:::

### Installing the application

1. Plug your iOS device into your computer
    - Make sure your computer is trusted and allowed to view the contents of your device
1. Open iloader
1. Select the device that you are trying to sideload kok3shi9 to, then click `Next`
1. Enter in your Apple Account and Password, then click `Login`
    - If you are planning to use iloader to sideload on a different device, it is also recommended to toggle on `Save Credentials` before logging in
1. Click `kok3shi9`, then click `Install App`

The kok3shi9 app will now install to your iOS device.

## Trusting the application

1. Go to `Settings` -> `General` -> `Device Management` -> `<Your Apple Account>`
    - Depending on your iOS version, `Device Management` may be labeled `Profiles and Device Management`
1. Tap `Trust "<Your Apple Account>"`

The kok3shi9 application can now be opened from home screen.

## Running kok3shi9

1. Open the kok3shi9 application from your home screen
1. Tap `Jailbreak`

::: warning

If your device crashes or restarts unexpectedly and the jailbreak isn't installed, simply try running the exploit again until it does work.

:::

You should now be jailbroken with Cydia installed on your home screen. You can use Cydia to install <router-link to="/faq/#what-are-tweaks">tweaks</router-link>, themes and more.

## Updating Certificates

::: warning

While this section is *technically* optional, many modern repositories (including the repository the untether for the next section is on) **will not work** without these updated certificates.

:::

1. Open Safari on your iOS device
1. Go to the [http://tlsroot.litten.ca](http://tlsroot.litten.ca) website
1. Tap `Signed iOS Bundle (iOS 5+)`
1. Tap `Install` -> `Install` -> `Install` -> Done

## Untethering (64-bit, iOS 9.2 to 9.3.4)

::: danger

The steps listed here only apply and only work for **64-bit devices** on iOS 9.2 to 9.3.4.

:::

This is an optional step which allows the jailbreak to run automatically when your device is booted. This means that you won't have to re-jailbreak through rerunning the kok3shi9 app after your device is turned off.

You will have to use Cydia to install the untether. If you are unfamiliar with how Cydia works, please read [Using Cydia](/installing-kok3shi9/using-cydia.html) first, before returning to this page.

1. Open the Cydia application
1. Go to the "Sources" tab
1. If you can't find it, tap `Edit` -> `+` and enter `kok3shidoll.github.io/kokeshi9`
1. Open the "Search" tab and enter "kokeshi 9.2-9.3.4 Untether"
1. Tap on the tweak and then tap "Install" in the top right-hand corner of the screen
1. Confirm the installation

Once finished, you will be prompted to reboot your device.

::: tip

If you wish to use a more modern package manager, continue to <router-link to="/installing-zebra">Installing Zebra</router-link>

:::
