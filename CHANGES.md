ceylon.formatter 1.3.2

Changes from the previous version (1.3.1):

- Support for new language features:
  - The new extended module descriptor syntax,
    specifying namespace, group ID and artifact ID
    is supported.
    See ceylon/ceylon#6872.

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