This page is intended to list all features that should be part of phpab/phpab.

## Tests
- [x] A/B Tests
- [x] Multi Variant Tests (**Note from Walter:** Once we have this implemented, simple A/B tests are implemented as well right? **YES** as a A/B-Test is a limited subtype of MV-Test(note from Patrick)
- [x] Runner/Engine can have as many tests, each one with n variants, each one with a different traffic splitting policy.
- [x] Each Runner/Engine can have just one tracking (Analytics) policy (**Note from Nano:** Cannot think of a case where you need two different tracking policies) (**Patrick**: i agree).

## Analytics
- [x] Google Experiments integration. (**Note from Walter:** This could either be a piece of JavaScript code that will be included into the page or we could add a pure PHP API (does that even exists?, **Note from Nano**: I never saw it and I wouldn't do it, since it wouldn't be asynscronous, and doing it asyncronous would be difficult to justify).
- [ ] Google Analytics custom variables (I had some good experiences with it)
- [x] PDO storage
- [x] MongoDB storage
- [ ] Any 3rd party ab test platform besides Google?

**Note from Nano**: Implementations that require DB connections should probably be "suggested" as packages, since they might be heavy on requirements and we should keep the main lib as thin as possible. In addition, should table/fields be passed as configuration or as built-in setup? Do you see them working with a DBAL you can inject or it will internally use a DBAL (Doctrine or PDO?). **Walter:** PDO storage will suffice since you can get the internal connection from Doctrine which is PDO as well. This would maybe be a candidate to be part of a separate package.


## Segmentation

Segmentations to limit the Test to a specific customer group.

- [x] Segmentation per test
- [ ] bypass segmentation (for dev/admin/ip-range ...)
- [ ] Segmentation based on predefined profiles - A profile would be a predefined set of combinations from below.
- [ ] Segment depending on the variant of another test (it sort of makes sense to me). **Note from Patrick** nice idea

### Implementations
- [x] Propability segmentation
- [ ] Browser segmentation
- [ ] Country segmentation
- [ ] Operating system segmentation
- [ ] Chained segmentation (5% of the Users from germany using Chrome)

## Storage
Storage is used to remember the current visistor.

- [x] Cookie storage

## Configuration
- [ ] Array
- [ ] File (**Note from Walter:** JSON/XML/YAML?)
- [ ] Chained (IMO we do not need that, we could add the tests directly to engine/runner) (**Note from Walter:** I agree, we would need a use case for this) (**Note from Nano**: Behind the scenes, configurators could use a Chainable class. I'm not saying to advertise it, but a valid use case could be unit testing, since it would allow you to make many combinations without defining huge arrays).

## Integrations
- [ ] Zend Framework 2 Integration (Module)
- [ ] Symfony Integration (Bundle)
- [ ] Wordpress Integration (in the form of a plugin)
- [ ] Laravel Integration
- [ ] Slim Integration

## Architecture
- [ ] Each core class, must implement core interfaces.
- [ ] Every custom functionality can be injected as long as they extend core interfaces.

## Development
- [x] It will be compatible with php 5.3 and above. **Walter:** PHP 5.3 and 5.4 have reached their end of life. PHP 5.5 is still supported till july 2016. Is that something we still want to develop forOr do we develop with PHP 7 in mind? http://php.net/supported-versions.php
**Nano:** I don't mind giving support for oldies if that doesn't forces us to use too old dependencies. Travis will take care of testing it in versions I'm not even going to virtualise :). I think phpunit 4.8 (5.4+) is enough for what we need to cover. If that's not the case, we can revise the support policy.
- [x] It will be fully unit tested
- [x] It will use Travis
- [x] It will use a code coverage service. https://www.codacy.com/? https://codecov.io/? **Note from Patrick** I like scruntinizer which has also coverage reports
- [ ] Codeception or Behat testing? (I see, somehow, the need, since cross request consistency is a core feature)
- [x] PSR-1 compliant
- [x] PSR-2 compliant
- [x] PSR-4 autoload compliant