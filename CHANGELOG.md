<!-- DOCTOC SKIP -->
# Changelog

## [1.4.0](https://github.com/City-of-Helsinki/django-logger-extra/compare/v1.3.1...v1.4.0) (2026-12-11)


### Features

* Add configurable Gunicorn access path filter ([daf2e07](https://github.com/City-of-Helsinki/django-logger-extra/commit/daf2e0709e0f3827977bb841645033ba6cd95659))
* Optionally match trailing slash paths ([5dfcc66](https://github.com/City-of-Helsinki/django-logger-extra/commit/5dfcc665bd092513b58a792662cc14c5c42152a5))


### Bug Fixes

* Use incoming X-Forwarded-For header ([498164a](https://github.com/City-of-Helsinki/django-logger-extra/commit/498164a903897e17a632f9c98552abdd9ba24771))


### Documentation

* Fix root logger and optional parts in the Gunicorn example ([aa768b8](https://github.com/City-of-Helsinki/django-logger-extra/commit/aa768b8451a5baf85ec8855ed25ec97c3a9cb9e4))

## [1.3.1](https://github.com/City-of-Helsinki/django-logger-extra/compare/v1.3.0...v1.3.1) (2026-11-05)


### Dependencies

* Add support for Django 6.1 ([ab42104](https://github.com/City-of-Helsinki/django-logger-extra/commit/ab4210467f9c1a435ad14f5598d70fcbff00d74e))
* Add support for Python 3.15 ([4f2d6a5](https://github.com/City-of-Helsinki/django-logger-extra/commit/4f2d6a5a09d45f88ebab841af9f270ac9a469709))
* Drop support for Python 3.10 ([a6ea44f](https://github.com/City-of-Helsinki/django-logger-extra/commit/a6ea44f348779a1c070ae41f77f5308d83b4ddf9))

## [1.3.0](https://github.com/City-of-Helsinki/django-logger-extra/compare/v1.2.0...v1.3.0) (2026-10-09)


### Features

* Add request id validation to middleware ([ef3a33e](https://github.com/City-of-Helsinki/django-logger-extra/commit/ef3a33e8522fd03e45c2e3f659ec39a82d70d833))


### Bug Fixes

* Replace end-of-line with end-of-string ([abbfcb7](https://github.com/City-of-Helsinki/django-logger-extra/commit/abbfcb78901134592bd75b73d633c243e4b1540a))


### Dependencies

* Django-resilient-logger patch requires version &gt;= 3.1.0 ([f690662](https://github.com/City-of-Helsinki/django-logger-extra/commit/f690662579398e193a836483b4681d6fec411a0f))

## [1.2.0](https://github.com/City-of-Helsinki/django-logger-extra/compare/v1.1.2...v1.2.0) (2026-10-09)


### Features

* Actor email patches for django-auditlog, django-resilient-logger ([6b7c2b6](https://github.com/City-of-Helsinki/django-logger-extra/commit/6b7c2b6b3847c59fa6be8af2153760f94ee0346f))

## [1.1.2](https://github.com/City-of-Helsinki/django-logger-extra/compare/v1.1.1...v1.1.2) (2026-04-13)


### Dependencies

* Drop support for django 4.2, 5.1, add 6.0 support ([5eedbc6](https://github.com/City-of-Helsinki/django-logger-extra/commit/5eedbc6ba24d1ef7505d90c170d11ad997757c7d))

## [1.1.1](https://github.com/City-of-Helsinki/django-logger-extra/compare/v1.1.0...v1.1.1) (2025-12-18)


### Bug Fixes

* Default to str in json serialization ([f56b71c](https://github.com/City-of-Helsinki/django-logger-extra/commit/f56b71c3ff5829cb8d80d7b020780177c13bad21))

## [1.1.0](https://github.com/City-of-Helsinki/django-logger-extra/compare/v1.0.0...v1.1.0) (2025-11-20)


### Features

* Add formatters for gunicorn ([f7a5eb9](https://github.com/City-of-Helsinki/django-logger-extra/commit/f7a5eb958e118e56a2f7a062aa211f4f2627f8cf))


### Documentation

* Use double quotes in README code blocks ([199358c](https://github.com/City-of-Helsinki/django-logger-extra/commit/199358c069582255d466a0e9b73ba3895d359878))

## [1.0.0](https://github.com/City-of-Helsinki/django-logger-extra/compare/v0.1.0...v1.0.0) (2025-11-13)


### Dependencies

* Update python and django version support ([c1eccc4](https://github.com/City-of-Helsinki/django-logger-extra/commit/c1eccc4bf013839c9084da0706ba34a1c208de90))
