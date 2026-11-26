# jorygut.github.io

Serves `https://jorygut.github.io/` — the domain root.

Its only job is `.well-known/apple-app-site-association`, which Apple fetches to
decide whether `https://jorygut.github.io/GymBuddi/r/...` links open the GymBuddi
app instead of Safari. Apple reads that file **only** from the domain root, and
the GymBuddi repo is a project page at `/GymBuddi/`, so it cannot serve it.

`.nojekyll` is required: Jekyll skips directories beginning with a dot, so
without it `.well-known/` is never published and the URL 404s.

The association file's source of truth lives in the app repo, at
`docs/universal-links/apple-app-site-association`. Change it there and copy it
here, so the two cannot drift.
