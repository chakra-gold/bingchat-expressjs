# Changelog

All notable changes to this project are documented here, following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). There are no tags or releases; `package.json` is at 1.0.0.

## [2023-10-11]

### Added

- Express server (`index.js`): `GET /` answers that the service is ready; `/api` takes `prompt` and an optional `variant` (`Creative`, `Balanced`, `Precise`) and returns Bing Chat's reply as JSON.
- `.env.example` with `BING_COOKIE`, `BING_VARIANT` and `PORT`; `npm start` and `npm run dev` (nodemon).
- README with usage and test URLs; MIT license.

### Changed

- `bing-chat-rnz` dependency updated.
