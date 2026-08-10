<div align="center">

# 📊 Excel with Dell
 
### `Team 7`

<p>
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PostgreSQL-Neon-336791?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/VS_Code-Editor-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="VS Code" />
  <img src="https://img.shields.io/badge/Dell-Sponsored-007DB8?style=for-the-badge&logo=dell&logoColor=white" alt="Dell" />
</p>

<p>
  <img src="https://img.shields.io/badge/status-in_development-yellow?style=flat-square" alt="Status" />
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square" alt="PRs Welcome" />
  <a href="https://drive.google.com/file/d/1o15FvGw0SM4sw1xtfBisP32For41GpzL/view?usp=sharing"><img src="https://img.shields.io/badge/📊_Final_Presentation-View_Deck-4285F4?style=flat-square" alt="Final Presentation" /></a>
</p>

</div>

---

<div align="center">

## 🎤 Final Presentation

<a href="https://drive.google.com/file/d/1o15FvGw0SM4sw1xtfBisP32For41GpzL/view?usp=sharing">
  <img src="assets/title.png" alt="Real-Time Product Risk Detection System — Team 7 final presentation" width="800" />
</a>

### **[📥 View the Full Deck on Google Drive](https://drive.google.com/file/d/1o15FvGw0SM4sw1xtfBisP32For41GpzL/view?usp=sharing)**

<sub>26 slides · Presented April 03, 2026 · Excel with Dell Program</sub>

</div>

---

<div align="center">

```
╭──────────────────────────────────────────────────────╮
│  Setup takes ~10 minutes. Neon is optional.          │
╰──────────────────────────────────────────────────────╯
```

</div>

---

## 👥 The Team

<div align="center">

| Member | University |
| :--- | :--- |
| **Daniel Omoregie** | University of Houston |
| **Makena Brown** | Northeastern University |
| **Sathvik Dantuluri** | University of Massachusetts Amherst |
| **Landon Rodrigues** | Northeastern University |
| **Mayank V Konduri** | The University of Texas at Austin |

</div>

### 🧭 Dell Advisors

<div align="center">

| Advisor | Role |
| :--- | :--- |
| **Mr. Bryan Kemp** | Enterprise Technology Principal Engineer at Dell, Inc. |
| **Mrs. Sarah Edwards** | Project/Program Manager, Global L&D Strategy and Planning |

</div>

---

<div align="center">

# 🛠️ Project Setup Guide

*Follow these steps to get the project running locally.*

</div>

---

## 1️⃣ &nbsp; Install VS Code

Download and install → **[code.visualstudio.com](https://code.visualstudio.com/)**

<details open>
<summary><b>🧩 Recommended Extensions</b> &nbsp;<code>CTRL + SHIFT + X</code></summary>

<br>

Open VS Code → **Extensions** → Install:

| Extension | Why you need it |
| :--- | :--- |
| 🐍 **Python** | Core language support |
| 🐞 **Python Debugger** | Step through your code |
| ⚡ **Pylance** | Fast IntelliSense + type checking |
| 📦 **Python Environments** | Manage interpreters & venvs |

</details>

---

## 2️⃣ &nbsp; Install GitHub Desktop

Download → **[desktop.github.com](https://desktop.github.com/)**

Then:

```
1. Sign in using your GitHub account
2. Clone this repository
3. Click "Open in Visual Studio Code"
```

---

## 3️⃣ &nbsp; Open the Project Properly

When VS Code opens:

- ✅ Keep the `src` project folder open
- ❌ Close all other folders

> [!TIP]
> Having extra folders open is the #1 cause of "module not found" errors. Keep the workspace clean.

---

## 4️⃣ &nbsp; Install Dependencies

With the virtual environment activated:

```bash
python -m pip install -r requirements.txt
```

This installs all required packages for the project.

<details>
<summary><b>💡 Need to create the virtual environment first?</b></summary>

<br>

```bash
# Create it
python -m venv .venv

# Activate it — Windows
.venv\Scripts\activate

# Activate it — macOS / Linux
source .venv/bin/activate
```

Your terminal prompt should now start with `(.venv)`.

</details>

---

## 5️⃣ &nbsp; Test the Project

> [!NOTE]
> **No Neon required.** You can run core project files without setting up the database.

To test the base setup, open `Hello_World.py` and click the ▶️ **play button**.

**Expected output:**

```bash
Connected to Neon Hosted Server!
Hello World!
Thank you for being responsible! :)
```

<details>
<summary><b>🚨 Seeing errors?</b></summary>

<br>

Make sure you ran:

```bash
python -m pip install -r requirements.txt
```

</details>

---

## 6️⃣ &nbsp; Set Up Neon Database `optional`

> [!WARNING]
> This step is **ONLY** required if you want to:
> - 📈 Visualize the datasets
> - 🔌 Connect to the live PostgreSQL database
> - 🗄️ Work with hosted data
>
> **You can still develop locally without this.**

<table>
<tr>
<td width="60"><h3 align="center">🔑</h3></td>
<td>

**Create a Neon Account**

Go to **[neon.tech](https://neon.tech)** and click **Sign Up with GitHub**

</td>
</tr>
<tr>
<td width="60"><h3 align="center">📬</h3></td>
<td>

**Accept the Project Invite**

You will receive an email invitation to join the shared Neon project. Accept the invitation.

</td>
</tr>
<tr>
<td width="60"><h3 align="center">✅</h3></td>
<td>

**Verify Database Access**

1. Open the Neon dashboard
2. Confirm you can see the shared project
3. Click **Tables** on the left, and make sure you can see the datasets

</td>
</tr>
</table>

> [!NOTE]
> No need to create a `.env` file — it is already included in this repository.

---

<div align="center">

## 🚀 You're now ready to work on the project

<br>

<sub>Built by <b>Team 7</b> · In partnership with <b>Dell Technologies</b></sub>

</div>
