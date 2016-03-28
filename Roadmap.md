This page is intended to list all features that should be part of phpab/phpab.

## Tests
- [ ] A/B Tests
- [ ] Multi Variant Tests (**Note from Walter:** Once we have this implemented, simple A/B tests are implemented as well right?)

## Analytics
- [ ] Google Experiments integration. (**Note from Walter:** This could either be a piece of JavaScript code that will be included into the page or we could add a pure PHP API (does that even exists?).
- [ ] MySQL storage
- [ ] PostgreSQL storage
- [ ] MongoDB storage

## Segmentation

Segmentations to limit the Test to a specific customer group.

- [ ] Segmentation per test
- [ ] bypass segmentation (for dev/admin/ip-range ...)
- [ ] Segmentation based on predefined profiles - A profile would be a predefined set of combinations from below.

## Storage

Storage is used to remember the current visistor.

- [ ] Cookie storage

### Implementations
- [ ] Propability segmentation
- [ ] Browser segmentation
- [ ] Country segmentation
- [ ] Operating system segmentation
- [ ] Chained segmentation (5% of the Users from germany using Chrome)

## Configuration
- [ ] Array
- [ ] File (**Note from Walter:** JSON/XML/YAML?)
- [ ] Chained (IMO we do not need that, we could add the tests directly to engine/runner) (**Note from Walter:** I agree, we would need a use case for this)

## Integrations

- [ ] PSR7 Middleware ? (**Note from Walter:** Use case needed)
- [ ] Various Bundles (**Note from Walter:** Do you mean a Symfony Bundle?)
- [ ] Zend Framework 2 Integration (Module)
- [ ] Symfony Integration (Bundle)
- [ ] Wordpress Integration (in the form of a plugin)
- [ ] Laravel Integration
- [ ] Slim Integration