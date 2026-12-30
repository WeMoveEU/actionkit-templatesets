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

## Email wrappers carry the button fallback

Since 2026-12-30 every email wrapper (all 64 visible ones) runs the mailing body through one
extra step, so buttons made in the drag-and-drop editor stay readable in BT Mail-type webmail
(BT Mail, Skynet, Tin.it). Those webmails drop `display:inline-block` and every class name, so
the editor's button lost its background and showed white text on white. The step sits in the
filter around the body:

```django
{% filter tag_links:utms|split:" display: inline-block;"|safeseq|join:" display: block; display: inline-block; margin-left: auto; margin-right: auto;" %}
    {% block content %} {% endblock content %}
{% endfilter %}
```

Normal mail programs use the last `display` value, so nothing changes for them. BT-type webmail
falls back to `display: block`, which keeps the colour behind the text. Mailings need nothing:
no coloured block around a button and no rule for campaigners.

- A wrapper made with Copy inherits the step; a wrapper written from scratch needs it added.
  Don't remove it. Wrapper #1 "Default" has the step without `tag_links`; #33 uses
  `tag_links_if_untagged`.
- The wrapper's own footer "DONATE!" button (35 wrappers) has the same fallback on its `<a>`
  (`display:block;display:inline-block;margin-left:auto;margin-right:auto`), and its `<p>` uses
  `margin:0;padding:16px 0` so the button keeps its height.
- Testing a wrapper: send a proof (`POST /rest/v1/mailer/<id>/proofs/`). The "for Recurring
  Donors Only" wrappers need a proof user with an active monthly donation (user #108, "Dummy
  Test Donor"). The "Transactional" wrappers only render for confirmation emails: sign a
  developer test petition (`developers-testing-campaign-petition-<LANG>`; for NL,
  `lucas-test-donate-petition-NL`).
- The REST API does not see hidden wrappers; show one first
  (`/admin/core/emailwrapper/<id>/show/`).
- Background: monday task #3467374074.
