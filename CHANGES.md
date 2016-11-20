ceylon.formatter 1.3.1

Changes from the previous version (1.3.0):

- Support for new language features:
  - Nested imports are now supported.
    See #129.

- Other changes:
  - A new option, `--pipe`, has been added.
    In pipe mode, the formatter reads from standard input
    until end of file and then writes the formatted code
    to standard output. `--pipe` may be combined with other
    file specifications e. g. `ceylon format foo.ceylon --pipe`,
    which will format that file and then standard input.
    The old behavior of implicit pipe mode if there are no
    file specifications given is still supported, but deprecated;
    the current plan is to make it emit a warning to standard error
    in the next minor release, and to completely remove it
    in the next major release. Please explicitly specify `--pipe` instead.
  - `/dev/stdin` and `/dev/stdout` are now supported as file names.
    This is actually a side effect of the above feature,
    but is also declared a feature of its own
    and intended to remain supported for a while.
    Note that `/dev/stdin` may only be used once.
