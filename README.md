<p align="center">
  <img src="images/banner.png" alt="VRCGaijin: read and speak any language in VRChat" width="100%">
</p>

<p align="center">
  <b>A free translator for VRChat, in VR and on desktop.</b><br>
  Read signs in your own language, talk to people who don't share it, and see subtitles of what they say.
</p>

<p align="center">
  <a href="https://github.com/blumisatwork/vrcgaijin/releases/latest/download/VRCGaijin-windows.zip"><b>⬇ Download for Windows</b></a>
  &nbsp;·&nbsp; <a href="#quick-start">Quick start</a>
  &nbsp;·&nbsp; <a href="#what-it-does">What it does</a>
  &nbsp;·&nbsp; <a href="#languages">Languages</a>
  &nbsp;·&nbsp; <a href="#privacy">Privacy</a>
  &nbsp;·&nbsp; <a href="#questions-and-problems">Questions and problems</a>
</p>

---

| | You can | How |
|---|---|---|
| 👁 | **Read any sign** | Look at it and raise your wrist, like checking a watch. On desktop, press F7 and the translation is painted over the sign. |
| 💬 | **Talk through the chatbox** | Speak your language. Your words appear over your head in theirs. |
| 🔊 | **Or speak in their language** | A natural voice says the translation into VRChat for you. |
| 📝 | **Understand what others say** | Subtitles in your view, in your language, that only you can see. |

Reading, speech recognition, translation and voices all run **on your own PC**. No account, no key, no daily limit, and your graphics card stays free for VRChat.

**⚡ And it is fast.** Your words appear in the chatbox **while you are still talking**, in their language, about half a second behind your voice. And a third of a second after your last word, all of it is there:

<p align="center"><img src="images/speed.png" alt="From the last word to its translation, in seconds: what you say in English or Japanese 0.36, what they say in English or Japanese 0.34, other languages on an NVIDIA card 0.46, other languages on the processor 1.1" width="90%"></p>

