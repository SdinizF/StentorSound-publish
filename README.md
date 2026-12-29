![StentorSound: a free soundboard for Windows that plays through your own microphone](images/cover.png)

# StentorSound

**A free soundboard for Windows 11 that plays sounds through your own microphone, with no virtual cable.** Jingles, effects, music, memes: whoever is listening hears your voice and your sounds together. Use it in calls, streams, radio shows, podcasts, classes and games. You keep using the microphone you already have, with no need to pick another one in each program.

### [⬇ Download StentorSound](https://github.com/SdinizF/StentorSound-publish/releases/latest)

**[Hear a demo on the website](https://sdinizf.github.io/StentorSound-publish/)**: play a small soundboard in your browser, with nothing to install.

Free · No ads · No account · Windows 11 (64-bit) · English and Portuguese

![The StentorSound library, with sounds organized by category and hotkeys](images/library.png)

## What you can use it for
| Where | What for |
|---|---|
| **Live streams** | Alerts, effects and reactions on a key, mixed with your voice before the sound reaches your streaming program. |
| **Radio and web radio** | Jingles, stingers, beds and applause ready to fire during the show. |
| **Podcasts and recordings** | Intros and effects recorded live with your voice, with less editing later. |
| **Calls and meetings** | An icebreaker, a round of applause, or an audio clip that everyone needs to hear. |
| **Classes and training** | Listening exercises, pronunciation examples, and sounds for quizzes. |
| **Online tabletop RPG** | Ambience, music and effects for the scene, without a bot in the call. |
| **Games** | Sounds in voice chat, with the push to talk key pressed for you. |

It works with most programs that use your microphone. See the [exceptions](#questions).

## Why StentorSound
- **No virtual cable.** Sounds go straight into your real microphone. No extra audio device to install or select.
- **Always at hand.** Give a sound its own hotkey, or hold a key to open a **Soundboard** or a **Chat Wheel** over what you are doing. Release it and you are back.
- **Several sounds at once.** Keep music playing underneath and fire effects on top, up to 6 sounds together.
- **Hear it first.** **Listen** plays a sound only on your headphones before you send it.
- **No more sounds that are too loud or too quiet.** Volume is evened out automatically, and you can adjust each sound and trim it without changing the file.
- **Care for your voice too.** Built-in noise removal and voice boost.
- **Push to talk handled for you.** **Smart Play** holds the push to talk key while the sound plays, and can mute your voice until it ends.

| Soundboard: hold a key, click, play | Chat Wheel: hold, point, release |
|---|---|
| ![Soundboard open with eight sounds, two of them playing](images/soundboard.png) | ![Chat Wheel with six sounds](images/chat-wheel.png) |

*Demo screens with sample sounds. StentorSound does not come with sounds: you add your own.*

## Get started in 3 steps
1. **Download** [StentorSound.zip](https://github.com/SdinizF/StentorSound-publish/releases/latest) and extract the `StentorSound` folder anywhere. There is no installer.
2. **Open** `StentorSound.exe`. A short guide sets up your microphone, adds your sounds and runs a test.
3. **Play.** Use the buttons, a hotkey, a Soundboard or a Chat Wheel.

Works with MP3, WAV, OGG, Opus, FLAC, AAC, M4A, WMA and other common formats. Drag your files into the window to add them.

## Everything it does
- **Library** with categories, covers, favorites, search and recently played sounds.
- **Global hotkeys** for sounds and actions, plus a keyboard view that shows which keys are taken.
- **5 Soundboards** and **9 Chat Wheels**, each with its own key and sounds. Make one for each show, class or game.
- **Navigators**: floating lists to browse and play sounds while you use other programs.
- **Overlay** to control the microphone and the layout without switching windows.
- **Settings per app**, including the push to talk key of each one.
- **Emergency key** that stops every sound and turns sending off.
- **Pause mode** to turn off the shortcuts at once.
- **Several libraries**, which you can export and import as a `.zip`.

## Questions
**Which programs does it work with?**
StentorSound adds the sounds to your microphone inside Windows, so programs that use the microphone the usual way receive them: Discord, meeting apps, streaming and recording programs, browsers and games. Programs that open the microphone in **exclusive mode** or through **ASIO**, as some professional audio software does, bypass that step and may not receive the sounds. The built-in test shows in seconds whether your microphone is sending.

**Still on version 1.0.0?** With some microphones, its sounds did not reach Chrome or programs that open the microphone in call mode, even when the built-in test passed. Version 1.0.1 fixes this. After updating the program, open **Settings → Microphone** and click **Update** if the button is there.

**Where was it tested?**
On Windows 11, with regular windows and with **Dota 2 in borderless window**. With a JBL Quantum910 headset, we also checked that the sounds arrive in **Chrome** (including a simulated browser call), in **OBS** recordings and in **Discord** (using its Mic Test, not a real call). Other programs and games may work but have not been tested one by one. If you try one, [tell us how it went](https://github.com/SdinizF/StentorSound-publish/issues).

**Is it good enough for radio and podcasts?**
Sounds are sent in 48 kHz and in mono, like a voice microphone. That suits jingles, effects and background music under your voice. For music in stereo, play it from your mixing or automation software.

**A sound comes out cut or muffled. Why?**
Many calling apps treat sounds as noise. Try turning off noise suppression in that app.

In **Discord**, open **User Settings → Voice & Video** and change **Noise Suppression** from Krisp to **None**. In our test, Krisp let recorded speech through but removed musical notes. To keep your voice clean, use the noise removal in StentorSound: it only treats your voice, not your sounds.

**Do I need the overlay to use it?**
No. Hotkeys and the main window play your sounds without it. The overlay is what lets you see and pick sounds on top of other programs.

**The overlay does not show up in my game. Why?**
The game is probably in **exclusive fullscreen**, where it takes over the screen and Windows does not draw other windows on top. Choose **borderless window** in the game's video settings: the game still fills the whole screen. This applies to the Navigators, Overlay, Chat Wheel and Soundboard.

**Does it work with anti-cheat?**
Games with anti-cheat may ignore the push to talk key that Smart Play presses. Test it in a private match first, and follow the rules of the game.

**Why does Windows show a warning when I open it?**
StentorSound is not digitally signed, so Windows may say that it does not recognize the publisher. Download it only from this page. The SHA-256 of each file is shown next to it in the release, so you can check your copy.

**Why does it ask for administrator permission?**
To install or update the audio engine, the part that adds the sounds to your microphone. Windows requires it to be installed in the system, and it is set up once per microphone. Everything else stays in the StentorSound folder.

**Does it send my data anywhere?**
It does not send your sounds or your data. It checks this page for new versions, and you can turn that off.

**How do I update or uninstall it?**
The program tells you when there is a new version and updates itself if you accept. To uninstall, open `Desinstalar.exe` in the program folder: it removes the audio engine from Windows and asks whether to keep or delete your sounds.

## Help and ideas
- **Something went wrong?** In the program, open **Settings → Help and diagnostics → Report a problem**. You can read the report before sending it. Or [open an issue](https://github.com/SdinizF/StentorSound-publish/issues/new/choose). Everything sent here is public.
- **Missing something?** [Suggest it](https://github.com/SdinizF/StentorSound-publish/issues/new/choose).

## Consider supporting
StentorSound is made by **SDF**, an independent developer, and it is free for everyone. If it is useful to you, you can help it grow:
- Give this page a ⭐, so more people find it.
- Share the link with someone who streams, records, teaches or plays.
- [Tell us](https://github.com/SdinizF/StentorSound-publish/issues/new/choose) how you use it and what is missing.

## Copyright
Created by **SDF**, independent developer. © 2026 SDF. **All rights reserved.** StentorSound is free to use, but it is not open source: this page has the program, not its code. Without written permission from the author, you may not copy, clone, modify, decompile, sell, republish or redistribute it, or use its name or icon in another product. See the [terms of use](LICENSE.md).

You are responsible for the sounds you add: use only the ones you have the right to use, especially in streams and broadcasts.
