# Mitra

> **Archived.** Development of this hackathon demo has ended. The source and setup notes remain available for reference.

**Talk to your computer. Mitra gets it done.**

Mitra is a local hackathon demo: voice or typed requests go to Sarvam, which can search/read supported files in a folder you explicitly choose, create Markdown, preview files in the app, browse public websites in a real Playwright-controlled Chromium session, and fill a harmless local mock form. Public browser pages are displayed as a captured screenshot in Mitra. It does not operate arbitrary desktop apps or run shell commands.

> This is a hackathon demonstration prototype and not a production autonomous computer-control system.

## Models and components

- **Saaras v4**: voice recording transcription.
- **Sarvam-105B Conversations**: intent, reasoning, and function/tool selection.
- **Bulbul v3**: concise spoken final response.
- **Playwright Chromium**: public website search/navigation, visible page text, safe clicking, and non-password field filling.
- **Local tools**: selected-folder file operations and a mock form that is never submitted.
- **Hermes**: not integrated; the deterministic Python tool router and Playwright keep this demo local and small.

The server binds to `127.0.0.1` by default to avoid exposing your files to other devices on the network.

## Run locally

Use Python 3.10+ from this project directory:

```bash
python -m pip install -r requirements.txt
python -m playwright install chromium
```

On Linux, install Chromium's operating-system libraries too (requires system package install privileges):

```bash
sudo python -m playwright install-deps chromium
python -m playwright install chromium
```

On Windows and macOS, the regular Playwright Chromium install above is usually sufficient.

Set your key in `.env` locally; do not paste it into source files or commit it:

```dotenv
SARVAM_API_KEY=your_key_here
```

`.env` is in `.gitignore`. The key is used server-side and never sent to browser JavaScript. Sarvam calls require account credits. Verified in this session: a real Sarvam-105B chat completion, a tool-driven file search/read/create/open workflow, Bulbul v3 audio generation, and Saaras v4 transcription of the generated speech.

Start Mitra:

```bash
python server.py
```

Open **http://localhost:8000**. Click **Choose workspace folder…** to open your operating system's folder picker. Mitra confines all file tools to that selected directory. Use the mic to record, click it again to stop, review the Saaras transcript, and press **Run**. You can also type commands.

If you prefer to set the workspace before starting, set `MITRA_WORKSPACE` to a directory path in your shell. Do not expose the local server to the internet or LAN.

## Demo prompts

- “I have DBMS tomorrow. Find my DBMS notes, summarize normalization, make a revision sheet, save it here, and open it.” (Put a `.txt` or `.md` note in the chosen workspace first.)
- “Search the web for Sarvam AI chat completion documentation and summarize the official docs.”
- “Open the student registration mock and fill my details: Sam, sam@example.test, Chennai, CSE.”
- “Mere notes mein C language material dhoondo aur pointers ka quick revision bana do.”

## Safety boundaries and limitations

- File paths are normalized and resolved under the user-selected workspace, including symlinks. Absolute paths, parent traversal, Windows paths, home/environment expansion, and symlink escapes are blocked. No delete, shell, credential, or system-settings tools are exposed.
- Reads are limited to `.txt`, `.md`, `.json`, and `.csv`; no PDF parser is installed. New files are Markdown. File preview is served by the local app.
- Browser navigation is limited to public HTTP/HTTPS destinations; local/private network URLs are blocked. Browser form submissions are prevented, password/hidden fields cannot be filled, and click attempts that look consequential (send/pay/delete/submit etc.) are blocked. Do not use logged-in personal sessions for this demo.
- The mock registration form is local and cannot submit. There is no arbitrary desktop/computer control.
- The agent loop is capped at eight turns. The UI shows tools/actions, not private reasoning.
- A chosen folder can include private documents: select only a folder you are comfortable letting the model process. Selected document text is sent to Sarvam for summarization/reasoning.
- Rotate any API key that has been shared in chat or elsewhere.

## Files

- `server.py` — local server, Sarvam calls, Playwright browser, folder-scoped tools and safety checks.
- `index.html` — UI, microphone, activity, screenshot, and demo form.
- `chat.py` — minimal chat-completion call.
- `requirements.txt` — Sarvam SDK and Playwright.
- `sample_DBMS_notes.md` — sample notes for a local demo.
