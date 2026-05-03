# Chat translator — Playwright test automation

This project runs browser tests against the **Pixels Suite Chat Translator** (`chat-translator`), reads test data from an Excel workbook, and writes **Actual output** and **Status** back to the same file using **Playwright** and **openpyxl**.

---

## Requirements

| Requirement | Notes |
|-------------|--------|
| **Python** | 3.10 or newer (3.11 / 3.12 recommended for coursework). Check with `python --version`. |
| **pip** | Usually bundled with Python. Upgrade if needed: `python -m pip install -U pip`. |
| **Google Chrome / Chromium** | The script uses Playwright’s **Chromium** by default (`playwright install` downloads it). You do not have to install Chrome separately unless you prefer it. |
| **Excel file** | `IT23184480.xlsx` from your assignment pack. Place it where the script can find it (see below). |

---

## One-time setup

1. **Open a terminal** (Command Prompt or PowerShell) in the folder that contains `test_automation.py` and `requirements.txt`.

2. **Create a virtual environment (recommended)**

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

   On Command Prompt:

   ```cmd
   python -m venv .venv
   .venv\Scripts\activate.bat
   ```

3. **Install Python packages**

   ```powershell
   pip install -r requirements.txt
   ```

4. **Install Playwright browsers** (required once per machine / venv)

   ```powershell
   python -m playwright install chromium
   ```

   Or install all browsers:

   ```powershell
   python -m playwright install
   ```

---

## Excel workbook

1. Open **`IT23184480.xlsx`**.
2. Fill columns such as **TC ID**, **Input length type**, **Input**, and **Expected output** per your assignment.
3. Leave **Actual output** and **Status** empty — the script fills them.
4. **Close Excel** before running the script so the file is not locked.

Default sheet name is **`Test cases`**. If your sheet name differs, use `--sheet "Your sheet name"`.

---

## Where to put the Excel file

The script looks for the workbook in this order when you use `--excel`:

- Any path you pass (absolute or relative).
- Relative paths are resolved from the **project root** (the parent folder of the `test_automation` folder that contains `test_automation.py`) and from the inner `test_automation` folder.

**Simplest approach:** put **`IT23184480.xlsx`** in the **same folder** as `test_automation.py`, then either omit `--excel` (if the default path matches your layout) or pass an explicit path:

```powershell
python test_automation.py --excel "IT23184480.xlsx"
```

---

## How to run

From the directory that contains `test_automation.py`:

```powershell
python test_automation.py --excel "IT23184480.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open
```

### Useful flags

| Flag | Purpose |
|------|---------|
| `--excel` | Path to the `.xlsx` file (input; also written unless `--output` is set). |
| `--output` | Save results to a different file instead of overwriting `--excel`. |
| `--sheet` | Worksheet name (default: `Test cases`). |
| `--url` | Page to open (default: chat translator URL; override with env `FRONTEND_URL`). |
| `--wait-ms` | Milliseconds to wait after transliteration before reading output (default: `5000`). |
| `--type-delay-ms` | Delay between keystrokes when typing (default: `30`). |
| `--slow-mo-ms` | Slow down Playwright actions for visibility (default: `0`). |
| `--save-every N` | Save the workbook every **N** completed rows (`1` = save after each row). |
| `--keep-open` | Keep the browser open until you press **Ctrl+C** (only when not using `--headless`). |
| `--headless` | Run without showing the browser window. |

### Environment variable

- **`FRONTEND_URL`** — If set, used as the default URL when `--url` is omitted.

---

## After the run

1. Open the Excel file again (the path printed at the end, or your `--output` file).
2. Check **Actual output** and **Status** (**PASS** / **FAIL** when expected text is set; **COLLECTED** when expected is empty).
3. Complete any extra assignment columns (e.g. evidence columns) manually if required.

---

## Troubleshooting

| Issue | What to try |
|-------|-------------|
| `ModuleNotFoundError: playwright` or `openpyxl` | Run `pip install -r requirements.txt` in the same environment you use to run the script. |
| Browser / Chromium errors | Run `python -m playwright install chromium`. |
| Excel save errors | Close Excel before running; ensure the path is writable. |
| Wrong sheet | Use `--sheet` with the exact name from Excel. |
| Site loads slowly | Increase `--timeout-ms` or `--wait-ms`. |

---

## Project files

| File | Role |
|------|------|
| `test_automation.py` | Main script: Playwright UI automation + Excel read/write. |
| `requirements.txt` | Python dependencies (`playwright`, `openpyxl`). |
| `IT23184480.xlsx` | Your test data (add from assignment materials). |
