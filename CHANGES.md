ceylon.formatter 1.3.2

Changes from the previous version (1.3.1):

- Code style changes:
  - While the formatter usually forces each statement
    of a body or block to have its own line,
    it sometimes permits single-statement blocks to be
    collapsed into a single line with their braces.
    This has been restricted, and most kinds of blocks
    are no longer eligible for this. In some cases, like
    functions and getters, the arrow form should be used
    instead; other cases simply should not be compressed
    that much, and should span several lines,
    as the formatter will now enforce.
    See #130.
  - A new boolean option (flag),
    `indentComprehensionClauses`,
    has been added (default: true).
    It controls whether comprehension clauses are indented
    by one level each (forming a cascade),
    or not (resembling SQL).
    See #134.

- Support for new language features:
  - The new extended module descriptor syntax,
    specifying namespace, group ID and artifact ID
    is supported.
    See ceylon/ceylon#6872.
  - Interpolated assertion messages are supported.
    (This required no changes in the formatter itself,
    but previous versions of the formatter do not support this
    since they import an older version of the parser.)

- Other changes:
  - The CLI now warns about implicit pipe mode
    (no file specifications and no `--pipe`).
    If you want to use pipe mode, please specify the `--pipe` flag.
    Implicit pipe mode will be removed in the next major release.
  - The CLI attempts to copy ownership information
    when formatting to new files and directories.
  - The CLI now uses the encoding declared in the Ceylon configuration
    to read and write files.
    See #133.