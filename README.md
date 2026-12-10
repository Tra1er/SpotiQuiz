# SpotiQuiz

![SpotiQuiz — Your playlists. Your music knowledge.](docs/aurora-banner.svg)

[Digital Works](https://tra1er.github.io/digital-work-portfolio/) · [Issues](https://github.com/Tra1er/SpotiQuiz/issues)

A music guessing game built around Spotify track previews. Host a quiz from a playlist or enter a quiz code and identify a song from four choices.

## Run locally

Requires Node.js compatible with the project's Next.js version.

```sh
npm install
npm run dev
```

Open http://localhost:3000. Spotify API access requires server-side configuration, including `SPOTIFY_CLIENT_ID` and `SPOTIFY_CLIENT_SECRET` in a local environment file. Keep credentials out of Git and browser code. Check the authentication configuration before deploying.

## Development

```sh
npm run lint
npm run build
```

Built with Next.js, React and NextAuth. Spotify availability, account permissions and whether individual tracks offer previews affect gameplay. This is an independent project, not affiliated with Spotify. No hosted instance or release readiness is asserted here.
