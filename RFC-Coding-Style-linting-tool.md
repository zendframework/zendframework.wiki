# RFC Coding Style linting tool

## Introduction

This RFC is about the election about what tool fits better with coding style guidelines for zendframework projects.

## Requirements

The tool:

1. MUST provide a resume of violations detected by each file.
2. MUST provide a way of automatically fix coding style violations whenever these can be automatized.
3. MUST provide a config file. We don't want to append too many arguments in command line.
4. MUST be compatible with contributors environments and CI environments.
5. MUST be `semantic versioning` compliant. i.e. Newer versions of the tool should not require to change the config file.
6. MUST allow exclude a file from check and fix.

## Optional

1. Easy to add custom checks and fixers.
2. Good performance for check coding style.
3. Good performance for fix coding style violations.
4. Allow granular rules by file instead of global.

## Coding style rules

1. PSR-1 checks and fixes
2. PSR-2 checks and fixes
3. PSR-4 checks and fixes.
4. PHP Short array notation check and fix.
5. File docblocks (copyright, LICENSE URL, ...) check and fix.
6. Check for missing class docblocks.
7. Check for missing method docblocks.
8. Check for missing `@param`, `@throws`, `@return` tags where needed.

## Tools comparison:

* PHP_CodeSniffer: https://github.com/squizlabs/PHP_CodeSniffer
* PHP-CS-Fixer: https://github.com/FriendsOfPHP/PHP-CS-Fixer

|                  | **PHP-CS-Fixer** | **PHP_CodeSniffer** |
|------------------|------------------|---------------------|
| **Requirements** |       5/6  *1    |       4/6 *2        |
|   **Optional**   |       1/5        |                     |
| Custom rules     | Requires PR approval by the vendor | Just add the rule to config file (T+0) |
| Perf. Check.     | Only check changed files after the first whole scan | |
| Perf. Fix.       |              |
| Granular rules   | NO | NO |
|  **CS rules**    | 3/8 | |

1. Semantic versioning is only for SF projects. Rest of projects suffer of addition/deletion of default fixers.
2. PHPCBF requires patch command. This is not compatible with Windows environments because a) Don't exists b) The GNU port fails due system line endings