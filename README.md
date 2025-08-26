# My Kids — Alexa Skill (Starter, Alexa-hosted import)

This repository is a **starter Alexa custom skill** for an Echo Show–friendly kids points app.
It includes:
- A minimal interaction model (`models/en-US.json`) with invocation name **"my kids"**.
- A Node.js Lambda (`lambda/index.js`) that renders an **APL Household Dashboard** on launch.
- A skill manifest with **APL enabled** (`skill-package/skill.json`).

## How to use (GUI-only)
1. Create a new **public GitHub repo** and upload these files (preserve folder names).
2. In **Alexa Developer Console** → **Create Skill** → **Import skill** → paste your repo HTTPS URL.
3. Choose **Alexa-hosted (Node.js)** when prompted.
4. After import completes:
   - Build → **Interaction Model** → **Build Model**
   - Code → it may auto-install dependencies; if not, click **Deploy**
   - Test → enable **Development** and type: `open my kids`

You should see the APL dashboard with sample children and XP bars.

## Next steps
- Change the invocation name and add `ar-SA` locale.
- Replace sample data in `index.js` with real data coming from your backend.
