# Data format

## Presentation text

Presentation text is textual material that should be presented when a token,
sentence, source division or source is rendered but should remain unavailable
for annotation. Typical examples include punctuation, verse numbering and
section headings.

Presentation text is stored in the columns `presentation_before` and
`presentation_after` in the tables `tokens`, `sentences` and
`source_divisions`.

The columns are intended for different purposes. The columns in the
`source_divisions` table can contain any amount of text. They are therefore
suitable for introductory material like prologues or chapter headings.

The columns in the `sentences` and `tokens` tables are intended for short
strings that are exempted from annotation. These columns are therefore in
practice restricted to strings of a certain length (see the database schema for
the exact value).

The columns in the `sentences` table should only be used for text that
unambiguously indicates a fixed break between sentences. An example would be
stage directions in drama. The columns in the `tokens` table, on the other
hand, can contain any presentation text that intervenes in the running text.
This is typically punctuation and inter-word spacing (including line breaks in
poetry or drama).

Because of their different purposes, the columns have different semantics with
respect to the merging of sentences. Two sentences can be merged when there is
presentation text intervening between them but only when this is represented in
the relevant `tokens` columns. If there is material in any of the `sentences`
columns, it is interpreted as a fixed sentence boundary, which prevents merging
of the two sentences.

Sentences from different source divisions cannot be merged for independent
reasons so any presentation text in the `source_divisions` table is irrelevant
when merging sentences.

### Representing whitespace

Whitespace in presentation text is not considered significant. If the text
contains whitespace that should be considered significant, as is the case in
poetry and drama, the following Unicode characters must be used:

  1. For a line break, use `U+2028` (LINE SEPARATOR)
  2. For a paragraph break, use `U+2029` (PARAGRAPH SEPARATOR)
  3. For an indented line (in poetry, after a line break), use TODO
  4. For a caesura (in poetry, within a line), use TODO

### Rendering

The principles for rendering presentation text (as HTML) are the same for all
the relevant columns:

  1. Concatenate all relevant presentation columns, `tokens.form` and any other metadata (e.g. citations with HTML markup).
  2. Map `U+2028` (LINE SEPARATOR) to the HTML tag `<br>` and `U+2029` (PARAGRAPH SEPARATOR) to the HTML tag `<p>`.
  3. Replace any sequence of whitespace with a single space character (ASCII 13).
  4. Remove any whitespace from the beginning and end of the string.

## Splitting and merging tokens

### Effect on `foreign_ids`

When a token is split, the original value of `foreign_ids` is parenthesised and `_1` is appended to the result and used as the new value for the first token. Similarly, `_2` is appended and used as the new value for the second token. Example:

    Before split                        After split
    ------------                        -----------
    token.foreign_ids = "note=foobar"   token1.foreign_ids = "(note=foobar)_1"
    token.token_number = 10             token1.token_number = 10
                                        token2.foreign_ids = "(note=foobar)_2"
                                        token2.token_number = 11

Repeated splits will add further parentheses and suffixes:

    note=foobar
    (note=foobar)_1
    ((note=foobar)_1)_1

When two tokens are merged, the original values of `foreign_ids` are parenthesised and concatenated with `.` as separator. Example:

    Before merge                        After merge
    ------------                        -----------
    token1.foreign_ids = "note=foobar"  token.foreign_ids = "(note=foobar).(note=barfoo)"
    token1.token_number = 10            token.token_number = 10
    token2.foreign_ids = "note=barfoo"
    token2.token_number = 11

Repeated mergers will add further parentheses and concatenation symbols:

    note=foobar
    (note=foobar).(note=barfoo)
    ((note=foobar).(note=barfoo)).(note=foobaz)
