# LossHunter AI

**Workers report machine breakdowns on Telegram and get the fix that worked last time. The dashboard shows what breakdowns, slow running, scrap and electricity cost a factory in ringgit.**

This page has the compiled app, its checksum and its license. The source code is not public.

## Demo video




https://github.com/user-attachments/assets/3d309609-63fe-40e5-ac59-aaa8a1c0f6ad




## How it works

1. A worker reports a breakdown to the Telegram bot.
2. The AI checks whether the same fault was fixed before.
3. If it was, the worker gets the approved steps, copied word for word. If only an engineer should do them, the engineer gets the steps instead.
4. If it is new, an engineer is called, repairs the machine and records the fix.
5. A supervisor approves the fix, and it can be used next time.

Code calculates every figure. The AI only matches reports to approved fixes and answers questions.

## Download

**[Download from the Releases page](../../releases/latest)**

| Your computer | File |
|---|---|
| Windows 10 or 11 (64-bit) | `LossHunterAI-Setup-2.1.0.exe` |
| Ubuntu 22.04+ or Debian 12+ (64-bit) | `LossHunterAI-2.1.0.deb` |

Everything is included. You do not need to install Python, Node.js, Docker or a database.

## Install and set up

1. **Install it on one PC** that stays on during working hours. Everyone else uses a browser.
   - **Windows:** run the `.exe` and accept the license agreement. If "Windows protected your PC" appears, click **More info**, then **Run anyway**. It appears because the app is signed with a self-signed certificate.
   - **Linux:** `sudo apt install ./LossHunterAI-2.1.0.deb`
2. **Start LossHunter AI.** A window shows the website address and a **setup code**. Keep this window open while you use the app.
3. **Create the admin account** with the setup code. You can add these now or later:
   - an **OpenAI API key**, for AI matching and the chatbot. Without it, reports are matched by alarm code and wording, and the chatbot is off.
   - a **Telegram bot token** from [@BotFather](https://t.me/BotFather), so workers can report breakdowns.
4. **Set up your factory** in the wizard: shifts, lines, machines, alarm codes and alert limits.
5. **Add your team** on **Users**. Give each worker and engineer a code to send to the bot as `/register CODE`.
6. **Load production counts and electricity bills** on **Load data**.

Your data stays on your PC, in `%LOCALAPPDATA%\LossHunterAI` on Windows or `~/.local/share/LossHunterAI` on Linux. If you add an OpenAI key, breakdown reports and chatbot questions are sent to OpenAI. Reports and replies go through Telegram.

## Check your download

Compare the result with the line for your file in `CHECKSUM.txt`.

Windows (PowerShell):

```powershell
Get-FileHash .\LossHunterAI-Setup-2.1.0.exe -Algorithm SHA256
```

Linux:

```bash
sha256sum LossHunterAI-2.1.0.deb
```

The app also checks its own files each time it starts, and will not run if they were changed.

## License

Free to use under the [End-User License Agreement](EULA.txt). Copying, changing and redistributing the app are not allowed. The open-source components inside it keep their own licenses.

Copyright (c) 2026 Mohamed Irsshad bin Mohamed Ridzuan. All rights reserved. Academic capstone project, not for production use.
