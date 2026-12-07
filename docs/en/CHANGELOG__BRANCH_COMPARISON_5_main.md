# Breaking changes: 5 -> main

Compared: `5` (364c08d) -> `main` (e349061), generated 2026-12-07.

## Summary

The `main` branch drops Silverstripe 4/5 support and requires Silverstripe 6. It also renames the extension hook methods on `MetaTagsSTE` and `MetaTagsSiteConfigDE`, and changes the CMS field layout.

## Breaking changes

### PHP

- `MetaTagsSTE::MetaComponents(&$tags)` is renamed to `updateMetaComponents(&$tags)`. This is our own class, so it is a breaking change. Code that calls `$page->MetaComponents(...)` or overrides the method must use the new name.
- `MetaTagsSiteConfigDE::populateDefaults()` is renamed to `onAfterPopulateDefaults()`. Code that calls or overrides the old name must be updated.
- `MetaTagsSiteConfigDE::requireDefaultRecords()` is renamed to `onRequireDefaultRecords()`. Code that calls or overrides the old name must be updated.
- `MetaTagsApi` constructor: `$page` is now a promoted `protected` property. The separate `protected $page` declaration was removed. Subclasses that redeclare `$page` with a different signature may conflict. Behaviour is otherwise the same (unconfirmed).
- `MetaTagsApi` cache reading now uses `unserialize(..., ['allowed_classes' => false])`. If the cached metatags contain any object, they are discarded and rebuilt. Custom code that stores objects in this cache will lose them.
- `MetaTagsApi` now sets `$_SERVER['REQUEST_URI'] ??= ''` when it builds the cache key. This is a minor behaviour change.
- `MetaTagsApi` now uses `instanceof Controller` and `instanceof Image` checks. Values that are not of those types are ignored where they were previously accepted. For example, a non-`Controller` object with a `CanonicalLink` method is no longer used (unconfirmed).
- The `use` import of `MetaTagsContentControllerEXT` was removed from `MetaTagsApi`. This is internal.

### Database

- `MetaTagsSiteConfigDE::onRequireDefaultRecords()` now reads the column list with `SHOW COLUMNS FROM "SiteConfig"` and matches `FaviconID` and `WebAppManifestIconID` exactly. This makes the old-column migration stricter. It is also MySQL-specific, as before.

### Templates

- `MetaTagsSTE::MetaComponents` is renamed to `updateMetaComponents`. Templates that call `$MetaComponents` through this extension may stop working. Check them (unconfirmed).

### Configuration

- `MetaTagsSTE` has a new `scaffold_cms_fields_settings` private static. It ignores `MetaTitle`, `AutomateMetatags`, `ExcludeFromSearchEngines`, `CanonicalURL` and `ShareOnFacebookImage` in scaffolding. If you relied on these fields being scaffolded automatically, they no longer are.
- CMS fields: `MetaTitle`, `AutomateMetatags` and `CanonicalURL` are now pushed to the end of the `Root.Main.Metadata` toggle composite. They were previously inserted before `MetaDescription`. The fields are added only if `Root.Main.Metadata` is a `ToggleCompositeField`. Custom CMS field code that depends on field position will behave differently.
- The description text of the `CanonicalURL` field changed.

### Composer

- `silverstripe/framework` changed from `^4.0 || ^5.0` to `^6.3.10`. Silverstripe 4 and 5 are no longer supported.
- `silverstripe/recipe-cms` changed from `^4.0 || ^5.0` to `^6.0`.
- `bimthebam/silverstripe-web-app-manifest` changed from `^1` to `^2.0`. This is a major version jump.
- `sunnysideup/silverstripe-externalurlfield` changed from `5.x-dev` to `dev-main`. The new constraint is a dev branch, so the installed version is unstable.
