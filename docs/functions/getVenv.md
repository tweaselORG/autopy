[**autopy**](../README.md)

***

[autopy](../README.md) / getVenv

# Function: getVenv()

> **getVenv**(`options`): `Promise`\<(`file`, `args?`, `options?`) => `ExecaChildProcess`\<`string`\>\>

Defined in: [index.ts:225](https://github.com/tweaselORG/autopy/blob/main/src/index.ts#L225)

Creates or gets a virtual environment with the specified Python version and requirements. Returns a function for
running commands in the virtual environment.

Note: If you need a specific version of pip, you can specify that in the requirements and it will be installed before
all other requirements.

## Parameters

### options

[`VenvOptions`](../type-aliases/VenvOptions.md)

The options for creating or getting the virtual environment. See [VenvOptions](../type-aliases/VenvOptions.md).

## Returns

`Promise`\<(`file`, `args?`, `options?`) => `ExecaChildProcess`\<`string`\>\>

A function that can be used to execute Python commands in the virtual environment, with all necessary
  environment variables set up correctly. The function is a wrapper around
  [`execa`](https://github.com/sindresorhus/execa).
