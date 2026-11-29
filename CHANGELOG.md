# Changelog

## [Unreleased] — from 80cd0e6 to e252b34 (2026-11-29)

### Changed
- The module's page extension now builds on SilverStripe's generic `Extension` class instead of the CMS-specific `SiteTreeExtension`, as part of the Silverstripe 5 upgrade. It can therefore be applied to any data object, not only site tree pages.
- The Google Maps script is now loaded asynchronously (`loading=async` and an `async` script tag), so it no longer blocks page rendering.
- The map-visibility check and the external-link helpers now explicitly return `null` when no map applies, and the address is cast to a string before URL-encoding. This avoids deprecation notices on newer PHP versions.
- The "Show map" checkbox in the CMS is now created via the `create()` factory.
- Code tidy-ups (strict types declaration, lint fixes, reformatted `composer.json`) with no intended behaviour change.

### Fixed
- Delayed/async loading of the map JavaScript so the map callback is not triggered before the page is ready.

### Dependencies
- No package changes in the diff. `composer.json` was only reformatted and still requires `silverstripe/recipe-cms` `^4.0 || ^5.0`, even though the commit log mentions aligning Sunnysideup dependencies with SS5.

### ⚠️ Review carefully
- The extension's base class changed (`SiteTreeExtension` to `Extension`). Any project code that relies on SiteTree-specific extension hooks or typing may behave differently.
- The Google Maps API URL now includes `loading=async`, and the script is async. Check that custom JavaScript doesn't assume the Maps API has loaded synchronously.
- Strict types are now enabled in the model class, which could surface type errors if non-string values are passed in.
- `composer.json` still allows Silverstripe 4 (`^4.0`), but the code now targets SS5's `Extension` class, so SS4 compatibility is unverified.


To save time and speed up development, we do not maintain a change log.

Please see commit log on github for changes or contact Sunny Side Up for more information.
