# Telegram GPT Bot (SQLite memory)

🌐 **[← Українська версія](README.md)**

This is a simple Telegram bot that works as a chat with an OpenAI model through the API.
The bot supports:
- conversation memory (SQLite)
- a button menu
- exporting history to .txt
- short / detailed response modes
- changing the system prompt directly in Telegram

It is easy to use, even if you are new to programming and Python. Follow the steps below in order for your first setup.

This guide is for **Windows**. You need an internet connection, Telegram, Python 3.12.10, a Telegram bot token and, for real AI answers, an OpenAI API key. Git and VS Code are optional. API usage may incur charges.

<p align="center">
  <img src="https://github.com/user-attachments/assets/159d5b96-8e4b-439f-92c7-7db003cadf32" alt="Bot menu and response length settings" width="500" />
  <br />
  <em>Bot menu and response length settings</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/6de1b8f4-b119-4d38-a8d6-0c96f17f95e5" alt="Starting the bot and the help menu" width="500" />
  <br />
  <em>Starting the bot and the help menu</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/a19120b2-75a3-455b-8253-31e08554607e" alt="Example conversation and system instruction" width="500" />
  <br />
  <em>Example conversation and system instruction</em>
</p>

---

## 1. Get the project folder

**Option A — download from GitHub:**

