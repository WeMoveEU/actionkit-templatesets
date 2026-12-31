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

## Email wrappers carry a phone style block (kept, not what makes mailings fit)

Email wrappers live in the ActionKit admin (https://action.wemove.eu/admin/core/emailwrapper/),
not in this repo. A mailing built in the drag-and-drop editor is a complete HTML document with
rows fixed at 750px or 900px, and ActionKit places it inside the wrapper's table.

Since 2026-12-21 every wrapper has the block below in its head: before `</head>`, or right
after the first `</style>` in the wrappers that have no `<html>`/`<head>` tags. It repeats the
editor's own phone rule, and was added on the assumption that Gmail's apps ignore the editor's
`<style>`. That assumption was wrong: a mailing sent before the block existed (#29377) shows
at full size in Gmail on the web and in the Gmail phone app (checked 2026-12-31). The block
does no harm, so leave it where it is; what makes a mailing fit a small screen is the flexible
rows step further down.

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

In the 57 wrappers that also make the rows flexible (next section) the same step is the first
of three in that filter.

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

## Email wrappers make the editor's rows flexible

Since 2026-12-31, 57 of the 64 visible wrappers rewrite the rows of a drag-and-drop mailing
when it is sent. The editor (Beefree, built into ActionKit, whose output ActionKit does not
change) writes every row at a fixed `width:900px` or `width:750px` and shrinks it with one
phone rule in a `<style>` block. Wherever that rule is not applied, the mailing shows at 39% to
46% of its size or is cut off on the right: mail programs that drop style blocks (GMX and
WEB.DE webmail, Gmail in a phone browser, the Gmail app with a non-Google address),
Thunderbird (no media queries in mail), and Gmail on the web when its reading area is narrower
than the mailing. The wrapper now writes the flexible width on each row itself, so nothing
depends on the style block.

The block around the body:

```django
{% store as wm_body %}{% filter tag_links:utms|split:" display: inline-block;"|safeseq|join:" display: block; display: inline-block; margin-left: auto; margin-right: auto;"|split:";width:900px;margin:0 auto"|safeseq|join:";width:100%;max-width:900px;margin:0 auto"|split:";width:750px;margin:0 auto"|safeseq|join:";width:100%;max-width:750px;margin:0 auto" %}
    {% block content %} {% endblock content %}
{% endfilter %}{% endstore %}{% store as wm_ghost %}{% if "max-width:900px;margin:0 auto" in wm_body %}900{% else %}{% if "max-width:750px;margin:0 auto" in wm_body %}750{% endif %}{% endif %}{% endstore %}{% if wm_ghost %}<!--[if mso]><table role="presentation" align="center" border="0" cellpadding="0" cellspacing="0" width="{{ wm_ghost }}" style="width:{{ wm_ghost }}px"><tr><td><![endif]-->{% endif %}
{{ wm_body|safe }}
{% if wm_ghost %}<!--[if mso]></td></tr></table><![endif]-->{% endif %}
```

- The two added steps turn `;width:900px;margin:0 auto` into
  `;width:100%;max-width:900px;margin:0 auto`, and the same for 750px. Rows of another width
  (805px and 825px: 18 mailings in 2026) are not matched and stay fixed.
- Classic Outlook on Windows ignores `max-width`. So the body is kept in `wm_body` and printed
  inside a table that only Outlook reads, as wide as the mailing (900 or 750). A body without
  editor rows (a confirmation email) gets no such table.
- The wrapper's outer table went from `max-width: 900px` to `max-width: 932px`, because its
  `padding: 1rem` would otherwise take 32px off the rows on desktop. Wrapper #1 "Default" has
  no outer table and keeps its filter without `tag_links`; #33 uses `tag_links_if_untagged`.
- A wrapper made with Copy inherits the block; a wrapper written from scratch needs it added.
- Without it: the 7 "Transactional" wrappers (#22 to #28: confirmation emails only, never an
  editor body).
- The wrapper's own template tags and the body must sit in one table cell. No wrapper has a
  text template, so ActionKit builds the plain-text version from the wrapper's HTML, and that
  conversion mixes the lines of table cells that sit side by side. In the "for Recurring
  Donors Only" wrappers #79 to #83 a stray `<td>` had put the wrapper's own `requires_value`,
  `remember` and `store` tags in one cell and the body in the next. Their plain-text part
  carried only the footer, and with the block added the plain-text version no longer compiled:
  ActionKit refused the proofs ("Invalid block tag ... expected 'endfilter'"). The stray cell
  was removed on 2026-12-31 and #78 to #84 got the block the same day; their plain-text part
  now carries the whole mailing.
- A `requires_value` in a mailing's own text still stops the email for a user without the
  value, although the body is now rendered inside `store`: ActionKit refused a proof for a
  user without a monthly donation, as before (checked through #68 on 2026-12-31).
- Testing a change to a wrapper: send a proof through every wrapper changed, not one per
  shape, and check the inbox afterwards for an ActionKit email "has a Template Error". A
  mailing whose own text holds template tags (donor emails with `requires_value`, `store`,
  `if`) needs a proof of that text through its wrapper. Check the plain-text part as well as
  the HTML.
- Undo: take the two steps, the two `store` lines and the Outlook table out again, and set the
  outer table back to 900px.
- Not tested: classic Outlook itself, GMX and WEB.DE webmail, the Telekom Mail app.
- Background: monday task #3467373679.
