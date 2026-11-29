# Changelog

All notable changes to uritemplate-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.1 — 2026-11-29

### Changed

- The bodies of `utchars.is_unreserved` and `utchars.is_hex` call `ascii.is_alnum` and `ascii.is_hex_digit`; both keep their names, signatures and answers. `hex_upper` stays: it writes any value above 15 as a letter past `F`, where `ascii.hex_digit` takes the low four bits.
- The toolchain floor is 0.26.3, the release that has these calls.

## 0.1.0

The first release.

### Added

- **`uritemplate`**, `expand`: parse a template and expand it in one call.
- **`utparse`**, `parse` into a `UtTemplate` with the checks of RFC 6570
  section 2, `level` for the level of a template, and `variable_names`.
- **`utexpand`**, `expand` for a parsed template, with all eight operators,
  the prefix and explode modifiers, and string, list and associative-array
  values, by the algorithm of section 3.2.
- **`uttypes`**, the template and value types, variable constructors
  (`var_string`, `var_list`, `var_assoc`, `pair`), `lookup`, and the
  `UT_ERR_` codes with `UtError`.
- **`utchars`**, the unreserved and reserved sets of RFC 3986, percent-encoding
  in both of the expansion's allowed sets, and the cut of a prefix at a
  character.
- Two test suites. `uritemplate_suite_tests.nv` runs all 270 cases of the
  uritemplate-test suite, vendored under `tests/data/`.
  `uritemplate_api_tests.nv` covers the character sets, the parse errors and
  their offsets, levels, and the edges of the expansion rules.

### Notes

- A literal may contain an apostrophe, which RFC 6570 section 2.1 omits from
  its literal characters. The RFC's overview table uses `'{var}'`.

### Not included

- Matching a URI against a template.
- Expansion without allocation on a microcontroller.