1. Open the [project page](https://github.com/Marina4e/telegram_with_ai_bot_pet_project_for_friend).
2. Click the green **Code** button, then **Download ZIP**.
3. Open **Downloads**, right-click the ZIP file and select **Extract All**.
4. Choose a convenient location, such as your **Desktop** or a folder on drive **D:**, and click **Extract**.

**Option B — receive the folder:** copy the project folder from someone you trust, or extract the ZIP file they provide as described above. Do not share someone else’s `.env`, keys, `.venv`, or private chat database; create your own settings using this guide.

Open the folder containing **`bot.py`**, **`requirements.txt`**, **`config.py`**, and **`.env.example`**. Sometimes extraction creates a folder inside another similarly named folder; open the inner folder until you can see these files. This is the **project folder** in the steps below.

---

## 2. Install Python 3.12.10

We recommend **Python 3.12.10, 64-bit** for this setup; this version was used to run the project successfully. Some pinned dependencies may not install on newer Python versions. You can keep any other Python versions already installed.

1. Visit the official [Python 3.12.10 download page](https://www.python.org/downloads/release/python-31210/).
2. Scroll to **Files** and select **Windows installer (64-bit)**. For a typical Intel/AMD PC, do not choose the *embeddable package* or ARM64 installer.
3. Open the downloaded installer. If available, check **Add python.exe to PATH**. If offered, leave **Python Launcher** enabled.
4. Click **Install Now**, wait for installation to finish and close old terminal windows.

On an ARM-based Windows device, choose the appropriate installer and check dependency compatibility separately.

---

## 3. Create your Telegram bot

1. Open the official [@BotFather](https://t.me/BotFather) in Telegram and click **Start**.
2. Send `/newbot`.
3. Enter a display name, for example `My AI Assistant`.
4. Enter a unique username ending in `bot`, for example `my_new_ai_assistant_bot`.
5. BotFather will give you a **token**. Keep it for the `.env` file.

Your token is a secret credential that controls the bot. Never publish or share it. If it is exposed, revoke and replace it through BotFather.

---

## 4. Create your `.env` settings file

`.env.example` is the template included with the project. Create your own `.env` file **in the same folder as `bot.py`**.

### Using Notepad

1. Right-click `.env.example` and open it with **Notepad**.
2. Select **File → Save As…**.
3. Choose the project folder. Type `".env"` including quotation marks as the file name and choose **All files** as the file type. Choose **UTF-8** encoding if available.
4. Click **Save**. Check that the file is named exactly `.env`, not `.env.txt`. In File Explorer, enable **View → Show → File name extensions** if needed.
5. Open the new `.env` in Notepad and replace the values after `=` in the relevant lines. You can leave the other template settings in place.

```dotenv
TELEGRAM_BOT_TOKEN=YOUR_BOTFATHER_TOKEN
OPENAI_API_KEY=YOUR_OPENAI_API_KEY
OPENAI_MODEL=gpt-5-nano
OPENAI_FALLBACK_MODEL=gpt-4o-mini
FAKE_MODE=0
ALLOWED_USER_ID=
```

The uppercase values are placeholders: replace them with your own credentials. Edit the existing lines rather than creating duplicates. Model names are examples; access depends on your API account. The template may also specify `gemini` as the fallback provider, which requires a separate `GEMINI_API_KEY`. `HISTORY_LIMIT` controls how many recent messages are sent as context.

Create an OpenAI key in the [OpenAI API dashboard](https://platform.openai.com/api-keys). ChatGPT Plus does not automatically cover API usage: check your API access, billing and pricing. **Never publish `.env` or share your keys.** Press **Ctrl + S** to save.

To test Telegram without real AI answers, temporarily set `FAKE_MODE=1`. You still need the Telegram token. For real responses, set `FAKE_MODE=0`, add a valid OpenAI key and restart the bot.

> **Privacy:** an empty `ALLOWED_USER_ID` allows anyone who finds the bot to use it. You can leave it empty briefly for initial testing, but complete section 7 promptly and avoid confidential messages until access is restricted.

---

## 5. Run without VS Code: File Explorer and PowerShell

### First run

1. Open the project folder in Windows File Explorer. Make sure you can see `bot.py` and `requirements.txt`.
2. Click the address bar at the top, type `powershell` and press **Enter**. PowerShell opens in that folder. To check, type `dir`: the list should include `bot.py` and `requirements.txt`.
3. Check Python 3.12:

   ```powershell
   py -3.12 --version
   ```

   The expected result is `Python 3.12.10`. If `py` is not recognized or Python 3.12 is not found, check the Python Launcher installation or see Troubleshooting below.

4. Create a virtual environment for the project:

   ```powershell
   py -3.12 -m venv .venv
   ```

   The `.venv` folder holds a separate Python environment and the bot’s packages. Usually you only do this once. There is no need to activate it separately.

5. Install the dependencies and wait for the command to finish without `ERROR`:

   ```powershell
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   ```

6. Start the bot:

   ```powershell
   .\.venv\Scripts\python.exe bot.py
   ```

7. Open your bot in Telegram using the username you created with BotFather. Click **Start** or send `/start`, then restrict access as described in section 7.

### Later runs

Open PowerShell in the project folder again and run:

```powershell
.\.venv\Scripts\python.exe bot.py
```

Keep the terminal open while the bot is running. To stop it, press **Ctrl + C** in PowerShell. Closing the terminal, switching off the computer or putting it to sleep stops the bot. A separate server is needed for continuous operation.

---

## 6. Alternative: run with Visual Studio Code

**VS Code** is an optional editor. It is different from the full Visual Studio application and Visual C++ Build Tools.

1. If you want, install [Visual Studio Code](https://code.visualstudio.com/).
2. In VS Code select **File → Open Folder…** and open the folder containing `bot.py`.
3. Open `.env` from the file list and edit it as described in section 4. If it does not exist, copy `.env.example`, name the copy `.env`, fill it in and save.
4. Select **Terminal → New Terminal**. Type `dir` to make sure you can see `bot.py`.
5. Run the same first-run commands from section 5: `py -3.12 --version`, create `.venv`, install dependencies and start the bot. If `.venv` and the dependencies are already set up, you only need the final start command.

---

## 7. Restrict access using a Telegram ID

1. For the first run, temporarily leave `ALLOWED_USER_ID=` empty and start the bot. Access is open to everyone during this time, so complete the following steps promptly.
2. Send `/whoami` to your bot or click **🆔 ID** in its menu. The bot will show your **numeric Telegram ID**. This is not your username or token.
3. Stop the bot in the terminal with **Ctrl + C**.
4. Open `.env` and insert your ID with no spaces, for example:

   ```dotenv
   ALLOWED_USER_ID=123456789
   ```

   This number is only an example. Use your own numeric ID: an empty or invalid value leaves access open to everyone.

5. Save the file and restart the bot using the command in section 5. Test access from your account and, if possible, another account.

Only **one ID** is supported. If the bot is for a friend, ask them to send `/whoami` to your bot and enter their ID instead of yours: regular functions will then be available to them. The `/whoami` command is still available to other users; this restricts bot functions but does not hide the bot in Telegram. AI messages are sent to the relevant provider and history is stored locally, as described below.

---

## 8. Buttons and commands

| Button | What it does |
| --- | --- |
| 🏁 Start | Starts the bot and shows the menu. |
| ℹ️ Help | Shows help and commands. |
| 🆔 ID | Shows your numeric Telegram ID. |
| 🔄 Reset | Clears the current user’s saved conversation history. |
| 📄 Export | Sends conversation history as a `.txt` file. |
| 🧠 Коротко / Подробно | Switches the preferred answer length: short or detailed. |
| 👁 Prompt | Shows the current system instruction for AI. |
| 🧾 Set prompt | Explains how to change the instruction using `/system`. |
| ♻️ Reset prompt | Resets the system instruction to its default. |

Other commands: `/start`, `/help`, `/whoami`, `/reset`, `/export`, `/system_show`, `/system_reset`. To change the instruction, send for example:

```text
/system You are a helpful assistant. Answer clearly and simply.
```

History is stored locally in the SQLite file `chat_memory.db`, and settings in `chat.db`, in the working folder from which the bot is launched. Protect both files: they may contain private data. `/reset` clears the history, so use `/export` first if you want a copy.

---

## 9. Troubleshooting

- **`py` is not recognized:** check the Python Launcher installation and open a new PowerShell window. If the launcher is unavailable, use the full path to Python 3.12’s `python.exe` and create the environment with `& "PATH_TO_PYTHON_3.12\python.exe" -m venv .venv`. Replace the example path with the real one.
- **`cffi` or Microsoft Visual C++ error:** check `py -3.12 --version` and create a fresh environment with Python 3.12. If `.venv` was created with another version, rename it, for example to `.venv_old`, then repeat environment creation and dependency installation.
- **`No module named 'telegram'`:** dependencies may not be installed in the correct environment. Repeat the install command in section 5 and run the bot with `.\.venv\Scripts\python.exe`.
- **Missing `TELEGRAM_BOT_TOKEN` or an authorization error:** check the name and location of `.env`, the token and any unwanted spaces. Do not publish the token.
- **No bot response:** check your internet connection, running terminal, permitted Telegram ID and terminal errors. Do not run two copies using the same token at once.
- **API error or `model_not_found`:** check the API key, model access and billing. If the Gemini fallback reports an error, check its key and model or select an available OpenAI fallback model.

When asking for help, hide tokens, API keys and private messages before sharing error output or screenshots.


Author: https://github.com/Marina4e

The project was assembled as a simple educational Telegram GPT bot with memory.