<sub>How this was measured is [further down](#how-fast-is-it).</sub>

## See it

**A world's rules.** Left: the sign. Right: after F7.

<img src="images/example_rules.png" alt="A Japanese sign with world rules, and the same sign with English painted in its place" width="100%">

**A café menu in Korean**

<img src="images/example_menu.png" alt="A Korean menu, and the same menu in English" width="100%">

**A notice in Chinese**

<img src="images/example_notice.png" alt="A Chinese notice, and the same notice in English" width="100%">

**Talking**

<table>
  <tr>
    <td width="50%" align="center"><img src="images/example_subtitles.png" alt="Two players, and English subtitles of what was said in Japanese"><br><sub><b>What they say:</b> subtitles, with the original words underneath if you like</sub></td>
    <td width="50%" align="center"><img src="images/example_chatbox.png" alt="A player with a speech bubble: the Japanese translation, and the English original in brackets"><br><sub><b>What you say:</b> the chatbox, in their language and yours</sub></td>
  </tr>
</table>

<sub>These scenes are drawn for this page. The translations are VRCGaijin's own, made offline on a PC. In VRChat the chatbox bubble has VRChat's own look.</sub>

**In a real headset, with the optional context AI switched on.** The panel on the wrist translates a quiz and says which answer is right:

<p align="center"><img src="images/headset_quiz.png" alt="A view through a VR headset: a Japanese quiz board, and the wrist panel with the translation and the answer" width="70%"></p>

## Quick start

1. **[Download VRCGaijin-windows.zip](https://github.com/blumisatwork/vrcgaijin/releases/latest/download/VRCGaijin-windows.zip)** (about 480 MB) and unzip it anywhere except Program Files. Keep the whole folder together.
2. **Run `VRCGaijin.exe`.** There is nothing to install. Windows may say *"Windows protected your PC"*, because the program isn't signed: choose **More info → Run anyway**.
3. **Answer the short setup:** VR or desktop, what you want to read, whether you want an AI, your voice and your graphics card. The last page shows which of your languages are translated on your PC, and offers the download for the others.
4. **For the chatbox, switch on OSC in VRChat:** Action menu → Options → OSC → Enabled.
5. **Press Start.**

The first time you use a feature, its model is downloaded, once. The window says so while it happens.

<table>
  <tr>
    <td width="50%"><img src="images/window_setup_1.png" alt="Setup, step 1: VR or desktop"></td>
    <td width="50%"><img src="images/window_setup_4.png" alt="Setup, step 4: voice"></td>
  </tr>
</table>

### You need

- **Windows 11**, 64-bit. It should also run on Windows 10, but it has only been tested on 11, and hearing VRChat alone needs 11.
- **VRChat running on that PC.** On a Quest, start the PC version of VRChat **through Steam** (Link, Air Link or Virtual Desktop). VRChat running on the headset itself can't be translated.
- **SteamVR** for the wrist panel and the subtitles in the headset. Desktop play doesn't need it.
- **Disk space:** about 700 MB, plus the models you use (listed [below](#what-gets-downloaded)).

## What it does

### 👁 Text you look at

**In VR**
- **Look, then raise your wrist.** Look at some text for a moment, then raise your wrist close to your face. The translation is there, as a clear list or as the picture with the text replaced. Left or right wrist.
- **Or aim with a frame.** Raise your wrist first and fit the text into the frame that appears. It turns green when it has it. This is lighter on your PC, because it reads only while you aim.
- It reads your real headset view, not the smaller picture in the window on your monitor, so small labels work too.
- Lower your wrist and it's gone. Nothing blocks your view and no button is needed.

**On desktop**
- **F7** translates what is on the screen, painted over the original in the sign's own colours. Press it again to clear it.
- **F8** keeps translating as you move around.

**In both**
- Rules, menus and lists stay lists, line by line. Text that runs over several lines is translated as one sentence.
- Wood grain, carpets and neon lights aren't turned into nonsense: what the reader isn't sure about is left out.
- Chat words that translators get wrong are translated from a glossary of the app's own: おつかれ, それな and 草, ㅋㅋ and ㅠㅠ, 哈哈 and 666.
- What is already in your language is left alone, and so are names.
- It can save a screenshot of each translation, since VRChat's own camera can't see overlays.

### 💬 What you say → chatbox

- Speak normally. It appears in the chatbox as **translation (original)**, only the translation, or only your words.
- **It appears while you talk:** the first words less than a second after you begin, then more about every second, as often as VRChat accepts messages. The moment you pause, the whole sentence is there.
- Pause in the middle of a sentence and carry on: the halves are joined and translated again as one.
- **Muted in VRChat means nothing is sent.**
- Breaths, coughs and bumps are ignored, and so is an "uh" on its own. With **Ignore quiet sounds**, people further away and background noise are too.
- Add the names of friends and worlds: Whisper listens for them, and the AI keeps them as written.
- Messages too long for VRChat's 144 characters are sent as pages, with time to read each one.
- It uses the same microphone as VRChat, and changes nothing about it.

### 🔊 Speak it in their language

- A natural voice says the translation in VRChat, for people who don't read the chatbox. There are ten voices to choose from, for women and men, in 31 languages, and Mandarin voices for Chinese.
- Your own microphone is mixed in: people hear you first, then the translation, about as loud as you spoke.
- It waits until you pause, and it stays quiet while you're muted.
- VRChat can only listen to a microphone, so the voice needs a virtual one: the one that comes with Steam, or the free [VB-CABLE](https://vb-audio.com/Cable/). The app finds it and tells you the one thing to set in VRChat. While VRChat uses it, people hear you only while VRCGaijin is running.

### 📝 What others say → subtitles

- Low in your view in VR, at the bottom of the window on desktop. They are only for you and never go to the chatbox.
- The language is recognised by itself, sentence by sentence.
- **Or say which one it is:** with English or Japanese chosen under **They speak**, recognition is faster and more accurate, and the words appear **while the person is still talking**.
- **Only VRChat is heard:** no videos, music or calls from other programs (Windows 11).
- Speech in your own language is skipped, so in a mixed room you see only what you need.
- Music and game sounds are left out: only what sounds like speech is translated.

### 🧠 Context AI (optional)

Free translators take one line at a time. That is fine for signs and talk, but quizzes, puns and proverbs need the whole picture. If you like, an AI looks at what you were looking at, explains it and translates it as a whole. It runs only when you ask for a translation, never in the background.

| | Cost | Key from |
|---|---|---|
| **Groq** | Free, about 1,000 translations a day and 2 a minute | console.groq.com/keys |
| **Gemini** (Google) | Free tier with daily limits | aistudio.google.com |
| **On your own PC**: Ollama or LM Studio | Free, no limit, uses your graphics card | none |
| **Claude** (Anthropic) | Paid per use | console.anthropic.com |
| **ChatGPT / GPT** (OpenAI) | Paid per use, not part of a ChatGPT subscription | platform.openai.com/api-keys |
| **Grok** (xAI) | Paid per use | console.x.ai |
| **Mistral** | Paid per use | console.mistral.ai |
| **DeepSeek** | Paid per use, servers in China | platform.deepseek.com |

<sub>Free limits are set by these services and can change. If the AI doesn't answer, you get the free translation instead.</sub>

### 🎨 Your look

<img src="images/example_styles.png" alt="The wrist list in four styles: dark, black, light, and yellow on black" width="100%">

Four styles, and sliders for text size, box width, how solid the box is, height, distance, how many lines stay and for how long. The wrist panel can be moved, tilted and resized. A preview shows every change, and it applies at once, even with the headset on.

### And also

- **⇄ or F9** swaps the two languages, when it's your turn to practise.
- **Simple view** with only what you need every day, or **all settings** in tabs.
- **The window comes in English, Spanish, Japanese, Simplified Chinese and Russian.**
- **Tools in use** shows what is running, whether it works, and where every tenth of a second goes.
- **Every choice is marked:** ★ best, ✓ light, ▲ heavy, ♥ free, $ paid.
- **It stops by itself** when you close VRChat, and carries on when you come back.
- **It tells you in the headset** when something stops working, such as a microphone that is gone.
- **Save a report** makes one zip for asking for help, without your keys and without anything that was said or read.

## The window

<table>
  <tr>
    <td width="50%" align="center"><img src="images/window_home.png" alt="Home"><br><sub><b>Home</b>: languages, what to translate, and what is going on</sub></td>
    <td width="50%" align="center"><img src="images/window_text.png" alt="Text"><br><sub><b>Text</b>: what gets read, and how</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/window_my_voice.png" alt="My voice"><br><sub><b>My voice</b>: chatbox and spoken translation</sub></td>
    <td align="center"><img src="images/window_their_voice.png" alt="Their voice"><br><sub><b>Their voice</b>: subtitles</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/window_look.png" alt="Look"><br><sub><b>Look</b>: with a preview</sub></td>
    <td align="center"><img src="images/window_settings.png" alt="Settings"><br><sub><b>Settings</b>: translators, languages and keys</sub></td>
  </tr>
</table>

**Simple view**: the two languages, what to translate, and Start.

<p align="center"><img src="images/window_simple.png" alt="Simple view in English" width="60%"></p>

The same in Japanese, Spanish, Chinese and Russian:

<table>
  <tr>
    <td width="50%"><img src="images/window_simple_ja.png" alt="Simple view in Japanese"></td>
    <td width="50%"><img src="images/window_simple_es.png" alt="Simple view in Spanish"></td>
  </tr>
  <tr>
    <td><img src="images/window_simple_zh.png" alt="Simple view in Chinese"></td>
    <td><img src="images/window_simple_ru.png" alt="Simple view in Russian"></td>
  </tr>
</table>

## How fast is it?

| After the last word | Time |
|---|---|
| What you say in English or Japanese → chatbox | **0.36 s** |
| What others say in English or Japanese → subtitles | **0.34 s** |
| Other languages, with Whisper on an NVIDIA card | **0.46 s** |
| Other languages, with Whisper on the processor | 1.1 s |

| While someone is still talking | First words | Then it is behind the voice by |
|---|---|---|
| What you say → chatbox | **0.75 s** after you begin | **0.5 s** |
| What others say → subtitles | **1.6 s** after they begin | **0.6 s** |

| A sign with five lines | Time |
|---|---|
| Reading it | 0.4 s, or 0.2 s with Windows' own text reading |
| Translating all five lines | 0.04 s |

In VR with **Look at the text, then raise my wrist**, the sign has already been read when your wrist comes up.

<sub>**How it was measured:** spoken sentences played to the app in real time, on a gaming PC with an RTX 4090, everything offline and without VRChat running. Each time is the middle one of all sentences, from the end of the last word until the whole translation is shown. Your speech was measured in English, theirs in Japanese, and "other languages" in Korean with the *Balanced* model, each with the language chosen. The words shown while someone is talking were measured in the same way, in English and Japanese: each time is that of the middle word. With Whisper on the processor they are nearly two seconds behind. What you and others say in English or Japanese, and the signs, use only the processor. On a slower PC, or while a game keeps it busy, each step takes longer. Whisper on the processor needs about twice as long when it has to find out the language first, and languages that are translated online also wait for the internet.</sub>

**Tools in use** on Home shows these times for your own PC, step by step.

### Your graphics card

English and Japanese are at full speed without it, on any PC. For every other language it can help:

| Your card | Whisper runs on |
|---|---|
| **NVIDIA** | the card, about 0.07 s a sentence instead of 0.8 s (measured on an RTX 4090), once two files from NVIDIA are here (553 MB) |
| **AMD** or **Intel** | the processor, or **as an experiment** the card, with 228 MB of files. If the processor is too slow for you, a free Groq key does it online |

The setup looks which card you have and offers what helps it. Later this is under **Settings → Speech recognition → Graphics card**, where **Remove** undoes it. While Whisper uses the card, it shares it with VRChat.

**About AMD and Intel:** this is new, and has not been tested on many cards. So VRCGaijin tries it out on your PC first, with a sentence it knows, and only uses the card if the words are right and it is faster than your processor. Whisper then runs as a program of its own: if the card's driver crashes, VRCGaijin goes on, with the processor. It is for the *Balanced* model. Does it work on your card, or not? Tell us in the VRChat group or under Issues, with the name of the card.

<p align="center"><img src="images/window_setup_5.png" width="60%" alt="Setup, step 5: the graphics card, with a switch to run Whisper on it"></p>

## Languages

You can translate from and into any of these (Greek: only from it).

| Language | Read text | Understand speech | Translate offline | Natural voice |
|---|:---:|:---:|:---:|:---:|
| English | ✓ | ✓ very fast | ✓ | ✓ |
| Japanese | ✓ | ✓ very fast | ✓ included | ✓ |
| Chinese, Simplified and Traditional | ✓ | ✓ | ✓ included | ✓ Mandarin |
| Korean | ✓ | ✓ | from Korean: ✓ included<br>into Korean: online | ✓ |
| Spanish, French, German, Italian, Russian, Dutch, Turkish, Indonesian, Ukrainian, Swedish, Arabic | ✓ | ✓ | ✓ one click | ✓ |
| Portuguese, Polish | ✓ | ✓ | online | ✓ |
| Vietnamese | – | ✓ | ✓ one click | ✓ |
| Hebrew | – | ✓ | ✓ one click | a Windows voice |
| Thai | ✓ | ✓ | online | a Windows voice |
| Greek | ✓ | – | online | – |

- **One click:** a switch on the last page of the setup, or **Download** in Settings → Offline languages. You can remove it there again. If you do neither, the app downloads it the first time it is needed; until then the text goes online.
- **Online:** the text goes to Google Translate's web service, or to MyMemory if Google doesn't answer.
- Offline translation goes through English, so Japanese → Korean, for example, counts as "into Korean".

### What gets downloaded

Offline translation for Japanese, Korean and Chinese is already in the zip. The rest comes when you first use it, once:

| | Size |
|---|---|
| Text reader | about 30 MB, plus 8 to 14 MB each for Korean, Russian and Ukrainian, Thai, Greek or Arabic |
| Speech recognition for English or Japanese (Parakeet) | about 500 MB each |
| Speech recognition for other languages (Whisper) | 150 MB (*Fast*) to 1.6 GB (*Best*) |
| Telling which language is being spoken | about 75 MB |
| Natural voices | about 130 MB, for Chinese about 364 MB |
| More offline languages | about 130 MB each, Hebrew and Turkish about 290 MB |
| NVIDIA's files, for Whisper on the graphics card (optional: a switch in the setup, or a button in Settings) | 553 MB, 771 MB on the disk |
| The files for Whisper on an AMD or Intel card (experimental, optional) | 228 MB |

## Hotkeys

| Key | What it does |
|---|---|
| **F7** | Desktop: translate what is on the screen, or clear it |
| **F8** | Desktop: keep translating, on or off |
| **F9** | Swap the two languages |

They work while VRCGaijin is running and can be changed in the settings file.

## Privacy

**Everything can stay on your PC.** Your view is read there, and so is what you and others say. Sound is never saved. There is no account, no advertising, no tracking and no statistics.

Something is sent only in these cases. The first one you can switch off; the others happen only if you set them up:

| What | When | To |
|---|---|---|
| The text to translate | The language isn't offline on your PC. **Settings → Never send text to online translators** switches this off. | Google or MyMemory |
| The text, and the part of your view it is in | You added a context AI. The picture can be left out. | The AI you chose |
| The sound of what you say | You chose Groq or Windows speech under **My voice → Recognize with** | Groq or Microsoft |
| The sound of what others say | You added a Groq key, unless English or Japanese is chosen under **They speak** | Groq |
| What you or others say, as text | You chose an AI to translate speech too | The AI you chose |

- **New versions:** once a day, when VRCGaijin opens, it looks on GitHub whether there is a newer one. Nothing about you or your settings goes with that, and nothing is installed by itself. **Settings → Tell me when there is a new version** switches it off, and it doesn't look at all while **Never send text to online translators** is ticked.
- **Models** are downloaded from GitHub, Hugging Face and ModelScope, NVIDIA's files from PyPI, and those for AMD and Intel cards from NuGet and Hugging Face. Those sites see the request for the file, as with any download.
- **Your keys** are kept in a file on your PC (`keys.toml`). Don't share that file.
- **The log** on your PC also holds what was said and read, which helps when something goes wrong. **Settings → Keep what was said and read out of the log file** switches that off.
- What you do with other people's words is up to you: tell people if you stream or record with subtitles on.

## Questions and problems

<details>
<summary><b>Can I get banned for using it?</b></summary>

VRCGaijin doesn't change VRChat, doesn't add anything to it and doesn't read its memory. It looks at the picture, the way recording software does, listens to the sound, and writes to the chatbox through OSC, the interface VRChat offers for outside programs. It isn't made or approved by VRChat, though, so nobody can give you a promise in VRChat's name.
</details>

<details>
<summary><b>Windows says "Windows protected your PC"</b></summary>

Windows shows this for programs without a paid signature that not many people have downloaded yet. Choose **More info → Run anyway**. Download VRCGaijin only from this page. Each release lists the SHA-256 of the zip, so you can check your copy in PowerShell with `Get-FileHash VRCGaijin-windows.zip`.
</details>

<details>
<summary><b>Nothing appears on my wrist</b></summary>

- **Is SteamVR running?** VRChat started from the Meta PC app runs without it, and then nothing can be shown in the headset. Start VRChat through Steam.
- **Show in** at the top of the window must be on **VR wrist**.
- Look at the text for a moment first, then bring your wrist close to your face, as if to read a watch. How close is a setting in the Text tab.
- The language of the sign must be ticked under **Text → Read text in**.
</details>

<details>
<summary><b>Nothing appears in the chatbox</b></summary>

- Switch on OSC in VRChat: **Action menu → Options → OSC → Enabled**. **Status** on Home then says *VRChat: connected*.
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

The free translators are small and literal, and slang, jokes and very short sentences are hard for them. A [context AI](#-context-ai-optional) does much better. For speech, choosing the language under **They speak** helps too. Don't rely on a machine translation where a mistake would matter.
</details>

<details>
<summary><b>VRChat stutters</b></summary>

Choose the options marked **✓ light**, use the **frame** in Text → How to read, and take the *Fast* Whisper model or a free Groq key. If Whisper runs on your graphics card, set **Settings → Speech recognition → Run it on** to *CPU only*. A local AI (Ollama, LM Studio) shares the graphics card with VRChat, so switch it off first.
</details>

<details>
<summary><b>Does it work without VR?</b></summary>

Yes. Choose **Desktop overlay**. Signs are translated on the screen with F7, and the chatbox, the spoken translation and the subtitles work as well.
</details>

<details>
<summary><b>How do I update or remove it?</b></summary>

- **Update:** VRCGaijin tells you at the top of the window when there is a new version. Close it, download the new zip and replace the folder. Your settings, keys and models are kept in `%LOCALAPPDATA%\VRCGaijin`, so nothing is lost.
- **Remove:** delete the app's folder and `%LOCALAPPDATA%\VRCGaijin`.
</details>

**Something else?** Open an [issue](https://github.com/blumisatwork/vrcgaijin/issues). **Settings → Save a report** makes a zip you can attach. Your keys and everything that was said or read are left out of it. If the app closed by itself, start it again and then save the report: it says where the app stopped.

## Terms and credits

**Made by [blumisatwork](https://github.com/blumisatwork).** Come and say hello in our VRChat group: **VRCGaijin**, [VRCG.9134](https://vrc.group/VRCG.9134).

VRCGaijin is **free to use**, also on stream and in videos. You may pass on the unchanged zip free of charge. You may not sell it or pass on a changed version. The full terms are in [LICENSE.txt](LICENSE.txt).

It is built on open-source software and freely licensed language models: [everything it uses, with licences](THIRD_PARTY.md). Two projects showed the way: [VRCT](https://github.com/misyaguziya/VRCT) and [Kikitan Translator](https://github.com/YusufOzmen01/kikitan-translator).

<sub>VRCGaijin is an independent project. It is not made, endorsed or supported by VRChat Inc., Valve, or any of the translation and speech services it can work with. All names belong to their owners.</sub>
