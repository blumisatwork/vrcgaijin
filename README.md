<p align="center">
  <img src="images/banner.png" alt="VRCGaijin: read and speak any language in VRChat" width="100%">
</p>

<p align="center">
  <b>The real-time translator for VRChat. Free, offline, in VR and on desktop.</b><br>
  Your words are in the chatbox, in their language, <b>while you are still talking</b>.
</p>

<p align="center">
  <a href="https://github.com/blumisatwork/vrcgaijin/releases/latest/download/VRCGaijin-windows.zip"><b>⬇ Download for Windows</b></a>
  &nbsp;·&nbsp; <a href="#-speed">Speed</a>
  &nbsp;·&nbsp; <a href="#quick-start">Quick start</a>
  &nbsp;·&nbsp; <a href="#what-it-does">What it does</a>
  &nbsp;·&nbsp; <a href="#languages">Languages</a>
  &nbsp;·&nbsp; <a href="#privacy">Privacy</a>
  &nbsp;·&nbsp; <a href="#questions-and-problems">Help</a>
</p>

---

| | You can | How |
|---|---|---|
| 💬 | **Talk through the chatbox** | Speak your language. Your words appear over your head in theirs. |
| 🔊 | **Or speak in their language** | A natural voice says it for you. |
| 📝 | **Understand what others say** | Live subtitles that only you can see. |
| 👁 | **Read any sign** | Raise your wrist, like checking a watch. On desktop, press F7. |

It all runs **on your own PC**: no account, no key, no daily limit.

## ⚡ Speed

**Blink, and it's translated.**

| | |
|---:|---|
| **0.75 s** | after you start talking, your first words are in the chatbox, translated |
| **0.5 s** | behind your voice: that is how closely the chatbox follows you **while you talk** |
| **0.36 s** | after your last word, your whole sentence is there (English or Japanese) |
| **1.6 s** | after they start talking, the first words of the subtitle are in your view |
| **0.6 s** | behind their voice: subtitles **while they talk** |
| **0.34 s** | after their last word, the whole subtitle is there (English or Japanese) |
| **0.46 s** | for every other language, with an NVIDIA card (1.1 s on the processor) |
| **0.07 s** | to recognise a sentence on an NVIDIA card: **11× faster** than the processor |
| **0.2 s** | to read a sign with five lines with Windows' text reading, 0.4 s with the app's own |
| **0.04 s** | to translate all five lines |
| **No wait** | for reading in VR: the sign has already been read when your wrist comes up |

<p align="center"><img src="images/speed.png" alt="From the last word to its translation, in seconds: what you say in English or Japanese 0.36, what they say in English or Japanese 0.34, other languages on an NVIDIA card 0.46, other languages on the processor 1.1" width="90%"></p>

English and Japanese are this fast **without using your graphics card at all**, so it stays free for VRChat. **Tools in use** on Home shows the times on your own PC.

<details>
<summary><b>How this was measured</b></summary>

Spoken sentences, played to the app in real time on a gaming PC with an RTX 4090, everything offline and without VRChat running. Each time is the middle one of all sentences, until the whole translation is shown. Your speech was in English, theirs in Japanese, "other languages" in Korean with the *Balanced* model, each with the language chosen.

The words shown while someone is talking were measured in the same way, in English and Japanese: each time is that of the middle word. With Whisper on the processor they are nearly two seconds behind.

A slower PC, or a game that keeps it busy, takes longer. So does Whisper on the processor when it has to find out the language first (about twice as long), and languages that are translated online.
</details>

## See it

**A world's rules**, before and after F7:

<img src="images/example_rules.png" alt="A Japanese sign with world rules, and the same sign with English painted in its place" width="100%">

<table>
  <tr>
    <td width="50%" align="center"><img src="images/example_subtitles.png" alt="Two players, and English subtitles of what was said in Japanese"><br><sub><b>What they say</b></sub></td>
    <td width="50%" align="center"><img src="images/example_chatbox.png" alt="A player with a speech bubble: the Japanese translation, and the English original in brackets"><br><sub><b>What you say</b></sub></td>
  </tr>
</table>

**In a real headset**, with the optional context AI: it translates a quiz and says which answer is right.

