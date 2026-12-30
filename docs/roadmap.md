# Roadmap

Work not yet done in this module.

- **Take every character in a search.** A `:` stops the search with an error,
  as Lunr takes the word before it for the name of a field, and so do `(` and
  `c++`, as the script makes the search a regular expression to find the text
  to show under a result.
- **Show the text around a match in any case.** Searching `Green` finds a page
  with `green` in it, but shows no text under the result.
- **Vietnamese by its own code.** Its translation is in `i18n/vn.yaml`, but the
  code of the language is `vi`, so a site that uses `vi` gets no translation.
