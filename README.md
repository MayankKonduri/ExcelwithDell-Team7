# Excel with Dell — Team 7

**A dashboard that reads customer reviews to spot risky products early.** It measures how customers feel, finds common complaints, gives each product a risk score, and estimates the revenue at stake. Built for the 2026 Excel with Dell case competition, using its FusionTech case study.

`Python 3.11+` · `PostgreSQL (Neon)` · `VS Code` · Sponsored by Dell Technologies

[View the final presentation deck](https://drive.google.com/file/d/1o15FvGw0SM4sw1xtfBisP32For41GpzL/view?usp=sharing) — 26 slides, presented April 3, 2026.

## The Team

| Member | University |
| :--- | :--- |
| **Daniel Omoregie** | University of Houston |
| **Makena Brown** | Northeastern University |
| **Sathvik Dantuluri** | University of Massachusetts Amherst |
| **Landon Rodrigues** | Northeastern University |
| **Mayank V Konduri** | The University of Texas at Austin |

### Dell Advisors

| Advisor | Role |
| :--- | :--- |
| **Mr. Bryan Kemp** | Enterprise Technology Principal Engineer, Dell Inc. |
| **Mrs. Sarah Edwards** | Project/Program Manager, Global L&D Strategy and Planning |

---

# Project Setup Guide

Follow these steps to get the project running locally.

## 1. Install VS Code

Download and install from [code.visualstudio.com](https://code.visualstudio.com/).

Then open **Extensions** (`Ctrl + Shift + X`) and install:

| Extension | Why you need it |
| :--- | :--- |
| **Python** | Core language support |
| **Python Debugger** | Step through your code |
| **Pylance** | Fast IntelliSense and type checking |
| **Python Environments** | Manage interpreters and virtual environments |

## 2. Install GitHub Desktop

Download from [desktop.github.com](https://desktop.github.com/), then:

1. Sign in with your GitHub account.
2. Clone this repository.
3. Click **Open in Visual Studio Code**.

## 3. Open the Project Properly

When VS Code opens:

- ✅ Keep the `src` project folder open
- ❌ Close all other folders

> [!TIP]
> Having extra folders open is the most common cause of "module not found"
> errors. Keep the workspace clean.

## 4. Create and Activate the Virtual Environment

```bash
# Create it
python -m venv .venv

# Activate it — Windows
.venv\Scripts\activate

# Activate it — macOS / Linux
source .venv/bin/activate
```

Your terminal prompt should now start with `(.venv)`.

## 5. Install Dependencies

With the virtual environment activated:

```bash
python -m pip install -r requirements.txt
```

## 6. Test the Project

> [!NOTE]
> This test reads from the team's Neon database, so do step 7 first.

Open `Hello_World.py` and click the ▶️ play button.

Expected output:

```
Connected to Neon Hosted Server!
Hello World!
Thank you for being responsible! :)
```

If you see errors, confirm that `pip install -r requirements.txt` completed
successfully inside the activated virtual environment.

## 7. Set Up the Neon Database

> [!WARNING]
> The test in step 6 and the dashboard's first run both need the database. You can
> still read and edit the code without it.

1. **Create a Neon account.** Go to [neon.tech](https://neon.tech) and choose
   **Sign up with GitHub**.
2. **Accept the project invite.** You will receive an email invitation to join
   the shared Neon project.
3. **Verify database access.** Open the Neon dashboard, confirm the shared
   project is visible, then click **Tables** and check that the datasets appear.

> [!NOTE]
> Ask a teammate for the project's `.env` file and put it in the main project
> folder. It holds the database address (`DATABASE_URL`), so keep it private and
> never upload it to GitHub.

---

You're now ready to work on the project.

Built by Team 7, in partnership with Dell Technologies.
