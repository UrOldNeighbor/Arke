# Experimental Arke feature prototypes

This fork is an independent workspace for exploring usability improvements to Arke. It is not an official release or a replacement for the upstream project. The upstream author retains full discretion over design and implementation.

Base: upstream Arke 0.12.1 (7676050). The main branch is kept separate from the experimental `public-prototypes` branch.

| Prototype | Commit | Purpose |
| --- | --- | --- |
| Optical drive ordering | `aea4588` | Put optical drives after other drives using the Windows drive type. |
| Home icon accent | `c851186` | Reuse the selected accent instead of a fixed orange icon. |
| Home location cards | `1af21e2` | Open location cards with a single click. |
| Sidebar known folders | `5129f0b` | Expose actual Windows known folders, including redirected locations. Currently separate rows, not a collapsible group. |
| Home known folders | `aa1610f` | Show standard Windows folders on Home using existing shell data and localized labels. |
| Formatting | `6a6f052` | Apply Rust formatting to the sidebar iteration. |

[Compare the source changes](https://github.com/UrOldNeighbor/Arke/compare/7676050...public-prototypes).

Build verification: the Windows `release-fast` build completed successfully using Rust stable. Functional UI testing, screenshots and full upstream lint/test checks have not yet been completed. These are exploratory implementations, not production-ready patches. No personal folder paths, machine-specific drive letters or extracted Microsoft icons are included. Recent files and the upstream app icon remain unchanged.

Feedback belongs in the relevant [upstream issues](https://github.com/Koimsurai/Arke/issues), respecting the maintainer's current policy of not accepting pull requests. The upstream AGPL-3.0 license and original attribution are retained.
