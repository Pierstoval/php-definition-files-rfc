PHP RFC: Definition files
=========================

* Version: 1.0
* Date: 2026-18-06
* Author: Alex "Pierstoval" Rock <pierstoval@gmail.com>
* Status: Draft
* Implementation: https://github.com/php/php-src/compare/master...Pierstoval:php-src:defs
* Discussion thread: TODO
* Voting thread: TODO

## Introduction

PSR-1 states this:

> Files SHOULD either declare symbols (classes, functions, constants, etc.) or cause side-effects (e.g. generate output, change .ini settings, etc.) but SHOULD NOT do both.

**Definition files** are a new feature in PHP that allows making a PHP file respect this PSR-1 rule explicitly with no side-effect.

## Proposal

> **Notes:**
> - The "built-in" expression will be used quite often in this RFC, and "built-in" means _"built in PHP or one of the enabled extensions"_, which implies _"accessible at compile-time"_.
> - The expression "global scope" implies "global namespace scope" too for every namespace defined in the file. It basically refers to code that is **outside** any defined structure.

A PHP Definition File is a normal PHP file that has no global state, calls, or mutable statements.

The main goals are the following:

- Respect PSR-1 standard.
- Allow the least possible amount of side-effects when `include`/`require`-ing such file.
- Give more power to the compiler to ensure idempotency of PHP file loading.
- Since they have less side-effects, definition files are more trustable, independent of the loading context, and can therefore be cached for longer periods of time.
- Since all global statements are ought to be compiler-friendly, this might lead to potential more optimizations for the global context.

Here are the properties of a PHP Definition File:

