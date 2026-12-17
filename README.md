# trywesolutionists.com

Static website, deployed on Netlify from this repository.

## Structure
- `index.html`, `img/`, `fonts/`, `logo.svg`, favicons: the main website
- `audit/<brand-name>/`: one private audit page per brand (not linked anywhere, kept out of search)
- `netlify.toml`: no-index rule for `/audit/*` and redirect for `/audit/`

## Adding a new audit
1. Create a folder `audit/<brand-name>/` with its `index.html`, `img/` and `fonts/`.
2. Commit and push. Netlify publishes it automatically.
3. Send the brand: https://trywesolutionists.com/audit/<brand-name>/