<p align="center"><img src="images/headset_quiz.png" alt="A view through a VR headset: a Japanese quiz board, and the wrist panel with the translation and the answer" width="70%"></p>

<details>
<summary><b>More: a Korean menu and a Chinese notice</b></summary>

<img src="images/example_menu.png" alt="A Korean menu, and the same menu in English" width="100%">

<img src="images/example_notice.png" alt="A Chinese notice, and the same notice in English" width="100%">
</details>

<sub>Apart from the headset picture, these scenes are drawn for this page. The translations are VRCGaijin's own, made offline.</sub>

## Quick start

1. **[Download the zip](https://github.com/blumisatwork/vrcgaijin/releases/latest/download/VRCGaijin-windows.zip)** (about 480 MB) and unzip it anywhere except Program Files.
2. **Run `VRCGaijin.exe`.** Nothing to install. If Windows says *"Windows protected your PC"*, choose **More info → Run anyway**: the program isn't signed.
3. **Answer the short setup.**
4. **In VRChat, switch on OSC** for the chatbox: Action menu → Options → OSC → Enabled.
5. **Press Start.** What a feature needs is downloaded once, the first time you use it.

**You need** Windows 11 (Windows 10 should work, but is untested), VRChat running on that PC, and SteamVR for the wrist panel and subtitles in VR. On a Quest, start the PC version of VRChat through Steam (Link, Air Link or Virtual Desktop); VRChat on the headset itself can't be translated. It takes about 700 MB, plus [the models you use](#what-gets-downloaded).

## What it does

### 💬 What you say → chatbox

- Shows the translation, your own words, or both.
- **Muted in VRChat means nothing is sent.**
- Breaths, coughs and a lone "uh" are ignored, and quiet background voices too if you like.
- Pause in the middle of a sentence and carry on: the halves are joined and translated as one.
- Knows the names of your friends and worlds, once you add them.

### 🔊 Speak it in their language

- Ten natural voices in 31 languages, and Mandarin voices for Chinese.
- People hear you first, then the translation, about as loud as you spoke.
- It needs a virtual microphone: the one that comes with Steam, or the free [VB-CABLE](https://vb-audio.com/Cable/). The app finds it and tells you the one thing to set in VRChat. While that is set, people hear you only when VRCGaijin is running.

### 📝 What others say → subtitles

- Recognises the language by itself. If you choose English or Japanese under **They speak**, the words appear while the person is still talking.
- **Hears only VRChat**, not your videos, music or calls (Windows 11).
- Skips speech in your own language, music and game sounds.

### 👁 Text you look at

- **VR:** look at a sign, then raise your wrist. Or raise it first and aim with a frame, which is lighter on your PC. Lower it, and it's gone.
- **Desktop:** **F7** paints the translation over the original, in the sign's own colours. **F8** keeps going as you move, **F9** swaps the two languages.
- Menus and lists stay lists, and long sentences are translated whole.
- Knows chat slang: おつかれ, それな and 草, ㅋㅋ and ㅠㅠ, 哈哈 and 666.

### 🧠 Context AI (optional)

For quizzes, puns and proverbs, an AI can look at the whole picture and explain it. It runs only when you ask for a translation.

| | Cost |
|---|---|
| **Groq** | Free, about 1,000 translations a day and 2 a minute |
| **Gemini** | Free, with daily limits |
| **Ollama or LM Studio** on your own PC | Free, no limit, uses your graphics card |
| **Claude, GPT, Grok, Mistral, DeepSeek** | Paid per use |

<sub>These services set their own limits and can change them.</sub>

### 🎨 Your look

<img src="images/example_styles.png" alt="The wrist list in four styles: dark, black, light, and yellow on black" width="100%">

Four styles, and size, position and tilt as you like them, with a preview.

### 🪟 The window

A **Simple view** for every day, or all settings in tabs. In English, Spanish, Japanese, Simplified Chinese and Russian.

<p align="center"><img src="images/window_simple.png" alt="Simple view in English" width="60%"></p>

<details>
<summary><b>More pictures: every tab, the setup, and the other languages</b></summary>

<table>
  <tr>
    <td width="50%" align="center"><img src="images/window_home.png" alt="Home"><br><sub><b>Home</b></sub></td>
    <td width="50%" align="center"><img src="images/window_text.png" alt="Text"><br><sub><b>Text</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/window_my_voice.png" alt="My voice"><br><sub><b>My voice</b></sub></td>
    <td align="center"><img src="images/window_their_voice.png" alt="Their voice"><br><sub><b>Their voice</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/window_look.png" alt="Look"><br><sub><b>Look</b></sub></td>
    <td align="center"><img src="images/window_settings.png" alt="Settings"><br><sub><b>Settings</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/window_setup_1.png" alt="Setup, step 1: VR or desktop"><br><sub><b>Setup:</b> VR or desktop</sub></td>
    <td align="center"><img src="images/window_setup_4.png" alt="Setup, step 4: voice"><br><sub><b>Setup:</b> voice</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/window_setup_5.png" alt="Setup, step 5: the graphics card, with a switch to run Whisper on it"><br><sub><b>Setup:</b> graphics card</sub></td>
    <td align="center"><img src="images/window_simple_ja.png" alt="Simple view in Japanese"><br><sub><b>Japanese</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/window_simple_es.png" alt="Simple view in Spanish"><br><sub><b>Spanish</b></sub></td>
    <td align="center"><img src="images/window_simple_zh.png" alt="Simple view in Chinese"><br><sub><b>Chinese</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/window_simple_ru.png" alt="Simple view in Russian"><br><sub><b>Russian</b></sub></td>
    <td></td>
  </tr>
</table>
</details>

## Languages

From and into any of these (Greek: only from it).

| Language | Read text | Understand speech | Translate offline | Natural voice |
|---|:---:|:---:|:---:|:---:|
| English | ✓ | ⚡ fastest | ✓ | ✓ |
| Japanese | ✓ | ⚡ fastest | ✓ included | ✓ |
| Chinese, Simplified and Traditional | ✓ | ✓ | ✓ included | ✓ Mandarin |
| Korean | ✓ | ✓ | from Korean: ✓ included<br>into Korean: online | ✓ |
| Spanish, French, German, Italian, Russian, Dutch, Turkish, Indonesian, Ukrainian, Swedish, Arabic | ✓ | ✓ | ✓ one click | ✓ |
| Portuguese, Polish | ✓ | ✓ | online | ✓ |
| Vietnamese | – | ✓ | ✓ one click | ✓ |
| Hebrew | – | ✓ | ✓ one click | a Windows voice |
| Thai | ✓ | ✓ | online | a Windows voice |
| Greek | ✓ | – | online | – |

**One click:** in the setup or in Settings → Offline languages. **Online:** through Google Translate's web service, or MyMemory if Google doesn't answer.

### Your graphics card

It is only needed to speed up languages other than English and Japanese. The setup offers what fits your card, and Settings can remove it again.

- **NVIDIA:** the 11× from above, with two files from NVIDIA.
- **AMD and Intel: experimental**, and not tested on many cards yet. VRCGaijin tries it out on your PC first and uses the card only if it gets the words right and beats your processor.

### What gets downloaded

<details>
<summary><b>Sizes</b></summary>

| | Size |
|---|---|
| Text reader | about 30 MB, plus 8 to 14 MB each for Korean, Russian and Ukrainian, Thai, Greek or Arabic |
| Speech recognition for English or Japanese (Parakeet) | about 500 MB each |
| Speech recognition for other languages (Whisper) | 150 MB (*Fast*) to 1.6 GB (*Best*) |
| Telling which language is being spoken | about 75 MB |
| Natural voices | about 130 MB, for Chinese about 364 MB |
| More offline languages | about 130 MB each, Hebrew and Turkish about 290 MB |
| Whisper on an NVIDIA card (optional) | 553 MB, 771 MB on the disk |
| Whisper on an AMD or Intel card (optional, experimental) | 228 MB |

</details>

## Privacy

**Everything can stay on your PC.** Sound is never saved. No account, no advertising, no tracking.

Something is sent only in these cases. The first one you can switch off, the others happen only if you set them up:

| What | When | To |
|---|---|---|
| The text to translate | The language isn't offline on your PC. **Settings → Never send text to online translators** switches this off. | Google or MyMemory |
| The text, and the part of your view it is in | You added a context AI. The picture can be left out. | The AI you chose |
| The sound of what you say | You chose Groq or Windows speech under **My voice → Recognize with** | Groq or Microsoft |
| The sound of what others say | You added a Groq key, unless English or Japanese is chosen under **They speak** | Groq |
| What you or others say, as text | You chose an AI to translate speech too | The AI you chose |

- **New versions:** once a day it looks on GitHub for a newer one. Nothing about you goes with that, and Settings can switch it off.
- **Downloads** come from GitHub, Hugging Face, ModelScope, PyPI (NVIDIA's files) and NuGet (AMD and Intel), which see the request like any other.
- **Your keys** are in `keys.toml` on your PC. Don't share that file.
- **The log** on your PC also holds what was said and read. Settings can keep that out.
- Tell people if you stream or record with subtitles on.

## Questions and problems

<details>
<summary><b>Can I get banned for using it?</b></summary>

VRCGaijin doesn't change VRChat or read its memory. It looks at the picture like recording software, listens to the sound, and writes to the chatbox through OSC, the interface VRChat offers for outside programs. It isn't made or approved by VRChat, though, so nobody can promise anything in VRChat's name.
</details>

<details>
<summary><b>Windows says "Windows protected your PC"</b></summary>

Windows shows this for programs without a paid signature that not many people have downloaded yet. Choose **More info → Run anyway**. Download it only from this page. Each release lists the SHA-256 of the zip, to compare with `Get-FileHash VRCGaijin-windows.zip` in PowerShell.
</details>

<details>
<summary><b>Nothing appears on my wrist</b></summary>

- Is SteamVR running? VRChat started from the Meta PC app runs without it. Start VRChat through Steam.
- **Show in** at the top of the window must be on **VR wrist**.
- Look at the text for a moment, then bring your wrist close to your face. How close is a setting in the Text tab.
- The language of the sign must be ticked under **Text → Read text in**.
</details>

<details>
<summary><b>Nothing appears in the chatbox</b></summary>

- Switch on OSC in VRChat. **Status** on Home then says *VRChat: connected*.
- Are you muted in VRChat? Then nothing is sent, on purpose.
- **My voice → Your microphone now** shows whether you are heard.
</details>

<details>
<summary><b>I see no subtitles</b></summary>

- Subtitles are only for languages other than your own.
- **Their voice → They speak** should be *Detect automatically*, or the language they really speak.
- **Tools in use** on Home shows what the app is waiting for.
</details>

<details>
<summary><b>A translation is wrong</b></summary>

The free translators are small and literal, so slang, jokes and very short sentences are hard for them. A [context AI](#-context-ai-optional) does much better, and for speech it helps to choose the language under **They speak**. Don't rely on a machine translation where a mistake would matter.
</details>

<details>
<summary><b>VRChat stutters</b></summary>

Choose the options marked **✓ light**, use the **frame** in Text → How to read, and take the *Fast* Whisper model or a free Groq key. If Whisper runs on your graphics card, set **Settings → Speech recognition → Run it on** to *CPU only*. A local AI (Ollama, LM Studio) shares the card with VRChat, so switch it off first.
</details>

<details>
<summary><b>How do I update or remove it?</b></summary>

- **Update:** the window tells you when there is a new version. Close VRCGaijin, download the new zip and replace the folder. Your settings, keys and models stay.
- **Remove:** delete the app's folder and `%LOCALAPPDATA%\VRCGaijin`.
</details>

**Something else?** Open an [issue](https://github.com/blumisatwork/vrcgaijin/issues) and attach the zip from **Settings → Save a report**. Your keys, and what was said or read, are left out of it.

## Terms and credits

**Made by [blumisatwork](https://github.com/blumisatwork).** Come and say hello in our VRChat group: **VRCGaijin**, [VRCG.9134](https://vrc.group/VRCG.9134).

**Free to use**, also on stream and in videos. You may pass on the unchanged zip free of charge, but not sell it or pass on a changed version: [full terms](LICENSE.txt). It is built on [open-source software and freely licensed models](THIRD_PARTY.md). Two projects showed the way: [VRCT](https://github.com/misyaguziya/VRCT) and [Kikitan Translator](https://github.com/YusufOzmen01/kikitan-translator).

<sub>VRCGaijin is an independent project. It is not made, endorsed or supported by VRChat Inc., Valve, or any of the services it can work with. All names belong to their owners.</sub>
