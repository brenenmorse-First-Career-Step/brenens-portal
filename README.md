# brenens-portal

Brenen's Restaurant Group internal team portal.

## Local preview

From this folder, run:

```bash
python3 -m http.server 3000
```

Then open `http://localhost:3000`.

## GitHub

Intended repository:

`brenenmorse-First-Career-Step/brenens-portal`

The local Git repository is initialized on the `main` branch and has that GitHub URL configured as `origin`.

## Vercel

Import the GitHub repository into Vercel with:

- Project Name: `brenens-portal`
- Framework Preset: `Other`
- Root Directory: `./`
- Build Command: leave blank
- Output Directory: leave blank
- Install Command: leave blank

## Configuration

- Web3Forms email delivery is configured for job applications and messages to ownership.
- The Vercel configuration adds basic security headers and asks search engines not to index the internal portal.

## Important production limitations

- The Web3Forms access key is delivered to the browser because this is a static site. Do not treat it as a private server secret.
- The manager passcode is embedded in browser-delivered JavaScript. It is only a convenience gate, not secure authentication.
- Job changes are saved in each browser's local storage, so postings do not currently synchronize across devices.
- Message backups are also local to the browser; email delivery through Web3Forms is the authoritative submission path.
