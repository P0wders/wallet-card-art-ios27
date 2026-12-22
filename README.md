# Custom Apple Wallet card art on iOS 27 from Windows

How to change the picture of a payment card (or loyalty card) in Apple Wallet on an iPhone running **iOS 27.2.1**, using only a **Windows 11** PC, a USB cable and free tools.

It uses [**Facet**](https://github.com/huami1314/Facet), an open-source iOS app, installed with [**Sideloadly**](https://sideloadly.io).

> [!WARNING]
> This is unofficial and not supported by Apple or your bank. Facet relies on an iOS exploit, and it changes system files. It only changes how the card *looks*: payments, the Secure Element and the card itself are not touched. Facet keeps a backup and can restore the original art. Do this at your own risk.

## Contents

- [What worked, and what didn't](#what-worked-and-what-didnt)
- [What you need](#what-you-need)
- [1. Install iTunes from Apple's website](#1-install-itunes-from-apples-website)
- [2. Pair the iPhone with the PC](#2-pair-the-iphone-with-the-pc)
- [3. Download Sideloadly and Facet](#3-download-sideloadly-and-facet)
- [4. Install Facet with Sideloadly](#4-install-facet-with-sideloadly)
- [5. Trust the app on the iPhone](#5-trust-the-app-on-the-iphone)
- [6. Change the card art](#6-change-the-card-art)
- [7. Keep Facet working past 7 days (optional)](#7-keep-facet-working-past-7-days-optional)
- [Troubleshooting](#troubleshooting)
- [Undo](#undo)
- [Credits](#credits)

## What worked, and what didn't

Tested on an **iPhone 15 with iOS 27.2.1**, from Windows 11 Home, in December 2026.

| Method | Result on iOS 27.2.1 |
| --- | --- |
| Apple's own settings | No option exists. Card art comes from the bank. |
| **Facet** (on-device app, "hotd0g" exploit) | **Works.** Supports iOS 26.0 to 27.4 beta. |
| AirCard, Skini (USB tools using the sync exploit) | Don't work. That exploit was fixed in iOS 27.2 beta 3. |
| Downgrading iOS | Not possible. Apple no longer signs older versions. |
| AltStore / AltServer to install Facet | Failed for me with Apple's "HTTP 503" error. Sideloadly worked. |

> [!TIP]
> If you're still on a version Facet supports, **turn off automatic iOS updates** (Settings → General → Software Update → Automatic Updates). A future update could block the exploit.

## What you need

- An iPhone on a version Facet supports (check the [Facet README](https://github.com/huami1314/Facet) for the current range).
- A Windows PC and a USB cable for the iPhone.
- An Apple ID. A free one works; see [step 7](#7-keep-facet-working-past-7-days-optional) for the 7-day limit.
- The picture you want on the card. Facet crops it to **1536 × 969**, so a landscape image close to that size works best. If you need one, ready-made card images are at <https://cardart.cc/explore>.

## 1. Install iTunes from Apple's website

Windows needs Apple's USB drivers to talk to the iPhone. They come with iTunes.

> [!IMPORTANT]
> Use the version from **Apple's website**, not the Microsoft Store. The Store version keeps its drivers sandboxed, so Sideloadly can't see the iPhone.

1. If iTunes from the Microsoft Store is installed, uninstall it (Settings → Apps).
2. Download iTunes for Windows (64-bit) from <https://www.apple.com/itunes/download/win64> and install it.

To check it worked, run this in PowerShell. It should say `Running`:

```powershell
Get-Service "Apple Mobile Device Service"
```

## 2. Pair the iPhone with the PC

1. Unlock the iPhone and plug it in.
2. If Windows shows an AutoPlay popup, close it.
3. On the iPhone, tap **Trust** and enter your passcode.

If you don't get the Trust prompt, unplug and plug the iPhone back in.

## 3. Download Sideloadly and Facet

1. **Sideloadly:** download the Windows installer from <https://sideloadly.io> and install it. Install it yourself by double-clicking the file, so it lands in your normal user folder and can start with Windows.
2. **Facet:** open <https://github.com/huami1314/Facet/releases/latest> and download the file ending in **`.ipa`**. Don't use the `.tipa` file; that one is for TrollStore, which only runs on iOS 14–17.

Only download these from the links above.

## 4. Install Facet with Sideloadly

1. Open Sideloadly.
2. **iDevice:** pick your iPhone (it shows the iOS version and `@USB`).
3. **IPA:** click the IPA icon on the left and choose the Facet `.ipa` file.
4. **Apple ID:** type your Apple ID email.
5. Click **Start**.
6. Type your Apple ID password when asked, and the 2FA code if one appears. Apple may send a second code; you only need to type a code when Sideloadly asks for one.
7. Wait until the log ends with **`Done.`**

Sideloadly never sees your bank card. It uses your Apple ID only to sign the app so the iPhone accepts it.

## 5. Trust the app on the iPhone

1. **Settings → General → VPN & Device Management** → tap your Apple ID → **Trust**.
2. **Settings → Privacy & Security → Developer Mode** → turn it on. The iPhone restarts; after it restarts, confirm **Turn On**.

If you don't see Developer Mode, try opening Facet once (it will refuse to open), then look again. iOS only shows the option after you try to open a sideloaded app.

## 6. Change the card art

1. Open **Facet**.
2. Go to **Tools → Wallet → Wallet Card Face**.
3. Pick the card you want to change.
4. Tap **Change Card Face**, choose your picture and crop it.
5. Tap **Write**.
6. Force-quit Wallet (swipe it away in the app switcher) and open it again.

Your card now shows the new picture. It still pays normally.

**You only need Facet to run once per change.** The art stays in Wallet even after Facet stops opening.

## 7. Keep Facet working past 7 days (optional)

With a free Apple ID, apps you sideload stop opening after **7 days**. The card art stays, so this only matters if you want to change it again later. You have three options:

1. **Re-sideload when you need it.** Plug in the iPhone, open Sideloadly and click Start again. It takes about a minute.
2. **Sideloadly automatic refresh (free).** Before clicking Start, turn on the **automatic refresh** button (the circular arrows to the left of Start). The Apple ID line then shows how many days are left until the next refresh, like `updates 6d`. For it to refresh on time:
   - the PC must be on, with Sideloadly's helper running (it starts with Windows);
   - the iPhone must be on the same Wi-Fi network as the PC, or plugged in.
3. **Paid Apple Developer account (99 $/year).** The signature lasts a year instead of 7 days.

Avoid websites that sell "certificates" with no expiry. Apple regularly cancels them, and you'd be letting a stranger decide what runs on your iPhone.

## Troubleshooting

### The iPhone doesn't show up in iTunes or Sideloadly

- You probably have the **Microsoft Store** version of iTunes. Uninstall it and install the one from Apple's website ([step 1](#1-install-itunes-from-apples-website)).
- Unplug and plug the iPhone back in, close the AutoPlay popup, and tap **Trust** on the iPhone.

### "The development certificate limit of this Apple ID is reached"

A free Apple ID can only have a couple of signing certificates at a time. This happens if you used another tool (AltServer, another PC, another copy of Sideloadly) before. Click **Yes** to revoke the old one. Apps signed with it may stop opening, but the install you're doing replaces Facet anyway, and the card art stays.

### "Invalid anisette data" (AltServer)

AltServer 1.8.6 and 1.8.7 have a bug that causes this. Version 1.8.4 doesn't. Easier: use Sideloadly instead, as in this guide.

### "Apple's authentication servers returned an error (HTTP 503)" (AltServer)

Apple refused the sign-in. Retrying many times in a row can make Apple throttle your Apple ID for a while. If waiting doesn't fix it, switch to Sideloadly, which worked straight away in my case.

### Facet doesn't open

- Check [step 5](#5-trust-the-app-on-the-iphone) (Trust + Developer Mode).
- More than 7 days have passed: re-sideload it ([step 7](#7-keep-facet-working-past-7-days-optional)).

### The original art came back

An iOS update or the bank updating the card can bring the original picture back. Run Facet again and write your picture again.

## Undo

- **Original card art:** Facet keeps a backup before writing. Use its restore option to put the original picture back. If Facet has stopped opening, re-sideload it first.
- **Remove Facet:** delete the app from the iPhone like any other app.
- **Developer Mode:** turn it off in Settings → Privacy & Security.
- **On the PC:** uninstall Sideloadly (and iTunes if you don't need it) from Settings → Apps.

## Credits

- [Facet](https://github.com/huami1314/Facet) by huami1314 (GPL-3.0), which uses the hotd0g exploit by lostfnm.
- [Sideloadly](https://sideloadly.io) for signing and installing the app.
- [cardart.cc](https://cardart.cc/guide/facet), whose Facet guide pointed me in the right direction.

This repo only contains instructions. It doesn't include or redistribute any of the tools above.
