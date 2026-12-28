# Naruto Storm Revolution for iPhone and iPad · Build your own IPA

Build **Naruto Shippuden: Ultimate Ninja Storm Revolution** (Xbox 360) as a native iOS app from your own disc. GitHub supplies the Mac, so you can start the build from a phone. No emulator and no JIT.

**[Open the phone build guide](https://ibuhs.github.io/xbox360-ipa/#NarutoStormRevolutioniOS)** · [Create a private copy](https://github.com/ibuhs/xbox360-ipa/generate) · [Naruto Storm Revolution on PortLibrary](https://portlibrary.com/port/naruto-storm-revolution-ios/)

The port is the work of [ibuhs](https://github.com/ibuhs/NarutoStormRevolutioniOS). This repository is the [xbox360-ipa](https://github.com/ibuhs/xbox360-ipa) builder with Naruto Storm Revolution already selected. The game files have to come from a disc you own.

## What you need

- A free GitHub account
- Your Xbox 360 disc as a full, unpacked ISO image
- An iPhone or iPad on iOS or iPadOS 26 or later, which the Metal renderer needs
- Your own signing or sideloading tool

| Disc | Media ID | Version | Used for |
| --- | --- | --- | --- |
| Storm Revolution, single disc | `29E320A9` | 0.0.0.4 | `Default.xex` for the build, and the ISO to play |

Other revisions are refused, because the file is checked by SHA-256.

## Build

1. **Create a private copy.** Make a new repository from the [builder template](https://github.com/ibuhs/xbox360-ipa/generate) and choose **Private**. The build does not run in a public repository.
2. **Prepare the game.** In your copy, open **Actions → 1. Prepare game → Run workflow** and enter `NarutoStormRevolutioniOS`. This imports the port and creates a draft release.
3. **Get `Default.xex`.** Open the [phone build guide](https://ibuhs.github.io/xbox360-ipa/#NarutoStormRevolutioniOS), tap **Choose ISO from Files** and pick your disc image. The page reads the image on your device and does not upload it. Keep the file name.
4. **Start the build.** In your copy, open **Releases** and edit the `game-input` draft. Attach `Default.xex` in the **Attach binaries** box and wait until the upload has finished. Then choose **Publish release**. The build starts by itself.
5. **Download your IPA.** Open **Actions → 2. Build unsigned IPA**, select the finished run and download **unsigned-ipa** under **Artifacts** within three days. Unzip it once.

Our own build took about a minute and a half. GitHub can make you wait for a free Mac first; if the run fails with "not acquired by Runner", choose **Re-run jobs**. macOS runners use up the included Actions allowance faster than Linux ones, so check your [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) first.

## Install and play

1. Sign the IPA and install it.
2. Copy your disc image into the app's Documents folder with this exact name: `Naruto Shippuden Ultimate Ninja Storm Revolution.iso`
3. Open the game from the Home Screen. If your build shows a **Preparing shaders** screen, let it finish.

Use a gamepad if you can. The touch controls work too: tap **Layout** to move the buttons.

## Status

These are the results ibuhs reports for the port, which is experimental. A build made on GitHub may behave differently.

| Area | State |
| --- | --- |
| Free Battle | Computer-controlled team matches on all 39 stages, on a Mac |
| Ninja World Tournament | Opening film and free roaming on the island, on a Mac. Parts of it need Xbox Live |
| iPhone | First launch on an iPhone Duo, 3.5 minutes without a crash |
| Frame rate | 29.8 FPS on average on the iPhone Duo. The game's cap is 30 |
| Saves | Save data was created and loaded after a restart, on a Mac |
| Known crash | Two team matches crashed on a Mac. A fix for the likely cause was added later |
| Not opened yet | Ninja Escapades, and the Survival, Tournament and League modes |
| Online | Online Battle needs Xbox Live and is not available |

New effects can pause the game for a moment the first time they appear. The [port's own README](port/README.md) covers controls, settings, performance and technical details.

## If something goes wrong

| Problem | What to do |
| --- | --- |
| "Missing Default.xex" in the guide | Choose the full ISO, not an extracted folder |
| "Different game revision" | Compare the media ID of your disc with the table above |
| "no assets to download" in the build log | The release was published before the upload had finished. Check that `Default.xex` is listed under the release, then choose **Re-run jobs** |
| No build after publishing | Check that your copy is private, then run **2. Build unsigned IPA** on `main` |
| The build stops at the file check | Attach `Default.xex` to the `game-input` release with its original name, then run the build again |

## Keep game files private

`Default.xex` and the finished IPA contain the game's code. Keep them in your private copy, and never attach them to a public repository, an issue or a chat.

## Credits

- Port and builder: [ibuhs](https://github.com/ibuhs)
- Recompilation: [ReXGlue](https://github.com/rexglue/rexglue-sdk)
- Metal renderer: based on XeniOS and Xenia

The imported files keep their original notices. Naruto Shippuden: Ultimate Ninja Storm Revolution and all related names and characters belong to their respective owners. This project is not affiliated with them, Microsoft or Apple.
