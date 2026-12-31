---
title: "Privacy policy — Shop: List"
lang: en
---

# Shop: List privacy policy

Effective December 22, 2026 · [Русская версия](../)

Shop: List (called «Купить: список» in the Russian interface) is a shared family shopping list. The current version of the app has no server and no accounts of its own: what you enter is stored on your phone and, if you turn on sync, in the storage you choose. The developer does not receive, collect or store your lists or sign-in details.

## Which versions this policy covers

This policy covers every version of the app (Android package `org.koda.shopping`), however you installed it:

- **RuStore** — installed from the RuStore app store;
- **GitHub** — the APK file from the project's GitHub releases page;
- **iPhone** — the iOS version.

The versions differ in how they are updated (see "Third-party components and updates"); all of them handle your lists and sign-in details the same way.

The app was previously called BTW («Сусеки» in Russian).

## Data the app processes

| Data | Why | Where it is stored |
|---|---|---|
| Lists, items, categories, "bought" marks, change history | The core feature | On the phone; with sync, in your storage |
| Family name, mark colour, grammatical gender (Russian verb forms), profile photo (optional) | Showing family members who added and bought what | On the phone; with sync, in your storage |
| Storage address, login, password or app password, SSH key, QuickConnect ID, trusted-device token (2FA), fingerprints of trusted certificates and server keys | Connecting to your storage | On the phone, in the encrypted system store (Android Keystore / iOS Keychain); passed to another phone only when you invite it to the family yourself |
| Random install identifier | Telling this phone's files from other family devices' files | On the phone and in file names in your storage |
| Voice (only while you dictate) | Voice input of items | The app does not record or store audio, see below |
| Technical details of a crash | Fixing errors | On the phone; sent to the developer only if you send the email yourself, see below |

The app does not collect location, contacts or advertising identifiers and shows no ads.

If backup is turned on for your phone (Google or iCloud), the system may include the app's lists and settings in it.

## Sync

Sync is optional: without it the app works on one phone only. You can connect:

- Mail.ru Cloud or Beeline Cloud;
- Nextcloud;
- a NAS: Synology, QNAP, UGREEN, TrueNAS;
- any WebDAV, SFTP or FTPS server.

The app talks to the storage directly (on your local network or over the internet) and keeps its files in the "Shopping List" folder. Everyone with access to that folder — usually your family — can access these files. Lists you keep only on your phone are not sent to the storage. The app does not create storage accounts.

If you choose another company's cloud or server, that company processes the data in it under its own rules.

If you enter a QuickConnect ID, the app asks Synology's QuickConnect service (global.quickconnect.to) for your NAS address and, when needed, connects through its relay. NAS discovery on the local network uses mDNS/Bonjour and stays within your network.

## Inviting family by QR code

To connect another phone to your storage, the app passes it the address and sign-in details. They are encrypted so that only the invited phone can read them, and travel by QR code or directly over the local network, without involving the developer.

Before that, the app asks you to confirm that the phone is in its owner's hands: with a fingerprint, face or screen lock code, if a screen lock is set up. The phone's system does the check; the app learns only the result and does not receive, store or send biometric data.

## Camera and photos

The camera is used for two things, both started by you:

- scanning a QR code to invite someone to the family or to join one; the camera image is processed on the phone and is not saved;
- taking a profile photo. You can also pick one from the gallery; the app receives only the selected image.

You may decline camera access; the other features keep working.

## Voice input

Speech is recognised by the phone's system service, not by the app. On iPhone recognition runs on the device when supported; otherwise Apple processes the recording. On Android the recogniser chosen in the system (usually Google or Yandex) does the work; depending on the device and settings, audio may be sent to that service. The app receives only text. You may decline microphone access; everything else keeps working.

## Crash reports

After a crash the app may offer to send a report. Nothing is sent by itself: the button opens your mail app with a prepared message that you can read, edit or not send. The report contains the app and system versions, the phone model and language, the time and a technical description of the error; the app replaces server addresses, passwords and keys with placeholders. If you send the message, the developer receives it along with your email address and uses it only to fix the error and reply to you. You can ask for the message to be deleted at the address at the end of this page.

## Third-party components and updates

- **The RuStore build** uses the RuStore In-app Updates SDK (VK LLC) to check for and install updates. The SDK includes RuStore analytics and metrics modules that may send technical data about the update flow and the device to RuStore; see the [RuStore policy](https://www.rustore.ru/help/legal/).
- **The GitHub build** checks GitHub (github.com) for updates; like any web server, GitHub sees the phone's IP address.
- **The iPhone version** does not check for updates itself.

There are no other analytics, advertising or crash reporting SDKs in the app.

## Retention and deletion

Data is kept until you delete it. Deleted items are marked deleted and disappear from the sync files after about 30 days; the change history on the phone is kept for 7 days.

- To delete all data from the phone, use "Reset settings" in the profile, uninstall the app or clear its data in system settings.
- "Sign out…" in the profile removes the storage login and password from the phone; the lists stay on the phone. "Forget" next to "This phone is remembered" removes the Synology trusted-device token.
- To delete data in the storage, delete the "Shopping List" folder there.
- If you signed in to Nextcloud through the browser, you can revoke the app's access in the Nextcloud security settings.

## Children

The app is not directed at children and collects no age data.

## Changes

A new version is published on this page with a new date at the top.

## Contact

Questions about the app or this policy: [support@kupitspisok.ru](mailto:support@kupitspisok.ru)
