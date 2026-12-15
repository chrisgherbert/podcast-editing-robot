# Podcast Editing Robot

Turn a Riverside recording into an editable Premiere Pro draft with synced cameras, a dialogue mix and review markers.

**[Download for Mac](https://github.com/chrisgherbert/podcast-editing-robot/releases/latest/download/Podcast-Editing-Robot.dmg)** · [Release notes and checksums](https://github.com/chrisgherbert/podcast-editing-robot/releases/latest)

Requires an Apple silicon Mac, macOS 14 or later, Creative Cloud Desktop and Premiere Pro 25.6 or later. Allow an internet connection for first-time setup.

## Install

1. Open Premiere once to finish setup, then quit it.
2. Open the downloaded disk image. Drag **Podcast Robot Helper** into **Applications** and eject the disk image.
3. Open the helper from Applications. Choose **Install Premiere Panel** and approve Creative Cloud if prompted.
4. Open Premiere and choose **Window → UXP Plugins → Podcast Editing Robot**.
5. Select your Riverside folder and allow the panel to open the helper. Stay online while it downloads local tools and the speech model. Check the overview and choose **Create draft**.

If the panel is missing, quit Premiere and reopen the installed helper. Use **Open Panel Installer** if offered. On a managed Mac, Adobe plugin installation may require IT approval.

## Updates

Keep the helper in Applications. While running, it checks daily for signed updates and can download them automatically. You can also choose **Settings & tools → Check for updates** in the panel. If prompted, choose **Update Premiere Panel**. With Premiere open, choose **Install After Quit**, save your work and quit Premiere when ready. Wait for confirmation before reopening it.

**Coming from a pilot build?** Quit Premiere and restart the Mac if the old helper is still running. Replace the old helper in its existing Applications folder, keep one copy, and open it to update the panel.

## Privacy

Local transcription and basic editing work without an OpenAI key. Optional AI features use your own key stored in macOS Keychain and can send transcript text, speaker names, producer notes and timing information to OpenAI. Enable them only with permission to share that material. Update checks connect to GitHub.

This repository hosts downloads and setup instructions. Use the disk image for installation. The versioned ZIP and appcast are for the updater.
