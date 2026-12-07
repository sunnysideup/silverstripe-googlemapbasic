# Breaking changes: 5 -> main

Compared: `5` (e252b34) -> `main` (577ac4b), generated 2026-12-07.

## Summary
The `main` branch requires Silverstripe 6 (recipe-cms ^6.0, framework ^6.3.10), moves the controller extension to `ContentController`, and changes when the map fields are shown.

## Breaking changes

### PHP
- `Model\GoogleMapBasic::canHaveMap()` now returns a strict boolean (`false`) instead of `null` when no rule matches. Also, when `include_in_classes` is non-empty and `exclude_from_classes` is empty, a class not in the include list now returns `false` (previously `null`, same falsy result). Code that compared with `=== null` should be adjusted.
- `Model\GoogleMapBasic::updateCMSFields()` now removes `ShowMap`, `StaticMap`, `Address`, `ZoomLevel`, `Lat`, `Lng` and `InfoWindowContent` from the CMS fields of classes that cannot have a map. Custom code that added or relied on these fields on such classes will no longer see them.
- `canHaveMap()` logic changed: if `include_in_classes` is set and the class is not in it, but `exclude_from_classes` is non-empty and does not contain the class, it still returns true. The rules for which classes get a map may behave differently (unconfirmed).
- `Control\GoogleMapBasicController::GoogleMapBasic()` contains a leftover `|| 1 === 2` condition. It has no effect on behaviour.

### Templates
- `templates/Includes/GoogleMapBasic.ss` now uses `$GoogleMapBasic` and `$StaticMap`. The output is unchanged. Custom overrides of this include are unaffected.

### Configuration
- `_config/config.yml`: `GoogleMapBasicController` is now applied to `SilverStripe\CMS\Controllers\ContentController` instead of `PageController`. Controllers that do not extend `ContentController` lose the extension, and `PageController` no longer gets it directly (it inherits it through `ContentController`). Apply the extension yourself if needed.
- `_config/legacy.yml`: `classname_value_remapping` now targets `SilverStripe\Dev\Command\DbBuild` instead of `SilverStripe\ORM\DatabaseAdmin`. This follows the Silverstripe 6 change and is not breaking by itself.

### Composer
- `silverstripe/recipe-cms` constraint changed from `^4.0 || ^5.0` to `^6.0`. Silverstripe 4 and 5 sites can no longer install this branch.
- Added `silverstripe/framework: ^6.3.10` as a requirement. Upgrade the project to Silverstripe 6 (and its PHP requirement) before switching.
