The Plan Library is a place to propose and analyze not-necessarily enacted redistricting plans, as opposed to the historical state pages (linked from the front page) which outline the history of a state's districts.

# Overall Structure of the Library

Right now the Library is a static set of pages.

The index is at `/library` and contains the three files:
`index.js6` for any page-specific JavaScript
`index.scss` for any page-specific CSS
`index.src.html` for the markup

These three files are compiled on build, to create everything you see at `{siteurl}/library` (ie [dev.planscore.org/library](https://dev.planscore.org/library) in development, and [planscore.campaignlegal.org/library](https://planscore.campaignlegal.org/library) once it goes live)