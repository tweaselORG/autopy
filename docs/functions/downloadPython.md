[**autopy**](../README.md)

***

[autopy](../README.md) / downloadPython

# Function: downloadPython()

> **downloadPython**(`versionRange`): `Promise`\<`string`\>

Defined in: [index.ts:124](https://github.com/tweaselORG/autopy/blob/main/src/index.ts#L124)

Downloads and extracts a Python installation that satisfies the given version range from
[python-build-standalone](https://github.com/astral-sh/python-build-standalone) releases. The installation is cached
in a global directory and reused if possible.

## Parameters

### versionRange

[`SemverVersionSpecifier`](../type-aliases/SemverVersionSpecifier.md)

A semver version or range that specifies the desired Python version. If not specified, the latest
  available version is used.

## Returns

`Promise`\<`string`\>

The path to the Python installation directory.
