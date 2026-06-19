# MEDDPICC Quiz — Sentry Sales

An interactive quiz to learn and memorize the MEDDPICC sales methodology, built with a Sentry-inspired design and Sentry error monitoring.

---

## What is this game?

It's a simple, single-page web quiz. Here's how it works:

1. **Start screen** — You see the 8 MEDDPICC concepts (Metrics, Economic Buyer, Decision Criteria, Decision Process, Paper Process, Identify Pain, Champion, Competition). Click **Start the quiz** to begin.
2. **Answer questions** — You go through **16 multiple-choice questions**, one per screen. There's one question covering each letter of MEDDPICC.
3. **Immediate feedback** — As soon as you pick an answer, you find out whether it was right or wrong, and your live score updates at the top.
4. **Final score** — At the end you get a percentage score, a result message, and a breakdown of how you did.

The whole app lives in a single `index.html` file (HTML + CSS + JavaScript), so there's nothing to install to play it.

---

## How to play

Just open `index.html` in your browser, or use VSCode's **Live Server** extension (`ritwickdey.LiveServer`): right-click `index.html` → **Open with Live Server**.

---

## 1. Connect Sentry (DSN)

1. Go to [sentry.io](https://sentry.io) → **New Project** → choose **Browser JavaScript**
2. Copy the **DSN** (format: `https://xxxxxx@oXXX.ingest.sentry.io/YYYY`)
3. Open `index.html` in VSCode and replace this line:
   ```js
   dsn: "REMPLACE_PAR_TON_DSN_SENTRY",
   ```
   with your DSN:
   ```js
   dsn: "https://your-dsn@o123.ingest.sentry.io/456",
   ```

---

## 2. Push to GitHub

In your terminal, from the folder containing `index.html`:

```bash
# Initialize the repo
git init
git add .
git commit -m "feat: MEDDPICC quiz with Sentry design"

# Create a repo on github.com, then:
git remote add origin https://github.com/YOUR-USERNAME/meddpicc-quiz.git
git branch -M main
git push -u origin main
```

---

## Project structure

```
meddpicc-quiz/
├── index.html    # Full app (HTML + CSS + JS in one file)
└── README.md
```

---

## What's tracked in Sentry

| Event | What gets sent |
|---|---|
| Quiz start | Breadcrumb `quiz started` |
| Each answer | Breadcrumb with the question, chosen answer, and correct/wrong |
| Quiz end | `captureMessage` with the final score |
| JS errors | Automatic capture of all exceptions |

Events show up in **Sentry → Issues** and **Performance**.
