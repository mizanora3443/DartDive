<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="pictures/name-dark.png"><img src="pictures/name-light.png" alt="DartDive by Mizanora" width="420"></picture></p>

# DartDive by Mizanora

**Tell your PC what to do. Type it or say it, and DartDive does it for you.**

DartDive is a small, friendly pointer that floats on your Windows screen and looks at what it is doing. Ask in your own words, with spelling mistakes and all, and it opens the apps, clicks the buttons and writes the text while you watch.

https://github.com/user-attachments/assets/d7b52e90-f835-44d2-979b-7dd4e0131320

**It runs on your own AI:** your ChatGPT or Claude plan, a free one, or one on your own PC. [See how to connect it](#you-control-it-with-your-own-ai).

**[Download DartDive for Windows](https://github.com/mizanora3443/DartDive/releases/latest/download/DartDive.zip)** (87 MB, free)

![DartDive at work](pictures/dartdive.png)

## What it does

- **Does the job.** "opn notepad n write a shopping list", "is my bluetooth on", "put the volume at 30".
- **Shows you where.** "Show me where I change the wallpaper" puts a ring around the right place and lets you click.
- **Writes on your screen.** "Teach me how to send a mail here" puts short numbered notes beside the right boxes, with arrows, on the free places where they cover nothing. When you have done a step, its note gets a tick and the next arrow shows the way.
- **Reads the whole document.** "Read this PDF and tell me how often they mention pumps." It reads all of the PDF, page or letter in front of you, also the parts you don't see, scrolls when it has to, and counts words itself instead of letting the AI guess.
- **Answers questions from long documents.** Give it PDFs with hundreds of pages and a list of questions. It reads everything, answers from the text and can click the choices in a form or practice test. It never hands anything in by itself. This is made for a Claude or ChatGPT plan.
- **Marks words in a PDF.** "Highlight the word pump everywhere in this PDF." It marks them with the mouse, page by page to the end. Tried in Nitro PDF.
- **Shows its keys.** When it uses the keyboard instead of the mouse, a small strip at the bottom edge shows which keys and what for.
- **Understands your screen at once, if you want.** Turn on *Understand my screen at once* under Settings, **Watching**, and DartDive looks at the window in front when you start it, says what it sees and suggests what to do.
- **Works sums out exactly.** "Multiply 9,568,214 by 3,093,062" is calculated on your PC, not guessed by the AI.
- **Watches along, and follows your orders.** "Watch my screen and correct my English." "Tell me only when the download finishes." Say more at any time, such as "answer shorter" or "now only the prices". It can also do something at the moment you name: "when the backup is finished, open Notepad". It looks only when something changed.
- **Understands follow-ups.** "Now the same for Friday", "no, the other one", "continue". You can correct it while it works.
- **Carries on if an AI fails.** If your AI stops in the middle of a job, DartDive tries another one you have connected and finishes, without doing a step twice.
- **Asks first.** Before anything is sent, deleted, bought or changed in an account, you get a card with two buttons. That check runs on your PC and can't be turned off. It knows the buttons in English, Arabic, Kurdish, Spanish, French, German, Turkish and Persian.
- **Tidies your files.** "Sort my downloads by month", "find the PDF about my exam". It asks before it moves anything, and "undo" puts it all back.
- **Prepares mail.** It opens a filled-in draft in Gmail or Outlook. Nothing is sent without your yes.
- **Leaves passwords to you.** On a sign-in page it tells you which website the page really is, puts the cursor in the box, looks away while you type, and then carries on.
- **Never needs the AI for small things.** Opening apps and folders, volume, brightness, battery, time and searches are instant and work without any account.

![DartDive writes four steps beside the boxes of a mail window](pictures/notes.png)

## You control it with your own AI

> [!IMPORTANT]
> **DartDive is the eyes and the hands. The brain is yours.** Connect the AI you already use, such as your ChatGPT or Claude plan, a free one, or one that runs on your own PC, and it works your computer for you. You can change the brain at any time, and there is no DartDive subscription.

![Choosing a brain in the settings](pictures/settings.png)

**How it works**

1. You ask, by typing or by voice.
2. DartDive looks at the window in front and sends it, with your words, to the AI you chose.
3. Your AI answers with steps, such as "open Notepad" or "click Save".
4. DartDive checks each step on your PC, moves the pointer there where you can see it, and does it. Anything that sends, deletes or buys waits for your yes.

**Which one is for you?**

| Your AI | Cost | Sees pictures |
|---|---|---|
| Your ChatGPT plan | counts toward your plan | yes |
| Your Claude plan | counts toward your plan | yes |
| Free AI, with your own free OpenRouter key | nothing, 50 looks a day | no |
| An AI on this PC, with Ollama | nothing, and nothing leaves your PC | if the model can |
| Your own key: Google, OpenAI, Anthropic, OpenRouter or another service | you pay that service | if the model can |

**Connect it, step by step**

The first time, the settings open by themselves and lead you through three steps: choose your AI, connect it, try it. Later, right-click DartDive, choose **Settings**, then **AI**, and pick one:

- **ChatGPT plan.** Install Codex from OpenAI. In DartDive choose *My ChatGPT plan* and press *Sign in*. You sign in with OpenAI itself; DartDive never sees your password.
- **Claude plan.** Install Claude Code from claude.com. In DartDive choose *My Claude plan* and press *Sign in*. You sign in with Anthropic itself.
- **Free AI.** Make a free account at openrouter.ai, create a key, paste it in DartDive and press *Save key*.
- **AI on this PC.** Install Ollama from ollama.com and download a model with it. In DartDive choose that model.
- **Your own key.** Choose the service, paste your key, press *Save key* and choose a model.

Then press **Test it** (later: **Test this brain**). DartDive shows it a picture and gives it a small job, and tells you whether it sees and whether it knows how to work your PC. Now close the settings, click DartDive and type what you want.

DartDive is not made by, or connected to, any of these companies.

## Install

1. Download [DartDive.zip](https://github.com/mizanora3443/DartDive/releases/latest/download/DartDive.zip) and unpack it anywhere, for example in Documents.
2. Open `DartDive.exe`. Windows may show "Windows protected your PC", because the program is new and not signed. Choose *More info*, then *Run anyway*.
3. The first time, the settings open by themselves on the part that glows. Connect your AI there, as described above.
4. From then on you find DartDive among your apps in the Start menu.

DartDive keeps itself up to date: from version 1.4 on it gets new versions by itself, checks that they really come from us, and changes over when you don't use the PC. If a new version doesn't work, the one before it comes back.

Needs Windows 11 or 10 (64-bit); it was made and tested on Windows 11. Talking needs a one-time 460 MB download; DartDive asks before it starts.

## Using it

| To | Do this |
|---|---|
| Type | Click the dark pill, or press Ctrl+Alt+T |
| Talk | Click DartDive’s face, or press Ctrl+Alt+G. It listens to all your microphones, uses the one that hears you, and shows the words it heard |
| Take its notes away | Click a note, press Esc, or say "clear the screen" |
| Stop, and turn the microphone off | The round button, Esc twice, or push the mouse into the top-left corner |
| Take over | Just use your mouse. DartDive waits, looks again and carries on |

## Make it yours

Settings, **Look**: six colours, the size, dark or light glass and how much shows through it, the font (Windows, Aptos if it is on your PC, a serif like Claude's or a clean one like ChatGPT's), and what is around the dart. It can rest in a soft circle of cloud, fly on the spot with the air rushing past, do both, or stay plain. **Cloud and flying** in the right-click menu turns it off and on.

**Making a video?** DartDive hides itself from screen recordings and shared screens. Turn on **Let recordings and other assistants see me** under Look, and recordings, shared screens and other screen assistants can see it.

![DartDive resting in its cloud, and flying](pictures/motion.webp)

## Your privacy

- Your voice is understood on your PC and is never uploaded. The only exception is **Live talk** (Settings, **Watching**), which you open yourself and which needs your own OpenAI key: while you use it, your voice and everything on the screen you share go to OpenAI.
- *Understand my screen at once* is off until you turn it on. Then a picture of the window in front goes to the brain you chose when you start DartDive, open its bar or begin to talk, before you ask for anything. Windows that look private are skipped.
- While a job runs, the text of the window in front goes to the brain you chose, with a picture of it if that brain can see. DartDive asks before it reads a window that looks private, such as a bank. For file jobs it also gets the names of the files, and the text of a file only when DartDive reads it for you. When you ask about a whole document, its text goes there too, not only what you see.
- Your own AI also gets the titles of your other open windows and the names of the programs on your PC, so that DartDive can find the right one. Titles that look private are left out. The free AI gets neither, nor the steps of earlier jobs.
- With a Claude plan, DartDive can search the web when it doesn't know something. The search question then goes out through your plan.
- Keys are encrypted on your PC. DartDive has no server of its own and collects nothing.
- Once a day DartDive asks this page for the newest version number, and downloads a new version (about 90 MB) when there is one. GitHub sees your internet address, as with every visit; nothing about you is sent. Turn it off under Settings, **About**, *Update by itself*.
- What you asked and what DartDive answered is under Settings, **History**, only while DartDive runs. It is never saved, *Forget all* clears it at once, and you can turn it off under **How it behaves**.
- Things you ask it to remember ("remember that my sister is called Sara") stay in a file on your PC and go to your brain with your requests. Remove them under Settings, **How it behaves**.
- Also kept on your PC: a list of the files it moved, so that "undo" works, and a fault log with times and errors, not with what you asked.
- To remove DartDive, turn off *Show in the Start menu* under Settings, **Using it**, then delete the program folder and `%LOCALAPPDATA%\DartDive`, where the settings are.

## If something doesn't work

Open Settings, **About**, and press **Check now**. DartDive looks at its brain, the microphone, the text reader, the voice part and the internet, and says in plain words what is missing.

Still stuck, or do you have an idea? Press **Send feedback** on the same page. It opens our GitHub page, where you write it yourself. Everyone can read it, so leave out private things.

## Good to know

DartDive works on the main screen only. It can't control programs that run as administrator, the lock screen or Windows permission questions. AI makes mistakes: watch it when it matters.

DartDive is made by Mizanora.

© 2026 Mizanora. All rights reserved.
