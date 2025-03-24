## Getting Started 🤞

To start using this tool, simply follow one of the options below:
---

### Option 1: 𝗙𝗼𝗹𝗹𝗼𝘄 𝗺𝗲 Local Laptop Install 💻  (Recommended)

**Step 0**️⃣: **Pre-requisites:** Git, Python3

**Installing Python on Windows:🐍🪟**
- Open PowerShell as admin: Press `Windows Key + X`, then select "Windows PowerShell (Admin)".

- Type `python`. If Python is not installed, Windows will prompt you to 'Get Python'.
- If Python is installed, you should see '>>>>>'.


- Download Python 3.11 from the official Python website:
-- Go to https://www.python.org/downloads/release/python-3116/
-- Scroll down to the "Files" section

- Download "Windows installer (64-bit)" for Windows 10
-- Run the installer:
-- Make sure to check "Add Python 3.11 to PATH" during installation
-- Choose "Customize installation"
-- In the optional features, make sure all options are selected
-- In the advanced options, select "Install for all users" and "Add Python to environment variables"
-- After installation, we'll need to:

- Create a new virtual environment with Python 3.11
-- Install the requirements in the new environment

---

**Installing Git on Windows:🛺**
- Open PowerShell or Windows Terminal: Press `Windows Key + X`, then select "Windows Terminal".

- Paste or type and press enter:⏎.⏎.<br> 
`winget install --id Git.Git -e --source winget`
- Wait for download bars to finish

*Note for Linux Users:* If you're on Linux and can't install these, hmmmmmm 🧙♂️

---
**Step 1**️⃣: Clone this repository to your local machine.

```
To clone the repository to your local machine, perform the following steps:

1. **Open Windows PowerShell as Administrator:** Press `Windows Key + X` and select "Windows PowerShell (Admin)" from the menu.

2. **Navigate to the Desired Directory:** Use the `cd` command to move to the directory where you want to clone the repository. 

3. **Clone the Repository:** Run the following command in PowerShell to clone the repository:
`git clone https://github.com/AJaySi/AI-Writer.git`
This command will download all the files from the repository to your local machine.

4. **Verify the Clone:** After the cloning process is complete, navigate into the newly created directory using: 
`cd AI-Writer`

```
---

Once you've cloned the repository, you can proceed with the next steps for installation and setup.


**Step 2**️⃣: Install required dependencies:
- Open the command prompt on your local machine: Press `Windows Key + R`, type `cmd`, then press Enter.
- Navigate to the folder from Step 1
- Run: `pip install -r requirements.txt`

**Step 3**️⃣: Run the script:
- Execute: `streamlit run alwrity.py`

**Step 4**️⃣: The tool will guide you through setting up your APIs.

---

### Option 2: Replit: Cloud Install  ☁️☁️☁️  ☁️    ☁️       ....☁️

**Step 1**️⃣: Fork this repository to your own GitHub account.

**Step 2**️⃣: Follow this guide: [Running GitHub Repositories on Replit](https://docs.replit.com/programming-ide/using-git-on-replit/running-github-repositories-replit) 📖
