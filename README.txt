OSJL PROPERTY ATLAS — TAB 08 REVISION 3

INSTALLATION
Replace index.html, app.js, styles.css in the existing repository root.
Keep all existing LOGO/, DIAGRAM/, PICTURE/, PLAN/ and other assets.
DATA/OSJL_183_Stores.csv is included for reference and is unchanged from the original supplied CSV. Do NOT overwrite your current CSV if you have since added classifications or made edits.

CHANGES FROM REVISION 2
- The Not assessed explanation is inline with the gray legend swatch; the separate explanation box and extra KPI label have been removed.
- Section 04 now displays three side-by-side strategy columns with each diagram directly above its vertically stacked property cards. On narrow screens the columns stack. The strategy filter and diagram toggles remain available. Unclassified and not-applicable records are listed separately below the three columns.
- No changes to other sections, tabs, or source data.

OPTIONAL CSV COLUMN: Infill_Development_Type
Use Pad-Site Development, End-Cap Expansion, Side-Lot Infill, No Infill Potential, or N/A. Blank values remain unclassified. No automatic strategy assignments are made. The included original CSV does not contain this column. Existing classifications in your own newer CSV are supported; keep your newer CSV when deploying.

VALIDATION
Offline Chromium checks passed: overview counts and inline legend, all eight tabs, popup activation/dismissal, classification grouping with synthetic assignments (not included), vertical stacking and horizontal alignment, filters, and responsive navigation. JavaScript syntax passed. Online satellite imagery and deployed GitHub Pages were not tested.
