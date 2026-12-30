# Live site snapshot

`live-site/` is a copy of the built files served at https://gomicro.ai on
30 December 2026 (site last updated 18 December 2026).

- These are compiled files, not the source. The original source project is not
  in this repository; `src/` holds the older March 2026 site.
- `calculator-send.php`, the calculator's "Email My Results" handler, exists
  only on the server and is not included here.
- Only files used by pages linked from the site are included. Unlinked pages,
  old builds and the subdomain apps are left out.

## Edits made after the snapshot

Repeat these in the original source project.

1. Homepage banner: "Rejection Risk" changed to "Rejections".
2. Homepage: the High-Precision AI / Customization / Adaptation section moved
   below the Growers & Packhouses / Retail & DCs / AI in a Box section.

Not published to gomicro.ai as of this commit. The homepage script was copied to
`assets/routes-20261230a.js` and mapped in `index.html` so that browsers with the
old script cached load the new one.
