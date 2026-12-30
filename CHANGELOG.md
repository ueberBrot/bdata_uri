# bdata_uri

## 0.0.2

### Patch Changes

- Refuse a long parameter in `build` before copying it. A value of 1 MB allocated 2 MB before it failed. If a parameter is too long and also has another error, `build` now fails with `MediaTypeTooLong`.

## 0.0.1

### Patch Changes

- The first release.

  - `parse` reads a `data:` URL into its media type, parameters and bytes, as browsers do.
  - `build` makes a base64 `data:` URL from a media type, parameters and bytes.
