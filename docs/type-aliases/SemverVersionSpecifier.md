[**autopy**](../README.md)

***

[autopy](../README.md) / SemverVersionSpecifier

# Type Alias: SemverVersionSpecifier

> **SemverVersionSpecifier** = `string` \| `undefined`

Defined in: [index.ts:23](https://github.com/tweaselORG/autopy/blob/main/src/index.ts#L23)

A semver version or range that specifies the desired Python version to download or use for a virtual environment. The
version or range should follow the format defined by [semver](https://www.npmjs.com/package/semver). As
[python-build-standalone](https://github.com/astral-sh/python-build-standalone) doesn't offer all Python versions,
one should typically specify a range (usually a tilde or caret range). If not specified, the latest available version
is used.
