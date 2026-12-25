[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

# The Quiet Council

A small, deliberate room for one real question.

Ask something you are trying to decide, understand, or say out loud. Three voices answer from different angles:

- **The Pragmatist** — ground, constraints, next step.
- **The Poet** — texture, feeling, the human detail.
- **The Skeptic** — assumptions, risks, evidence.

Built for the Pollinations **Council of Voices** quest ([#23940](https://github.com/pollinations/pollinations/issues/23940)). It is a static browser app; Pollinations is its only backend.

![The Quiet Council](screenshot.png)

## Run locally

```bash
python3 -m http.server 8080
```

Open <http://localhost:8080>. The Connect button uses Pollinations Pay, so each visitor spends from their own balance, with a default $2 budget and one-day key.

No build step. No backend. The user's key is held in `sessionStorage` by the `@pollinations/ui` connect component.
