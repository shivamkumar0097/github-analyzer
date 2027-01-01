# GitHub Profile Analyzer

A fast, no-sign-in web app that turns any GitHub username into a clear developer profile. Enter a handle and instantly get a weighted developer score, language breakdown, and a ranked view of their best repositories.

Built with React 19 and Vite, powered by the public GitHub REST API.

## Features

- **Developer score** - a 0-100 score weighted from repos, stars, forks, followers, and gists, along with a rank (Beginner / Active / Intermediate / Pro).
- **Profile overview** - avatar, bio, location, followers, and other public metrics in one view.
- **Language breakdown** - visual breakdown chart of the languages used across the account's repositories.
- **Repo insights** - top repositories ranked so the best work stands out.
- **Shareable results** - the username is stored in the URL (`?user=name`), so you can bookmark or share any profile.
- **Polished UX** - loading skeletons, friendly error states for missing users and rate limits, and a responsive, dark-themed UI.
- **No sign-in** - everything runs client-side in the browser with the public API.

## Tech Stack

- React 19
- Vite
- ESLint
- GitHub REST API
- No backend required

## Getting Started

```bash
npm install
npm run dev
```

Open the local URL shown in the terminal, then enter any public GitHub username.

### Build for production

```bash
npm run build
npm run preview
```

### Deploying

`npm run build` outputs a static site to `dist/`, which can be hosted on any static provider such as Netlify, Vercel, or GitHub Pages.

## How the Score Works

The score is calculated from public profile data:

```
score = repos * 2 + followers * 0.5 + stars * 0.3 + gists + forks * 0.1
```

The final value is capped at 100.

## Project Structure

```
src/
  components/   Search, Profile, Repos, LanguageChart, ScoreCard, Skeletons
  hooks/        useCountUp
  utils/        language helpers
  App.jsx       main app logic and data fetching
```

## Notes

- Data comes from the public GitHub REST API, so unauthenticated requests are subject to GitHub's rate limits.
- Results are computed entirely in your browser.
- Forked repos are excluded from score analysis.

## Contributing

Found a bug or have an idea to make the profile insights better? Open an issue or send a pull request with a short description of the change.

## License

MIT License
