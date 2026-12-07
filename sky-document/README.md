# Test sky-documents

Documents for testing `starrynight://v1/document?url=` links (SN-289) by hand.
They are sky-document 1.0 (`sky-schemas/schemas/document/v1/sky-document.json`), not
SkySafari `.skyset` files: a link downloads a sky-document only.

| File | What it checks |
|------|----------------|
| `asteroid-belt.json` | Toronto on Earth (named as the home object, so the result does not depend on the starting document), 2027-01-15 04:00 UTC, time stopped, 100-degree field. Selects Ceres; highlights Vesta, Pallas, Hygiea, Juno, Mars and Jupiter. Every reference resolves by **name**. |

Mars and Jupiter also carry `NAIF 499` / `NAIF 599`, as a SkySafari-written
reference would, but Starry Night has no NAIF resolver yet (NAIF ids are not
stored; see the SN-35 macOS integrations plan), so they resolve through the
name fallback. With the names removed, the PUT answers 200 with an
`unresolved` notice for each. This document therefore does not test
designation lookup.

## Hosting

`asteroid-belt.json` is the "real HTTPS test document" of the plan's decision
3. It goes on a Simulation Curriculum HTTPS address, served as
`application/json`. The link is then:

```
starrynight://v1/document?url=<percent-encoded https URL>
```

## Expected result

Checked 2026-12-07 with `PUT /sky/document` on Small Dome Debug, which runs the
same `SNSkyDocumentPut::Split` the link load will use:

- 200, with every highlight and the selection resolved to a `local` reference;
- one notice, `title` / `notApplicable` (a Starry Night document is named by
  its file). That is expected and shows notices reach the caller;
- `GET /sky/document` afterwards shows the instant unchanged and the flow
  `stopped`.

After a link load, expect the same document state only when the link may open
the document: a launch link, or a running edition with a free window. A running
Small Dome answers `window_limit` (it allows one window), and Live mode holds the
link until Live is off. Any other difference is a defect in the link path, not
in the document.
