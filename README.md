# Sinto

A Google TV app for Xtream Codes IPTV. It turns a provider's messy channel list into something you
can browse with a remote: country › genre › channel, duplicate channels merged into one with
automatic failover between their sources, your own lists, a TV guide, Movies and Series, and pause
and rewind on live TV.

Sinto doesn't come with any channels: you need your own IPTV subscription.

**Beta.** This repository only holds the releases. The source code is not public.

## Install on a Google TV

1. Install **Downloader** (by AFTVnews) from the Play Store.
2. Allow it to install apps: **Settings › System › About**, click **Android TV OS build** 7 times,
   then in **Settings › Apps › Security & restrictions › Unknown sources** turn on Downloader.
3. In Downloader, type the code **4965523** and press Go, then **Install**.

   The code opens this link, which you can also type instead:
   ```
   github.com/josemanuque/sinto-releases/releases/latest/download/sinto-armeabi-v7a.apk
   ```

`armeabi-v7a` runs on nearly every Google TV box. `sinto-arm64-v8a.apk` is for 64-bit boxes.

Once installed, Sinto updates itself (Settings › Updates).

## Releases

Each [release](../../releases) lists what changed, with a `SHA256SUMS` file for the APKs.
