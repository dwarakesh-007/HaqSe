# HaqSe

**Your rights, in simple words.**

Not everyone can afford a lawyer. HaqSe helps ordinary people in India understand their legal rights and take the next step: in plain language, in their own language, for free.

> **Status:** Version 1 works locally. Not deployed yet. All legal content is a draft until a lawyer or law student reviews it.
>
> **Live demo:** _coming soon (Vercel)_

![HaqSe home screen](docs/screenshots/home.png)
<!-- TODO: add a screenshot of the home screen at docs/screenshots/home.png -->

---

## Why HaqSe

Most people with a small legal problem (a refund that never came, money lost to a UPI scam, a government office that won't reply) don't know their rights or where to start. A lawyer costs money they don't have. HaqSe gives them a clear first step in a few minutes.

## What it does

Tell HaqSe your problem in your own words. You can type it or speak it. HaqSe then:

1. Asks a few simple questions to understand what happened
2. Explains your rights in plain words
3. Tells you exactly what to do next
4. Writes the letter or complaint for you, ready to download as a PDF
5. Walks you through what happens at the court or commission
6. Checks how strong your case is (strong, medium or weak) and how to make it stronger
7. Points you to free legal aid when a case is too serious for an app

## Screenshots

| Home | Chat | Letter preview |
|---|---|---|
| ![Home](docs/screenshots/home.png) | ![Chat](docs/screenshots/chat.png) | ![Letter](docs/screenshots/letter.png) |

<!-- TODO: take these 3 screenshots on a phone-sized window and save them in docs/screenshots/ -->

## What it covers (Version 1)

| Area | Example |
|---|---|
| 🛒 Consumer problems | "I got a broken phone online and they won't refund me" |
| 📱 Cyber fraud | "Someone took money from my UPI after a fake call" |
| 📄 Right to Information (RTI) | "I want to know why my scholarship hasn't come" |

- **States:** Telangana and Andhra Pradesh
- **Languages:** English, Telugu, Hindi (screens, chat and voice input)

HaqSe guesses the right area from what you type, in any of the three languages. You can always switch.

## How it stays accurate

The AI does **not** answer from its own memory. Every answer comes from legal content we write and check ourselves, stored as plain files in [`legal-content/`](legal-content):

- `legal-content/central/` has the national laws, one file per area
- `legal-content/states/` has the state details (fees, offices, helplines), one file per state
- `templates/` has the letter and complaint formats the app fills in

The AI is told to never invent a law, section, fee, phone number or website. If the answer isn't in our files, it says it isn't sure and points to free legal aid.

Adding a new area or state means adding a file, not rewriting the app.

> ⚠️ HaqSe gives general legal information, not legal advice.

## Tech stack

| Part | What we use |
|---|---|
| App | Next.js 15, React 19, TypeScript |
| AI | Google Gemini API (free tier, picks the newest Flash model on its own) |
| PDF | jsPDF, made in the browser |
| Voice input | Browser speech recognition (works best in Chrome) |
| Hosting | Vercel (planned) |

## Run it on your computer

You need [Node.js](https://nodejs.org) 18.18 or newer, and a free Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/dwarakesh-007/HaqSe.git
cd HaqSe
npm install
cp .env.example .env.local
```

Open `.env.local` and paste your key:

```
GEMINI_API_KEY=your-key-here
GEMINI_MODEL=          # optional, leave empty to pick automatically
```

Then start it:

```bash
npm run dev
```

Open http://localhost:3000.

**Something not working?** Open http://localhost:3000/api/health. It checks that your key is set and that your computer can reach Gemini.

## Project structure

```
app/              screens (home, chat) and the API routes
  api/ask/        sends the conversation + legal content to Gemini, streams the answer back
  api/health/     quick self-check for your Gemini setup
components/       voice button, icons, Markdown display
lib/              AI calls, prompt rules, legal content loader, area detection, PDF maker, translations
legal-content/    the checked legal rules (central + per state)
templates/        letter and complaint templates
docs/             roadmap
```

## Roadmap

See [docs/ROADMAP.md](docs/ROADMAP.md). Next up:

- Get all legal content reviewed by a lawyer or law student
- Telugu and Hindi letters in the PDF (needs a Unicode font)
- Deploy on Vercel
- Version 2: case tracker with reminders, evidence checklist, saved cases

## Contributing

Legal content help is just as valuable as code, and needs no coding. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT, see [LICENSE](LICENSE).

## Made by

[Cheela Dwarakesh](https://github.com/dwarakesh-007), CSE student at Vidya Jyothi Institute of Technology, Hyderabad.
