[**autopy**](../README.md)

***

[autopy](../README.md) / VenvOptions

# Type Alias: VenvOptions

> **VenvOptions** = `object`

Defined in: [index.ts:183](https://github.com/tweaselORG/autopy/blob/main/src/index.ts#L183)

Options for creating or getting a virtual environment with specific requirements.

## Properties

### allowPythonUpgrade?

> `optional` **allowPythonUpgrade?**: `boolean`

Defined in: [index.ts:209](https://github.com/tweaselORG/autopy/blob/main/src/index.ts#L209)

Whether to allow upgrading the Python version of the virtual environment if it is already created. Defaults to
true. If false, calling `getVenv()` on an existing venv with an older (non-matching) Python version will throw an
error. If true, the Python version will be upgraded if necessary. This will cause the venv to be recreated.

***

### checkRequirements?

> `optional` **checkRequirements?**: `boolean`

Defined in: [index.ts:203](https://github.com/tweaselORG/autopy/blob/main/src/index.ts#L203)

Whether to check if the requirements are already satisfied and install them if necessary. Defaults to true. If
false, the virtual environment may not have (all) the specified packages installed.

***

### name

> **name**: `string`

Defined in: [index.ts:185](https://github.com/tweaselORG/autopy/blob/main/src/index.ts#L185)

The name of the virtual environment.

***

### pythonVersion

> **pythonVersion**: [`SemverVersionSpecifier`](SemverVersionSpecifier.md)

Defined in: [index.ts:187](https://github.com/tweaselORG/autopy/blob/main/src/index.ts#L187)

The Python version to use for the virtual environment. Passed to [downloadPython](../functions/downloadPython.md).

***

### requirements

> **requirements**: `object`[]

Defined in: [index.ts:189](https://github.com/tweaselORG/autopy/blob/main/src/index.ts#L189)

The list of Python packages and their versions to install in the virtual environment.

#### name

> **name**: `string`

The name of the package to install.

#### version

> **version**: `string`

A [PEP 440 version specifier](https://peps.python.org/pep-0440/#version-specifiers) that defines the version
of the package to install.
