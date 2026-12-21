# ActionKit Templatesets

## Companion assets repo: `pubstatic` (ALWAYS check it)

The CSS and JS these templates depend on do **not** live in this repo — they live in
**`pubstatic`** (`/Users/lucas/Work/projects/pubstatic`, git `ssh://git@gitlab.wemove.eu:2222/internal/pubstatic.git`).

- The JS bundle is `wemove-main.bundle.min.js`, built from `pubstatic/projects/action-kit/src/js/`,
  entry point `wemove-main.js` (which lists exactly which modules are bundled).
- The CSS is `wemove.css` (Tailwind here drives classes the bundle/styles consume).
- Templates wire to the bundle via `window.*` globals (e.g. `window.blueskyShareText`),
  `data-wm-*` attributes (e.g. `data-wm-share-content`, `data-wm-skip-button`), and `wemove.*` /
  `wemove.utilities.*` helpers.

**Rule:** before claiming any `window.*` var, `data-wm-*` hook, or `wemove.*` helper is unused/dead,
or before explaining how a template behavior works, **read the consumer in `pubstatic` first** —
check `wemove-main.js` imports and the built bundle, not just `src/`. A module sitting in
`modules/obsolete/` and not imported by `wemove-main.js` is NOT in the bundle.

## Supported Languages

The project supports seven languages:

- `en` — English
- `es` — Spanish
- `pl` — Polish
- `nl` — Dutch
- `de` — German
- `fr` — French
- `it` — Italian

## Donation and upscale pages: the form is the default

Since 2026-11-04 `donate.html` and `recurring_update.html` render the donation form
(donations.wemove.eu: `partial-donation_form.html` / `partial-upscale_form.html`) unless the
page custom field (`donation_version` / `upscale_version`) is `widget`, which keeps the
fundraiser-api widget partial. Before, the widget was the default and `form` opted in. The
widget stays as the rollback until fundraiser-api's shutdown (donations-api
`docs/fundraiser-api-shutdown.md`, H4): don't delete the widget partials before then.

## Email wrappers must carry the phone style block

Email wrappers live in the ActionKit admin (https://action.wemove.eu/admin/core/emailwrapper/),
not in this repo. A mailing built in the drag-and-drop editor is a complete HTML document with
rows fixed at 750px or 900px, and ActionKit places it inside the wrapper's table. The editor's
own `<style>` therefore lands in the email body, where Gmail's apps ignore it, and the mailing
shows at half size on a phone.

Since 2026-12-21 every wrapper has the block below in its head: before `</head>`, or right
after the first `</style>` in the wrappers that have no `<html>`/`<head>` tags. A wrapper made
with Copy inherits it; a wrapper written from scratch needs it added. Don't remove it.

```html
<style type="text/css">
@media (max-width:770px){.image_block div.fullWidth{max-width:100%!important}.row-content{width:100%!important}.stack .column{width:100%!important;display:block}.mobile_hide{min-height:0;max-height:0;max-width:0;display:none;overflow:hidden;font-size:0}.desktop_hide,.desktop_hide table{display:table!important;max-height:none!important}}
</style>
```
