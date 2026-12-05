# Hold 🧗

**Find your climbing partner.**

Hold is a climbing partner finder app with a built-in AI assistant. Climbers discover partners near them by grade, gym, schedule, and style and an AI assistant matchmakes in plain language, drafts intro messages, and answers quick climbing questions.

> One app so no one has to climb alone.

## Features

- **Discover** — swipe through climber profiles matched on grade, home gym, availability, distance, and style.
- **AI Assistant** — ask in natural language (*"find me a V5 partner for Thursday night"*), see ranked matches, and get a personalized intro message drafted for you.
- **Live now** — see which matches are climbing nearby right now.
- **Profile** — your climbing identity: grades, styles, availability, goals, and partner preferences.

## This prototype

This repo contains an interactive front-end prototype (`index.html`) a single, self contained file with no dependencies. The AI responses and match data are scripted to demonstrate the product flow. Open `index.html` in any browser, or serve it locally:

```bash
# any static server works, e.g.
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Planned architecture (v1)

| Layer | Stack |
|-------|-------|
| Frontend | Next.js + React + Tailwind |
| Backend | FastAPI (Python) |
| Database | Postgres |
| AI assistant | LLM API + matchmaking over user/profile data |
| Auth | JWT, gym check-in verification |
| Storage | S3 (profile photos) |

## Roadmap

- [x] Interactive prototype (discover + assistant + profile)
- [ ] Auth + profile creation
- [ ] Real match engine (grade/schedule/location scoring)
- [ ] AI assistant backed by a real LLM + user data
- [ ] In-app chat
- [ ] "Live now" gym check-ins
- [ ] Mobile build

Live Demo: https://sushmithavashist.is-a.dev/hold/

## Author

Built by Sush Vashist.
