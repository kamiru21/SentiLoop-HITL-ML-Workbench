
# SentiLoop: HITL ML Workbench

SentiLoop is a developer-centric workbench for demonstrating the ML lifecycle: **Inference -> HITL Review -> Fine-tuning -> Traceability**.

Follow these steps to host this on your own account:

### 1. Create the Repo
1. Create a new repository on GitHub (e.g., `sentiloop-workbench`).
2. Do **not** initialize with a README (this project already has one).

### 2. Upload Files
You can use the GitHub Web UI or the CLI:
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/sentiloop-workbench.git
git push -u origin main
```

### 3. Enable Automation
The included `.github/workflows/static.yml` will automatically try to deploy.
1. Go to your repo **Settings** > **Pages**.
2. Under **Build and deployment** > **Source**, ensure it is set to **GitHub Actions**.
3. Your site will be live at `https://YOUR_USERNAME.github.io/sentiloop-workbench/` in about 60 seconds.

### 4. Setting the Gemini API Key
This app uses the Gemini API. For the app to work on your hosted site:
- **Option A (Simplest for Demo)**: Open `services/geminiService.ts` and replace `process.env.API_KEY` with your actual string key (Note: This makes your key public).
- **Option B (Secure)**: Use a tool like Vercel or Netlify which allows you to set `API_KEY` as an environment variable in their dashboard.

---

## 🧠 Core ML Pillars

### 🛠 HITL (Human-in-the-Loop)
Located in the **HITL Queue** tab. It captures all "Pending" instances from the playground. Humans act as the "Oracle" to provide ground truth labels, which are then used for the next training iteration.

### 📈 Simulated Fine-Tuning
When you click **"Deploy Update"**, the app takes all human-reviewed labels and prepends them to the model's system prompt as few-shot examples. This simulates a "fine-tuned" model state without the cost of a full retraining run.

### 📜 Traceability
Every inference, review, and deployment event is timestamped and assigned a version and build hash. This creates a "Paper Trail" for AI compliance and debugging.

---

## 🏗 Project Structure
- `App.tsx`: The main application logic and state management.
- `services/geminiService.ts`: Integration with `@google/genai`.
- `constants.tsx`: Initial baseline dataset and prompt templates.
- `components/`: UI modules for the Dashboard and Header.
