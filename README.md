# Audio Browser

A local web application for large audio collections: recursive folder scanning, playback and looping, waveforms/spectrograms, three-star ratings, notes, search and keyboard navigation. Metadata is stored in SQLite; original audio files remain in place.

## Quick start

Requires Node.js 18+ and npm 9+. Create `config.json` in the repository root (JSON5 supported):

```json
{
  "audioDirectories": [
    { "path": "../music-player", "displayName": "Music Library" }
  ]
}
```

```sh
npm install
npm run dev
```

Production: `npm run build`, then `npm start`. Select a directory or audio file and use the browser's playback, rating, description and search controls.

## Development

Node.js/Fastify, React, TypeScript, Vite, SQLite and Web Audio API. Run `npm test`. Back up local metadata and configuration before clearing or updating data.

[MIT License](LICENSE).