- It must be declared with a `declare(def=1);` statement at the top of it.
- **Allowed:** (in global scope)
  - It can contain **structure declarations**: `const`, `function`, `namespace`, `class`, `interface`, `trait`, `use`, `enum`.
  - `(include|require)(_once)?`: It can include/require a file, as long as this statement is a string literal or a built-in constant (or a mix of both) that can be resolved at compile-time.
  - `if`/`else`/`elseif`, `switch` or `match` statements are allowed, but only if they respect the previous points. This way, you can still define functions/constants/classes depending on PHP versions (see next points about constants).
  - `try/catch/finally` can be used too, as long as they respect the rest too. This could help in indicating some compile-time-related issues, like incompatible PHP versions, or missing PHP extensions (see the [Future Scope](#Future-Scope) section).
  - `throw` is allowed, but can only throw exceptions from built-in exceptions. User-created exceptions are not allowed.
  - **Constants:** The file's global scope can refer to constants defined internally by PHP or its extensions. This means every constant that isn't in the `user` key when calling `get_defined_constants(true)` in PHP, as well as magic constants like `__DIR__`. Only constants that are always available at compile-time will be checked. This way, it can't accidentaly trigger an `Undefined constant` warning for userland, but it can trigger one if a native extension isn't enabled or doesn't have said constant, which can also be detected at compile-time.
- **Disallowed:** (in global scope)
  - `exit/die` are also forbidden in the global scope, and should be replaced with exceptions.
  - `return` is not allowed because it might break the definitions flow and prevent structures/symbols of being defined. An `if` statement can be used instead. This way, polyfills based on PHP version can still work. 
  - Variables: Since the file must not contain statements, the global scope of the file must not refer to any variable, and must not define variables either. Includes superglobals and static class properties.
  - `global` is not allowed, as it can only refer to global variables anyway.
  - Closing tag `?>` is forbidden, as a safeguard against potential `echo` calls.
    - Note: Since _"no closing tag"_ and _"closing tag at the end of the file"_ have the same effect, it's easier to handle the _"no closing tag at all"_ case, mostly because having a closing tag at the end can mess with IDEs or CS fixers that ensure a line feed at the end of every file (file that would therefore have an `echo "\n";` statement in it).
  - Statements like `break` and `continue` are not allowed either, because they implicitly expect a "parent context".
  - `new` is not allowed unless with built-in Exception classes, because constructing a class with wrong parameters, even literals, can lead to side-effects.
- **Special case:** I'm not sure about iterators (`for`, `while`, `do...while` or `foreach`), because I see no proper use-case, but they can still be allowed if they imply no global call statements, though it seems very unlikely anyway. A **separate vote** is planned for this specific case, unless discussions come up to enough demonstrations and proofs of whether this case must be supported. My personal opinion is that it should not be supported.

### Examples

TODO

## Backward Incompatible Changes

None

## Proposed PHP Version(s)

Since this feature is purely additive, it can be added in next minor version, PHP 8.6.

## RFC Impact

### To the Ecosystem

Tooling will have to support the new type of `declare()` statement.

### To Existing Extensions

None

### To SAPIs

None

## Future Scope

- Update tooling like PHP-CS-Fixer to add a rule that adds `declare(def=1);`, similarly to its rule for `declare(strict=1);`, but restrict it to a directory (like `src/`) to avoid adding it to non-definition files. The rule might also include an opt-in "Risky" version that automatically checks the AST to determine whether the file is a Definition file, and add the statement.
- I'm planning on checking what new **compilation optimizations** can be introduced with this new system.
  - For example, since most `if` statements can be resolved at compile-time, this means that the final AST *can* contain no structure, or a single exception throw: maybe this exception can be then thrown at compile-time instead of runtime? More complex, but allows library maintainers to have even more compile-time checks. One drawback is that such file could prevent PHP itself from being started if such error occurs (like with a CLI script, or a FrankenPHP worker), but if there is an error based on compilation context, this error would've been thrown anyway.
- It can potentially also be interesting to discuss about PHP files-loading idempotency: since a definition file's behavior is only composed of compiler-accessible code (instead of runtime-based context), this means that we might update `include/require` to behave like `include_once/require_once` when target is a Definition File.
- In the future, **some** functions can be supported in global scope, but the list has to be very specific to what is possible to do in such file. I'm thinking about things like `dirname()`, `class_exists()`, `extension_loaded()` or `version_compare()`, as long as their content still corresponds to compiler-accessible code. This would add more tasks on the compiler itself because it would need to actually execute the C versions of said functions at compile-time, but this gives a lot more flexibility for libraries to conditionally define some structures depending on the compilation context instead of the runtime-context.
- There can also be a discussion about suggesting a new INI directive: `auto_prepend_definition_file(s?)`:
  - This feature would require that **all** files loaded from such entrypoint have to be Definition Files, ensuring that this directive has zero side-effects.
  - This could be really interesting to help frameworks and libraries provide their most common files in all execution contexts, potentially making HTTP requests more performant because they would already include commonly used definitions.<br>One example is Symfony, which added a "preload" script (in Symfony 4.4 in 2019) that devs can use with `auto_prepend_file`. The way this script is currently generated would need to change (because for now it uses variables and is SAPI-conditional), but conceptually it's mostly a list of `require` statements for classes.

## Voting choices

Vote 1 is about the main feature itself, and requires a 2/3 majority.
Vote 2 is about supporting iterator statements in the global scope, and requires a 1/2 majority.

Voting times will be the same for both questions.

## Implementation

Link: https://github.com/php/php-src/compare/master...Pierstoval:php-src:defs

PR content:

- Support for a new `declare()` statement
- Add three new `_zend_compiler_globals` for each compiled file:
  - `bool has_close_tag`: records whether the file contains a `?>` instruction in its global scope.
  - `uint32_t current_scope_depth`: records the scope depth (anything above 0 will correspond to global functions, class methods, etc.).
  - `uint32_t def_switch_depth`: edge-case that allows supporting the `break` statement only if it's located inside a `switch` statement.
- Updating `Zend/zend_compile.c` to update these vars during compilation, and throw `E_COMPILE_ERROR` if a definition file doesn't match the constraints. Most of the "definition file" constraints are checked in the `zend_def_validate_expr()`, `zend_def_validate_stmt()` and `zend_def_validate_const()` functions.
- Lots of tests were created, at least one for each constraint.

## References

- [PSR-1: Basic Coding Standard](https://www.php-fig.org/psr/psr-1/)

## Rejected Features

- Use another extension file, like `.phpd` or others. PHP has never cared about file extensions, and starting to care about it is too much of a BC break on PHP's native behavior. It is also usually unexpected from end-users, and needs a lot of changes in all tooling that currently relies on reading `.php` files.
- Use another opening tag, like `<?phpo` or alike. Similarly, this goes far beyond PHP's native syntax, and needs a too huge update of the ecosystem and tooling to be supported.

## Changelog

- 1.0: First draft.
