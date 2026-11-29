# Atelier de l'esprit

**A French-language web app for short guided mind sessions and for understanding cognitive biases.**
*Application web en français : séances guidées courtes et compréhension des biais cognitifs.*

[![Live](https://img.shields.io/badge/live-kemil200.github.io%2FAtelier-0b0e13)](https://kemil200.github.io/Atelier/)
![PWA](https://img.shields.io/badge/PWA-installable%20%26%20offline-5A0FC8?logo=pwa&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![No build](https://img.shields.io/badge/build-none-lightgrey)

[English](#english) · [Français](#français) · [Documentation détaillée](LISEZMOI.md)

---

## English

**▶ Try it: <https://kemil200.github.io/Atelier/>** — installable on phone or desktop, works offline.

### What's inside

- **Reprogram** — 80 affirmations across 9 themes, 5 self-image sessions, 7 guided introspection exercises, and two programs (21-day new self-image, 7 days towards abundance). Inspired by Maxwell Maltz and Joseph Murphy; all texts are original.
- **17 short sessions (1–7 min)** — physiological sigh, cardiac coherence, box breathing, 5-4-3-2-1 grounding, body scan, self-compassion, sleep, cognitive reframing, "decide without bias", and more.
- **44 cognitive biases** in 4 families (after the Cognitive Bias Codex), each with an example, an antidote and a "this is me" log — plus the 10 classic thinking traps from cognitive therapy.
- **Lab** — 8 classic experiments to feel the biases yourself (anchoring, framing, conjunction fallacy, gambler's fallacy, 2-4-6 rule, base rates, loss aversion, false memories).
- **Quiz** — 20 situations, 8 drawn at random each round.
- **Journal** — tension before/after, notes, trend chart, streaks, export.
- **Voice** — optional ElevenLabs narration; each sentence is generated once and cached on the device, so replaying a session costs no credits.

### Run locally

```bash
python -m http.server 5178    # then open http://localhost:5178
```

No build step. The service worker requires `localhost` or HTTPS (not `file://`). Every push to `main` redeploys GitHub Pages; bump `VERSION` in `sw.js` when you add a file.

### Privacy

All data stays in the browser (`localStorage`). The optional ElevenLabs key is stored locally and sent only to `api.elevenlabs.io`.

> This app is a self-help and learning tool. It is not a medical or psychological treatment.

---

## Français

**▶ Essayer : <https://kemil200.github.io/Atelier/>** — installable sur téléphone ou ordinateur, fonctionne hors connexion.

### Contenu

- **Reprogrammer** — 80 affirmations en 9 thèmes, 5 séances d'image de soi, 7 exercices d'introspection guidée et deux parcours (21 jours : nouvelle image de soi, 7 jours vers l'abondance). Inspiré de Maxwell Maltz et Joseph Murphy ; tous les textes sont originaux.
- **17 séances courtes (1 à 7 min)** — soupir apaisant, cohérence cardiaque, respiration carrée, ancrage 5-4-3-2-1, scan corporel, auto-compassion, sommeil, recadrage d'une pensée, « décider sans biais », etc.
- **44 biais cognitifs** en 4 familles (d'après le Cognitive Bias Codex), chacun avec un exemple, un antidote et un « je me reconnais » — plus les 10 pièges de pensée des thérapies cognitives.
- **Labo** — 8 expériences classiques pour éprouver les biais soi-même (ancrage, cadrage, conjonction, sophisme du joueur, règle 2-4-6, taux de base, aversion à la perte, faux souvenirs).
- **Quiz** — 20 situations, 8 tirées au hasard par partie.
- **Journal** — tension avant/après, notes, courbe, séries de jours, export.
- **Voix** — narration ElevenLabs facultative ; chaque phrase est générée une seule fois puis mise en cache sur l'appareil.

### Lancer en local

```bash
python -m http.server 5178    # puis ouvrir http://localhost:5178
```

Aucune compilation. Le service worker exige `localhost` ou HTTPS (pas `file://`). Chaque push sur `main` met à jour GitHub Pages ; changer `VERSION` dans `sw.js` quand un fichier est ajouté.

Configuration ElevenLabs, structure des fichiers et détails : voir [LISEZMOI.md](LISEZMOI.md).

### Confidentialité

Toutes les données restent dans le navigateur (`localStorage`). La clé ElevenLabs facultative est stockée localement et n'est envoyée qu'à `api.elevenlabs.io`.

> Cette application est un outil d'entraînement et d'apprentissage. Elle ne remplace pas un suivi médical ou psychologique.

---

Réalisé par / Built by [Kemil Alberto Sowah](https://github.com/kemil200)
