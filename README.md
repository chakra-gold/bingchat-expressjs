# Example of how to use BingChat with ExpressJS

Example for the issue https://github.com/transitive-bullshit/bing-chat/issues/55

## Recap (2023)

- **Oct 11, 2023**: created in four commits: an Express server (`index.js`) with `GET /` as a health message and `/api?prompt=…&variant=…` forwarding the prompt to Bing Chat through `bing-chat-rnz`, plus `.env.example`, README and MIT license; the last commit updated `bing-chat-rnz`.
- Inactive: no commits since October 11, 2023.

## Stack

Node.js ≥ 18 (ES modules) · Express 4 · `bing-chat-rnz` · `dotenv` · `nodemon` for development.

## Usage

```bash
npm install 
npm start #or npm run dev
```

Make sure you're using `node >= 18` so `fetch` is available.

## Usage

**You need access to Bing Chat OR a valid cookie from someone who has access**.

The cookie you need from Bing is the `_U` cookie (or just all of the cookies concatenated together; both will work).

## Configuration

Copy `.env.example` to `.env`:

| Variable | Use |
|---|---|
| `BING_COOKIE` | the Bing `_U` cookie (or all cookies concatenated) |
| `BING_VARIANT` | default variant when the request has none: `Creative`, `Balanced` or `Precise` (falls back to `Creative`) |
| `PORT` | HTTP port (default `3000`) |

A request without `prompt` or with an unknown `variant` gets `{ error: true, text: … }`.

## Testing (http-local)

**Variant:** [Creative, Precise, Balanced] (opcional)

* http://localhost:3000/api?prompt=Create%20a%20poem%20about%20JavaScript%20loops&variant=Creative

* http://localhost:3000/api?prompt=Create%20a%20poem%20about%20JavaScript%20loops&variant=Precise

* http://localhost:3000/api?prompt=Create%20a%20poem%20about%20JavaScript%20loops&&variant=Balanced

# Thanks & Credit
 [Rahul Nallappa](https://github.com/rnz269), [waylaidwanderer](https://github.com/waylaidwanderer), [canfam](https://github.com/canfam) for helping to reverse-engineer the API 💪 and [Travis Fischer](https://transitivebullsh.it)