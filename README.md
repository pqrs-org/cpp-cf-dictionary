[![Build Status](https://github.com/pqrs-org/cpp-cf-dictionary/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-cf-dictionary/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-cf-dictionary/blob/main/LICENSE.md)

# cpp-cf-dictionary

A utility for `CFdictionary`.

## Requirements

cpp-cf-dictionary depends the following classes.

- [pqrs::cf::cf_ptr](https://github.com/pqrs-org/cpp-cf-cf_ptr).

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
