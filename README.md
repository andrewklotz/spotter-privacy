# spotter-privacy

The public pages for **Spotter**, a kids' bird-spotting iOS app. Two static
files, no build step, no dependencies.

| Page | Served at | Used for |
|---|---|---|
| `index.html` | `/` | The privacy policy. App Store Connect requires a privacy URL even though the app collects nothing. |
| `support.html` | `/support.html` | The support page. Also a required URL. |

The app itself lives in a separate private repo. This one exists only so the
two pages can be public without publishing the app's source, art and models
alongside them.

## Publishing

Settings → Pages → Deploy from a branch → `main` / root.

URLs land at:

```
https://<username>.github.io/spotter-privacy/
https://<username>.github.io/spotter-privacy/support.html
```

## Editing

Edit the source of truth in the app repo at `docs/privacy-site/`, then copy
both files here. Keeping the originals with the app is deliberate: the policy
describes what the code does, so it should change in the same commit the
behaviour does.

If anything about data handling changes, update the effective date at the top
of `index.html` before the new version ships.
