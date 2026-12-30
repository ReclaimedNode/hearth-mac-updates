# Hearth for Mac

**For Macs with Apple silicon only (M1 or newer), with macOS 14 or newer.** It doesn't run on Intel Macs.

[Hearth](https://github.com/ReclaimedNode/hearth) is a private assistant that you host yourself. This page holds the finished Mac app and its updates. The app is free.

You can use it in two ways:

- **On its own, on this Mac.** For one person, with nothing else to install. Your notes, lists and settings stay on your Mac.
- **With a Hearth hub.** For a home that runs a hub, with an account for everyone. The [install guide](https://www.reclaimednode.com/hearth-install-walkthrough) shows how to set one up.

You choose when you first open the app, and you can change it later in Settings.

## What you need

- **An Apple silicon Mac with macOS 14 or newer.**
- **About 1.4 GB free while you install.** The download is 614 MB, because the voice is part of the app. Installed, it takes about 770 MB.
- **On its own: a model for it to think with.** Any one of these:
  - A model that you download inside Hearth. It then answers without the internet. The recommended one is a 7.1 GB download for Macs with 16 GB of memory or more. The smallest is 2.8 GB, for Macs with 8 GB. Hearth keeps another 5 GB of your disk free.
  - Ollama, LM Studio or another model server, on this Mac or in your home.
  - Claude, OpenAI or OpenRouter with your own key. They charge you for what you use.
- **With a hub: a hub that is already running,** and your name and passphrase for it.

On macOS 26.4 and 26.5 the built-in voice is switched off because of a fault in macOS. Your hub, or macOS's own voice and dictation, takes over there.

## Install

1. Open the [newest release](https://github.com/ReclaimedNode/hearth-mac-updates/releases/latest).
2. Under **Assets**, download the file named `Hearth-` and a version number, ending in `.zip`. You don't need the two "Source code" files.
3. Open the zip file, then drag **Hearth** into your **Applications** folder. Updates work best from there.
4. Open Hearth. macOS may ask whether you want to open an app downloaded from the internet.

Then choose one of the two:

**Use Hearth on this Mac**

1. Type your first name.
2. Under **Think with**, choose where the model is. For one inside Hearth, click **Show the models**, pick one, then click **Download and start**. For a model server or a service, enter its address or your key, then click **Find its models**.
3. Read **Before you start** and click **Agree and continue**. Your messages are sent to the model only after that.

The weather and Wikipedia work at once. For news and the rest of the web, add a free Firecrawl key or your own SearXNG under **Settings > Connections > Web search** on Hearth's page. Your calendar, reminders and contacts stay off until you switch them on in the app's Settings.

**Connect to a hub**

1. Pick your hub if it is listed, or type the address you use for it in a browser.
2. Sign in with the same name and passphrase as on your hub's page.
3. Read **Before you start** and click **Agree and continue**. Your messages are sent only after that.

The first time, your Mac needs a few minutes to get the voice ready. It may also ask about the microphone, notifications and your home network. If Hearth can't find your hub or a model in your home, check **System Settings > Privacy & Security > Local Network**.

## Updates

Hearth looks for a new version once a day and tells you when there is one. It installs only after you click. You can also choose **Hearth > Check for Updates**. Your notes, lists and settings stay as they are.

## Privacy

What the app sends, and to whom, is in the [privacy policy](https://www.reclaimednode.com/hearth/privacy).

## Help

Write to contact@reclaimednode.com. Please don't send passphrases or keys.
