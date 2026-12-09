# Experimental Arke feature prototypes

This fork is an independent workspace for exploring usability improvements to Arke. It is not an official release or a replacement for the upstream project. The upstream author retains full discretion over design and implementation.

Base: upstream Arke 0.12.1 (7676050). The main branch is kept separate from the experimental `public-prototypes` branch.

| Prototype | Commit | Purpose |
| --- | --- | --- |
| Optical drive ordering | `aea4588` | Put optical drives after other drives using the Windows drive type. |
| Home icon accent | `c851186` | Reuse the selected accent in the full sidebar; the compact rail intentionally stays monochrome. |
| Home location cards | `1af21e2` | Open location cards with a single click. |
| Sidebar known folders | `5129f0b` | Expose six Windows known folders in a collapsible Libraries section, including redirected locations; the compact rail shows their icons. |
| Home known folders | `aa1610f` | Show standard Windows folders on Home using existing shell data and localized labels. The Home Recent section and its background loader are removed. |
| Cloud location visibility | `85acda4` | Hide individual cloud locations from This PC and restore them from the sidebar context menu. |
| Formatting | `6a6f052` | Apply Rust formatting to the sidebar iteration. |

[Compare the source changes](https://github.com/UrOldNeighbor/Arke/compare/7676050...public-prototypes).

## Screenshots

![Home and expanded Libraries](docs/screenshots/home-libraries.png)

![Compact sidebar](docs/screenshots/home-compact.png)

![Layout editor](docs/screenshots/layout-editor.png)

### Feature details

![Optical drives listed last](docs/screenshots/drive-order.png)

![Purple Home icon](docs/screenshots/home-accent.png)

![Home location cards](docs/screenshots/home-cards.png)

### Cloud location visibility

| Hide | Restore |
| --- | --- |
| ![Hide from sidebar menu](docs/screenshots/cloud-hide-menu.png) | ![Show iCloudDrive in sidebar menu](docs/screenshots/cloud-restore-menu.png) |

![This PC after hiding iCloud Drive](docs/screenshots/cloud-hidden.png)

Detail images are crops of actual portable UI captures. A still image illustrates the location cards, not the number of clicks.

## Implementation and verification

- Windows known-folder paths are obtained through `SHGetKnownFolderPath`, rather than assumed profile paths. Desktop, Downloads, Documents, Pictures, Music and Videos are available on Home and in the sidebar, including folders relocated to another drive.
- Libraries is an independent sidebar section, initially after This PC. Edit layout can reorder or hide it. The expanded sidebar supports collapsing the section; the compact rail retains direct folder icons regardless of that collapse state. Hiding Libraries removes its sidebar entries in both modes but does not remove Home cards.
- The Home Recent section and its loading, selection and context-menu implementation were removed. Folder history, address-bar recent locations, Windows document registration and taskbar jump lists are independent and retained.
- The full sidebar Home icon follows the selected accent; the compact icon remains monochrome by design. The app icon is unchanged.
- Cloud locations detected by Arke as `PlaceKind::Cloud` (such as iCloud Drive or OneDrive) can be hidden individually using **Hide from sidebar** on their context menu. Right-click This PC or another sidebar section and choose **Show [name] in sidebar** to restore the entry. The preference is stored by normalized path in Arke's settings, not by provider name. No files are removed, no cloud accounts are disconnected, and no Windows registry settings are changed. This applies to cloud rows in the expanded sidebar; the compact rail already omits these rows. Mapped network drives and pinned favorites are unaffected.

### Reproduce the manual checks

Use an isolated portable copy of the Windows build, with its own data folder. Set `ARKE_LANG=en` before launching or select English in Settings. Open Home, click a known-folder card once, then return to Home. Check all six folders in both sidebar modes. Open Edit layout, move Libraries above This PC, apply, collapse the sidebar, and compare the order. Reopen the editor, drag Libraries to the hide area, apply, and check both modes; restore it by clicking the hidden section in the editor. Collapse Libraries in the full sidebar, switch to compact mode, fully exit the portable instance, and reopen it. Verify the order, visibility and compact preference, then expand the sidebar to check the collapsed state. In Appearance select another accent and verify the full sidebar Home icon changes while the compact icon remains monochrome. Do not change global Windows settings.

For cloud locations, right-click a detected cloud root under This PC, choose **Hide from sidebar**, and check that other drives and Libraries remain. Right-click This PC, restore the cloud entry, hide it again, fully exit and reopen the portable instance, and verify that it remains hidden and can still be restored.

### Results

The Windows Rust stable `release-fast` build completed with zero errors and warnings before subsequent comment-only and formatting cleanup. Manual portable UI checks confirmed optical drive ordering, Home cards, single-click Music navigation, all six redirected known-folder locations in both sidebar modes, Libraries reordering and hide/restore in both modes, persistence of order, visible state, collapsed state and compact mode after a full restart, and a blue-to-purple accent change. Home cards remained visible while Libraries was hidden. The hidden Libraries state across restart and actual opening of a Home card while the section was hidden were not independently verified. Screenshots are actual captures of the portable UI. The installed executable checksum was unchanged during the checks.

Cloud location visibility: the updated Windows Rust stable `release-fast` build completed without errors or warnings (1m 46s). Manual testing with iCloud Drive confirmed hiding, restoration, persistence of the hidden state across a full process restart, and restoration after restart. Other drives and Libraries remained visible. Other cloud providers and multiple cloud accounts were not separately tested. No cloud folder contents were modified. The installed Arke executable checksum remained unchanged.

Keyboard navigation was excluded from this prototype acceptance. An earlier `tests_home_keys` run had 0 passes and 10 failures: eight expected Home with role Button rather than Hyperlink, and two timed out opening Home. The underlying causes were not fully established; this is neither evidence that keyboard navigation works nor conclusive proof of an application regression. The failed suite was not rerun or repaired. Full upstream lint and test acceptance has not been completed.

These are experimental implementations, not production-ready patches. No personal paths, hard-coded machine-specific drive letters in production code or extracted Microsoft icons are included.

Feedback belongs in the relevant [upstream issues](https://github.com/Koimsurai/Arke/issues), respecting the maintainer's current policy of not accepting pull requests. The upstream AGPL-3.0 license and original attribution are retained.
