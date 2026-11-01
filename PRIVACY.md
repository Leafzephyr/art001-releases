# Privacy

Art001 is local-first. The desktop packages run a local service on
`127.0.0.1` and open the system browser; there is no Art001 account,
telemetry, analytics, or crash reporting.

## What stays on your machine

- **API keys and model settings** are stored in your browser's local storage
  for the app origin. The tools run on a separate origin and cannot read them.
- **Canvas projects, notes, conversations, and assets** stay in your browser
  storage and local media store.
- **Installed tools** and the local tool store live in the Art001 data
  directory (`~/.art001` by default; override with `ART001_DATA`).
- **Release packages** contain no user data, browser profiles, API keys, or
  preview tokens.

## What leaves your machine

Only the model requests you configure are sent to your chosen provider
(ModelScope, APIMart, or any OpenAI-compatible endpoint) through the local
proxy. Those requests include your prompt, references, and the provider key
you entered. The provider's own privacy policy applies.

The local proxy is stateless: it does not persist requests or keys and does
not write them to logs. It never sends keys to tools.

## Deleting your data

- Clear the site data for the local Art001 origin in your browser.
- Delete the Art001 data directory (`~/.art001` by default).

The 50108 preview deployment is a development server over HTTP and is not
the recommended place for long-lived real keys; use temporary or low-value
keys there. The downloadable packages are local-only.
