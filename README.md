# MEDDPICC Quiz — Sentry Sales

Quiz interactif pour mémoriser la méthode MEDDPICC, avec design Sentry et monitoring d'erreurs Sentry.

---

## 1. Connecter Sentry (DSN)

1. Va sur [sentry.io](https://sentry.io) → **New Project** → choisis **Browser JavaScript**
2. Copie le **DSN** (format : `https://xxxxxx@oXXX.ingest.sentry.io/YYYY`)
3. Ouvre `index.html` dans VSCode et remplace cette ligne :
   ```js
   dsn: "REMPLACE_PAR_TON_DSN_SENTRY",
   ```
   par ton DSN :
   ```js
   dsn: "https://ton-dsn@o123.ingest.sentry.io/456",
   ```

---

## 2. Push sur GitHub

Dans ton terminal, depuis le dossier où est `index.html` :

```bash
# Init le repo
git init
git add .
git commit -m "feat: MEDDPICC quiz avec design Sentry"

# Crée un repo sur github.com, puis :
git remote add origin https://github.com/TON-USERNAME/meddpicc-quiz.git
git branch -M main
git push -u origin main
```

---

## 3. Ouvrir dans VSCode

```bash
code .
```

Pour voir le rendu directement dans VSCode, installe l'extension **Live Server** (ritwickdey.LiveServer), puis clique droit sur `index.html` → **Open with Live Server**.

---

## Structure du projet

```
meddpicc-quiz/
└── index.html    # App complète (HTML + CSS + JS en un fichier)
└── README.md
```

---

## Ce qui est intégré dans Sentry

| Event | Ce qui est envoyé |
|---|---|
| Démarrage du quiz | Breadcrumb `quiz started` |
| Chaque réponse | Breadcrumb avec Q, réponse choisie, correct/faux |
| Fin du quiz | `captureMessage` avec le score final |
| Erreurs JS | Capture automatique de toutes les exceptions |

Les events apparaissent dans **Sentry → Issues** et **Performance**.
