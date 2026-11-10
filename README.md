# uritemplate-nv

A URI Template, specified in [RFC 6570](https://www.rfc-editor.org/rfc/rfc6570),
is a string with variables in braces that a program turns into a URI by giving
the variables values. `https://api.example.org/users{/id}{?fields,page}` becomes
`https://api.example.org/users/42?fields=name,email&page=2`. Web APIs publish
their endpoints this way, and an HTTP client expands them. This package brings
URI Templates to novo-lang at all four levels of the RFC.

## What it is

A template is literal text and **expressions**. An expression is written in
braces: an optional **operator**, then one or more variables separated by
commas. Each variable may end in a **modifier**.

| Operator | Expands to | Example | Result for `var=value` |
| --- | --- | --- | --- |
| none | the value, percent-encoded | `{var}` | `value` |
| `+` | the value, with reserved characters kept | `{+path}/here` | `/foo/bar/here` |
| `#` | a fragment: `#` and the value, reserved kept | `{#path}` | `#/foo/bar` |
| `.` | a label: `.` and the value | `X{.var}` | `X.value` |
| `/` | a path segment: `/` and the value | `{/var}` | `/value` |
| `;` | a path parameter: `;name=value` | `{;x,y}` | `;x=1024;y=768` |
| `?` | a query: `?name=value&name=value` | `{?x,y}` | `?x=1024&y=768` |
| `&` | a query continued: `&name=value` | `?a=1{&x}` | `?a=1&x=1024` |

A variable has one of three kinds of value. A **string** is text. A **list** is
a sequence of strings. An **associative array** is a sequence of name and value
strings. A variable with no value is **undefined**, and so is a list or an
associative array with no members. An undefined variable is left out of the
expansion.

Two modifiers change how a value is written.

| Modifier | Meaning | Example | Result for `v=abcdef` |
| --- | --- | --- | --- |
| `:n` | the first `n` characters of a string, with `n` from 1 to 9999 | `{v:3}` | `abc` |
| `*` | explode: write each member of a list or array as its own item | `{/list*}` | `/red/green/blue` |

The levels of RFC 6570 section 1.2 are 1 for `{var}`, 2 for `{+var}` and
`{#var}`, 3 for the other operators and for several variables in one
expression, and 4 for the modifiers. `utparse.level` answers the level of a
parsed template.

## Install

```
novo pkg add uritemplate-nv
```

## Example

This program expands a template with a string, a list and an associative array.

```novo
use uritemplate
use uttypes

fn main() [io]
    let vars = [
        uttypes.var_string("id", "42"),
        uttypes.var_list("fields", ["name", "e-mail"]),
        uttypes.var_assoc("filter", [uttypes.pair("role", "admin"), uttypes.pair("team", "a&b")])]
    match uritemplate.expand("https://api.example.org/users{/id}{?fields,filter*}", vars)
        Ok(uri) => println(uri)
        Err(e) => println(e.message())
```

It prints `https://api.example.org/users/42?fields=name,e-mail&role=admin&team=a%26b`.

Build and test with `novo pkg build` and `novo test tests`.

## What the package contains

| Module | Contents |
| --- | --- |
| `uritemplate` | `expand`: parse a template and expand it in one call. |
| `utparse` | `parse` a template into a `UtTemplate`, `level` of a template, and `variable_names`. |
| `utexpand` | `expand` a parsed template with values, as many times as needed. |
| `uttypes` | The template and value types, constructors for variables, lookup, and the error codes. |
| `utchars` | The unreserved and reserved character sets of RFC 3986, percent-encoding, and the prefix cut. |

Every `pub` declaration is documented where it is declared, and
[the package's page](https://novo-lang.org/packages/uritemplate-nv) is that
reference.

## How to choose an entry point

- A program that expands a template once calls `uritemplate.expand`.
- A program that expands the same template many times calls `utparse.parse`
  once and `utexpand.expand` for each set of values.
- A program that wants to know which variables a template needs calls
  `utparse.variable_names`.

## The rules a user needs

1. **A variable with no binding is undefined.** It is skipped, and when every
   variable of an expression is undefined the expression writes nothing, not
   even its `?` or `#`. A variable bound to the empty string is defined:
   `{#empty}` is `#` and `{?empty}` is `?empty=`.
2. **A list or an associative array with no members is undefined** (RFC 6570
   section 2.3). A string with no characters is not.
3. **Only unreserved characters pass through in most expressions.** The
   letters, the digits, and `- . _ ~` are written as they are. Every other
   byte of the value, in UTF-8, is written as `%` and two upper-case
   hexadecimal digits. A `%` in a value is written `%25`.
4. **`{+var}` and `{#var}` also let the reserved characters through**, and a
   percent-encoded triplet that is already in the value. The reserved
   characters are `: / ? # [ ] @ ! $ & ' ( ) * + , ; =`. A `%` that does not
   begin a triplet is still written `%25`.
5. **A prefix counts characters.** `{v:3}` takes three Unicode code points, not
   three bytes, and never cuts a character in two. A prefix is allowed on a
   string only; on a list or an associative array `expand` answers
   `Err` with `UT_ERR_PREFIX_ON_COMPOSITE`. An explode modifier on a string
   changes nothing.
6. **A list without `*` is its members joined by commas.** `{list}` is
   `red,green,blue`. With `*` the members are joined by the operator's
   separator: `.`, `/`, `;` or `&`, and a comma for the others. With `;`, `?`
   or `&` each member is written as `name=member`.
7. **An associative array without `*` is its names and values joined by
   commas**, in the order given. With `*` each pair is `name=value`, except
   that an empty value is written as the bare name, or as `name=` after `?`
   and `&`.
8. **A literal is written as a URI character string.** Unreserved and reserved
   characters and valid triplets are copied. Any other byte, such as the bytes
   of `é`, is written as triplets.
9. **A template is checked when it is parsed.** An expression with no closing
   brace, a `}` with no `{`, an operator from `= , ! @ |` (which RFC 6570
   section 2.2 reserves), a variable name that breaks section 2.3, a modifier
   that is not `*` or a prefix of 1 to 9999, and in a literal a control byte, a
   space, `"`, `<`, `>`, `\`, `^`, a backtick, `|` or a lone `%`, are each
   refused with a code and the byte offset.
10. **The apostrophe is accepted in a literal.** RFC 6570 section 2.1 leaves it
    out of the literal characters, although RFC 3986 makes it a sub-delimiter,
    and the RFC's own overview table uses it in `'{var}'`.
11. **A variable name is compared as written.** `Some%20Thing` is a name
    with a triplet in it, and it matches a binding of that exact text. Names
    are case-sensitive, and the first binding of a name wins.

## What is not included

- **Matching a URI against a template.** RFC 6570 defines expansion only.
- **Binding values from a JSON document or a map.** The caller builds the
  `UtVar` list. Numbers are strings: `6` and `37.76` are written by the caller.
- **Undefined members inside a list or an array.** A member is a string. A
  pair with no value is left out by the caller.
- **Level restrictions.** The package expands every level. `utparse.level`
  tells a caller whether a template is within the level it accepts.
- **Allocation-free expansion on a microcontroller.** A template is a growable
  list of parts and an expansion is a string of unbounded length, so no module
  here builds for the embedded tier.

## Related packages

- [sfv-nv](https://novo-lang.org/packages/sfv-nv) reads and writes the
  structured field syntax of HTTP headers, which is a different grammar.
- [http-codec-nv](https://novo-lang.org/packages/http-codec-nv) reads and
  writes HTTP/1.1 messages; a client can expand a template and send the request
  it names.

## Tests

The suite is two files under `tests/`.

`tests/uritemplate_suite_tests.nv` runs the
[uritemplate-test](https://github.com/uri-templates/uritemplate-test) suite,
vendored under `tests/data/` at the commit in `tests/data/SOURCE.txt`. It runs
every case of the four files: 64 cases from the overview table of RFC 6570
section 1.2, 117 from the walkthroughs of section 3.2, 53 extended cases, and
36 templates that must be refused, 270 in all. It checks that each template is
within its group's level and that the group's highest template is its level.
Where an associative array has no defined order the suite lists every
acceptable answer, and the harness accepts any of them.

`tests/uritemplate_api_tests.nv` checks the character sets and the encoder at
their edges, the code and offset of each parse error, the level of a template,
and the cases the suite does not state: an empty member in a list, an empty
value in an associative array, and a prefix on a list.

## Licence

Apache-2.0. See `LICENSE`. The files under `tests/data/` are the
uritemplate-test suite, which is also Apache-2.0; its licence is
`tests/data/LICENSE`.
