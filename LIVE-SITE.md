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

Edits 1-2 were published to gomicro.ai on 30 December 2026.

3. Homepage: full-width grey line (1px, #6b7280) above the Growers & Packhouses /
   Retail & DCs / AI in a Box section, and a "Solutions" heading in it.
4. Homepage: the same line above the High-Precision AI / Customization /
   Adaptation section, a "What's Different" heading, and the black background
   with light text. Card titles in both sections are now h3.

Edits 3-4 were published to gomicro.ai on 30 December 2026.

5. Homepage: the Growers & Packhouses / Retail & DCs / AI in a Box titles are now
   white-outlined buttons matching the banner buttons (`btn btn-primary
   btn-outline-only`), with each card's icon inside. The round arrows below these
   three cards are removed.

Edit 5 was published to gomicro.ai on 30 December 2026.

6. Homepage: those three buttons are the full width of the image above them and
   all the same height (3.5rem).

Edit 6 was published to gomicro.ai on 30 December 2026.

7. Homepage: "What's Different" renamed "The GoMicro Difference", with the line "We
   make the toughest AI assessment problems solvable, affordable and scalable."
   and an "Explore Our Technology" button to /technology.
   The High-Precision AI / Customization / Adaptation cards are removed.
8. Technology page: new "High-Precision AI" block above Patented Illumination /
   Adjustable AI / Synthetic Data / Deploy & Scale, with a button to /ai-qc-models.

Edits 7-8 were published to gomicro.ai on 30 December 2026.

9. Homepage Solutions section: centred heading "Solutions for Every Quality
   Challenge" with the line "AI-powered quality assessment, shelf-life prediction,
   cleaning and sorting."; images have rounded corners (1.5rem); the thin line under
   each image is removed; captions are centred. Buttons and captions now read:
   Growers & Packhouses / "Assess. Clean. Sort."; Retail & Distribution Centres /
   "Quality and shelf life."; Equipment Manufacturers / "AI in a Box." Images,
   links and button style are unchanged.
10. Homepage: the top banner ("Reduce | QC Cost, Rejections", its photo and its
   Quality Control and Shelf Life buttons) is removed. The section in edit 9 is now
   the top of the page: its heading is the h1 (font-size clamp(2rem,4.4vw,3.5rem)), the grey
   line above it is gone, and its images load eagerly.
11. Homepage: the headline is now "Find Your Fresh Produce Quality Solution". The
   Growers & Packhouses card uses `assets/growers-packhouse-20261231.webp` (a crop of
   the old banner photo) and the Retail & Distribution Centres card uses
   `assets/retail-inspection-20261231.webp`. These two are aligned to the
   top; the third stays centred.

Edits 9-11 were published to gomicro.ai on 31 December 2026 (UTC).

12. Homepage repositioned:
   - Headline "Fewer rejections. Lower QC cost." (first sentence in the bright green
     accent) with the line "Quality assessment, cleaning and shelf-life prediction for
     fresh produce, from packhouse to retail."
   - Card images are square at all sizes. Each card has a title above its button and
     no caption below: "Stop rejections before they ship", "Know how many days are
     left", "Build quality control into your machines". Buttons are unchanged.
   - New light section (no heading) between the cards and The GoMicro Difference: the
     first sentence of the PM Fresh testimonial, and "Test it before you buy it" with an
     "Ask About a 15-Day Trial" button to /contact.

Edit 12 was published to gomicro.ai on 31 December 2026 (UTC).

13. Homepage headline: larger (font-size clamp(2.6rem,5.6vw,5rem)) with much more space
   above (clamp(4rem,8.5vw,7.5rem)) and below it (clamp(3.5rem,6.5vw,6rem) to the cards). The
   line under it is slightly larger and now ends "...for fresh produce."

14. Technology page: new light section after "AI & Data", headed "High-Speed QC at Industrial Speeds",
   with the high-speed unit photo from the Industrial QC page, a short paragraph and an
   "Explore Industrial QC" button to /industrial-qc.

Edits 13-14 were published to gomicro.ai on 31 December 2026 (UTC).

15. Technology page: "We Let You Define Your Own Standards" and its four ticked points
   replaced by "AI, without the AI team.", with the line "An equipment manufacturer can now introduce sophisticated AI capabilities without having to invest in:"
   and five points marked with a cross: Computer vision and AI engineers; Training data generation; Imaging technology development; Model training infrastructure; Ongoing AI model refinement.
   The spinach detection photo beside it is unchanged.

Edit 15 was published to gomicro.ai on 31 December 2026 (UTC).

16. Homepage: full-width 1px grey line (#6b7280) between the headline block and the three
   photos, with more space above it (clamp(4rem,8.5vw,7.5rem)) and below it (clamp(3.5rem,6vw,5.5rem)).

Edit 16 was published to gomicro.ai on 31 December 2026 (UTC).

17. Solutions and Products separated.
   - Header, phone menu and footer: "Solutions" (Growers & Packhouses, Retail & Distribution Centres,
     Equipment Manufacturers) and "Products" (GoMicro Exceed, GoMicro SpotCheck, AI in a Box).
     The full menu shows from 960px wide; below that the phone menu is used.
   - New pages: /solutions, /solutions/growers-packhouses, /solutions/retail-distribution,
     /solutions/equipment-manufacturers and /products (all in `assets/solutions-20261231a.js`).
   - Product addresses are unchanged (/gomicro-exceed, /gomicro-spotcheck, /industrial-qc).
     "Industrial QC" is now called "AI in a Box".
   - Moved: SpotCheck's ripening, distribution and retail uses to the retail page; the savings
     calculator link on Exceed to the growers page; "AI, without the AI team" and the reasons
     partners choose GoMicro to the equipment page. Each product page links to its solution page.
   - Homepage cards link to the three solution pages. "Clearing" is now "Cleaning".
   - Technology page: the "AI, without the AI team." line now covers growers, retailers and equipment
     manufacturers; its buttons use the product names.

Edit 17 was published to gomicro.ai on 31 December 2026 (UTC).

18. Menus: "All Solutions" and "All Products" removed. Clicking "Solutions" or "Products" opens
   that page; hovering (or the small arrow, for touch and keyboard) opens the list. In the phone
   menu the two headings are links. The shared scripts are now `index-20261231b.js` and
   `SiteLayout-20261231b.js`.

Edit 18 was published to gomicro.ai on 31 December 2026 (UTC).

19. Evaluation panels and homepage.
   - Homepage: the "Test it before you buy it" section and Mike Fielden's quote removed.
   - Exceed: "Try Before You Buy" panel beside Current Applications; it replaces the older "You can
     test it before you buy it" section. Mike Fielden's quote stays here and only here (also
     removed from the growers page).
   - SpotCheck: "Test AI on Your Own Produce" panel (paid evaluation) replaces "You can test it out".
   - Solution pages: closing sections and buttons reworded to match these two offers.
   - Scripts now `index-20261231c.js`, `routes-20261231k.js`, `solutions-20261231b.js`,
     `gomicro-exceed-20261231b.js`, `gomicro-spotcheck-20261231b.js`.

Edit 19 was published to gomicro.ai on 31 December 2026 (UTC).

20. Ready Applications.
   - Exceed: "Current Applications" is now "Ready Applications", with a new part below it, "Custom
     Apps, Built Rapidly" (1 week to build once we have the images, 2 weeks to deploy). Exceed only.
   - SpotCheck: "Ready Applications" list of 15 kinds of produce to the left of the evaluation panel.
     Fourteen new icons, `assets/produce-*-20261231.svg`, drawn to match the Exceed ones.
   - Scripts now `index-20261231d.js`, `gomicro-exceed-20261231c.js`, `gomicro-spotcheck-20261231c.js`.

Edit 20 was published to gomicro.ai on 31 December 2026 (UTC).

21. AI in a Box and Equipment Manufacturers: models are "deployed within two weeks" of receiving the
   images (was "within a week"), to match Exceed. Scripts now `index-20261231e.js`,
   `industrial-qc-20261231b.js`, `solutions-20261231c.js`.

Edit 21 was published to gomicro.ai on 31 December 2026 (UTC).

22. AI in a Box: "Three things make GoMicro models cheap to build..." is now "Four things make GoMicro
   models economical to build and quick to deploy." Scripts now `index-20261231f.js` and
   `industrial-qc-20261231c.js`.

Edit 22 was published to gomicro.ai on 31 December 2026 (UTC).

23. Solutions matched to the products each sector buys.
   - Growers: the product links under Assess / Clean / Sort are white-outlined buttons (GoMicro Exceed, AI in a Box).
   - Retail: new banner ("Quality you can trust, from farm to shelf") and three pictures with buttons:
     sourcing at the farm (Exceed), QC at the distribution centre (Exceed), in the retail store (SpotCheck).
     Benefits and closing section rewritten to cover both products.
   - SpotCheck: "From receiving dock to shelf" moved here from the retail page.
   - Exceed: custom apps now say 1 week to build, then 1 week to deploy.
   - Solutions and Products overview pages adjusted to match.
   - Scripts now `index-20261231g.js`, `solutions-20261231d.js`, `gomicro-exceed-20261231d.js`,
     `gomicro-spotcheck-20261231d.js`.

Edit 23 was published to gomicro.ai on 31 December 2026 (UTC).

24. Solutions overview page (`/solutions`): the three card pictures are now faded grey photos with a green
   progress statement on top (growers already using it; US supermarket beta trials; foreign-body detection).
   The retail card line now matches the retail page banner. The Products page is unchanged.
   Scripts now `index-20261231h.js`, `solutions-20261231e.js`.

25. AI in a Box: "Build and Tune Apps Yourself" is now "DIY App Build", with shorter text (imaging, single-button
   QC, feedback on what needs improving). Script now `industrial-qc-20261231d.js`.

Edits 24 and 25 were published to gomicro.ai on 31 December 2026 (UTC).

Edited scripts have new `-20261231` names in `assets/`. `index-DMGFl1Go.js` and
`SiteLayout-nl0drOYL.js` only forward to the new copies, and every page maps the old names to
the new ones so that browsers with older scripts cached load the right version.
