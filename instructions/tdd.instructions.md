---
description: 'Test-driven development (TDD) rules for any language'
applyTo: '**'
---

# TDD Guidelines

These rules apply to code in any language. The instructions of each language name the test tools to use.

## New or changed code

Repeat this cycle for one behaviour at a time:

1. **Red:** write a test for the behaviour, run it, and check that it fails for the expected reason
2. **Green:** write the simplest code that makes the test pass
3. **Refactor:** clean the code while all tests stay green

## Existing code without tests

- Before you edit untested code, write a test that captures its current behaviour
- Then follow the cycle above
