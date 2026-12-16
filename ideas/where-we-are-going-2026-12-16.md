# Where we are going — ideas kept, not work orders

These are Kim's thoughts, written down so they are not lost. Nothing here is a task to build. Dates are 2026-12-16.

## QR code

- On a buyer's phone the share-card QR opens nothing until the app is there. That is expected today.
- The plan: once the buyer's phone has the app, the seller's phone packs a three-generation pedigree into the QR, plus a small amount of other data. Four generations would cost too many sacrifices; three fits.
- Idea: the page that shows the pedigree QR could also show two small well-known store-link QR codes, one for iOS and one for Android. The pedigree QR sits fairly large, near the middle; the two store codes sit small in opposite corners. Leave enough space that a scanner is not confused by several codes.
- The QR module is not in the V3 tag. These wait for the module.

## Offline farms and device-to-device sync

- A farm may have no internet at all. The QR cannot carry the databases.
- Theory: a hotspot opened on one device, then devices talk over the local network. No QR in that path.
- One use: two devices on a farm with no wifi.
- Another use: share the app itself between people, for example the Android APK. iOS is unknown.
- Cloud stays an option too, as a button the keeper presses. No continuous sync, ever. Push on purpose, then pull back.
- The harder part: older tier-one devices with modules switched off hold only a slice of the data (weights, tasks, no photo database). Write-back must send only the fields that device owns, and it must never pull fields it cannot use.
- Parts of this already exist in scattered form: something about LAN, part of P2P sync, and outlines left by early agents. Those pieces are rough and partly broken.

## The engine repo and the starter repo

- `AskKim/offline-pwa-engine` is the home of the engine. The engine has no React.
- `AskKim/offline-pwa-starter` will be on React: a quick start for someone who wants to grab both. It brings the engine with it.
- The engine repo's GitHub Pages will be a few pages that explain the engine, point to the starter as an option, point to Pedigree as a live example, and point to some other examples.
- The starter's own Pages will show itself off, probably with templates as quick-start options: click, click, click, and watch it change live to see the different ways the engine can be used.
- No code is written to either repo yet. They sit open until the V4 engine extraction.