Some things to consider related to formatting.

Tasks

- Implement alignment and field width.
- Support for 'e', 'g', '%', 'n'.
- Support for thousands separators.
- Resolve ambiguity between the two uses of z (for round-ties-to-zero
  and for negative sign suppression). We also need to resolve
  ambiguity between 'e' for "even" and 'e' for the type.
  Consider a prefix of "r" for specifying rounding mode.

Wild ideas

- Consider implementing `__format__` for `IntermediateForm`.
- Make the precision in the format string optional.
- Support a form of scientific notation with no digits before the point: `3.1415` -> `".3142e-1"`
- Make the number of digits and the presence of a `+` sign in the exponent adjustable.
