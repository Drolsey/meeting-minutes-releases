# Meeting Minutes — releases

Installers for the Meeting Minutes desktop app for Windows. It records a call (or takes an audio file), transcribes it on your computer, and drafts minutes for you to check and approve. This repository holds releases only; there is no source code here.

## Before you start

- Windows 10 or 11, 64-bit, with about 200 MB free. Transcription uses about 700 MB of memory while it runs.
- A **gateway key** for drafting the minutes. Ask the person who runs your team's gateway.
- **Headphones** for calls. Through speakers, your microphone also picks up the other people, and their words end up in your track too.

## Install

1. Open the [latest release](../../releases/latest) and download `Meeting-Minutes_<version>_x64-setup.exe`.
2. Run it. It installs for your Windows account only and needs no admin rights.
3. Windows may say it protected your PC from an unknown publisher. Choose **More info**, then **Run anyway**. This appears only on the first install; updates come through the app.

## Set up (once)

Open **Settings** in the app:

- **API key**: paste your gateway key. It is kept in Windows Credential Manager, not in a file.
- **Gateway address**: leave it as it is, unless you were given another one.
- **Vocabulary** (optional): names, products and acronyms used in your meetings, separated by commas, so the transcript spells them correctly.
- **Default microphone** and **Default call audio**: the microphone you speak into, and the headset or speakers you hear the call on. "System default" follows Windows.

Choose **Save**.

## Record a call

1. Join the call as usual in Teams, Zoom or Meet. The app does not join meetings itself.
2. Only record calls where everyone has agreed.
3. Choose **Record call**, check the two devices, then **Start recording**. The two level bars show your voice ("Me") and the call ("Others"). Live lines appear a few seconds after speech.
4. Choose **Stop and make minutes** when the call ends. The draft is usually ready a minute or two later.

You can also choose **Import recording** for an audio file you already have (up to 2 hours).

## Review the minutes

The draft lists the summary, decisions, action items and open questions, each linked to the moment in the transcript it comes from. **Check every item before you approve**: the draft can present a suggestion as a decision. Use **Edit** to correct it, then **Approve**, then **Export Markdown** to share it.

## Updates

The app checks this repository when it starts and every 6 hours. When a new version is out, a banner shows **Update now**. Choosing it downloads the update, checks it is genuine, installs it and restarts the app. During a call, or while a meeting is being processed, it asks you to try again afterwards. Your meetings and settings are kept.

## Your data

- Everything stays on your computer in `%APPDATA%\com.minutesofmeeting.desktop`. Only the transcript text is sent to the gateway for drafting; the audio is not.
- Audio is deleted 7 days after a meeting is processed. Transcripts and minutes stay until you delete them.
- Uninstalling (Windows Settings → Apps) removes the app but keeps that folder. Delete the folder too if you want your meetings gone.
