# Repository instructions

## PBW release builds

- The current watchface version is stored in both `package.json`'s top-level
  `version` and `pebble.versionLabel` fields.
- Every PBW supplied to the user must increment the minor (second) component
  exactly once and reset the patch component to zero. For example, the build
  after `2.51.0` is `2.52.0`, followed by `2.53.0`.
- Keep `pebble.longName` synchronized as `Brolly v<version>`.
- Name the downloadable artifact `build/Brolly_v<version>.pbw`.
- Do not increment the version merely to run checks; increment it only when
  producing a new PBW for delivery.

