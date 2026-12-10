# Чекатека — public pages

The Чекатека privacy policy and terms of use, in Ukrainian. GitHub Pages builds
the site straight from `main` with Jekyll; there is no build step of our own.

| Page | Source |
| --- | --- |
| `/uk/privacy/` | `uk/privacy.md` |
| `/uk/terms/` | `uk/terms.md` |

Links between pages are relative, so the site works on
`<owner>.github.io/<repo>/` now and on our own domain later without changes.
The app opens these pages from the consent screen and from *Приватність і
згоди*.

## Changing a document

- The version is the date under the heading. It is written once, in
  `_config.yml` (`privacy_version` / `terms_version`, and `…_version_date` for
  the words); the pages read it from there.
- chekateka-be records the same date with every consent
  (`LEGAL_DOCUMENT_VERSIONS` in `src/legal/legal-documents.ts`). A new version
  means a new date here and the same date there, released together: the bump
  makes the app ask everyone to accept again.
- Before changing a published version, copy it to `uk/privacy/<old version>.md`
  (or `uk/terms/…`) with `permalink: /uk/privacy/<old version>/` and
  `home: ../../../`. The archive sits one level deeper, so a relative link in
  the text (such as `../terms/`) needs one more `../`. A consent recorded
  against that version has to stay provable.

## What the pages promise

The policy describes what the backend and the app do. When one of these
changes, the policy changes with it, under a new version:

| The policy says | Where | In the code |
| --- | --- | --- |
| Which data is stored | section 3 | chekateka-be `src/entities` |
| Every service that receives data | section 5 | chekateka-be `docs/BE_IMPLEMENTATION_PLAN.md` §7 |
| How long each kind of data is kept | section 6 | chekateka-be `src/retention/retention.job.ts`, the backup script |
| Export and account deletion | section 8 | chekateka-be `GET /me/export`, `DELETE /me` |
| Tokens in the system keystore, no photos saved to the gallery | section 4 | chekateka-mobile |

## The support address

`support_email` in `_config.yml`; the footer shows it once it is set.

## Preview locally

```bash
gem install jekyll kramdown-parser-gfm webrick
```

```bash
jekyll serve
```
