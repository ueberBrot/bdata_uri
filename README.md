# bdata_uri

A Blood library that reads a `data:` URL into its media type and bytes. It can also build a URL from a media type and bytes.

## Install

```sh
blood pkg add github:ueberBrot/bdata_uri@v0.1.0
```

The library needs no capabilities and has no dependencies. It is tested with Blood 0.0.26 on macOS and Linux. Windows is untested.

## Example

This is [`examples/basic_tests.blood`](examples/basic_tests.blood).

```blood
namespace examples.basic

test "read a data URL" {
    let content = bdata_uri.parse("data:text/plain;charset=utf-8;base64,SGVsbG8=")?
    assert content.media_type == "text/plain"
    assert content.param("charset") == .Some("utf-8")
    assert content.body == b"Hello"
}

test "build a data URL" {
    assert bdata_uri.build("application/json", b"{}")? == "data:application/json;base64,e30="
}
```

## Read a URL

```blood
pub fn parse(url: str) -> Content fails { ParseError }
pub fn Content.param(c: Content, name: str) -> Option<view str>
pub fn Content.content_type(c: Content) -> str
```

`Content` has the fields `media_type`, `params` and `body`. `content_type` returns the media type with its parameters, as in a `Content-Type` header.

`parse` follows the [data: URL processor](https://fetch.spec.whatwg.org/#data-url-processor) of the WHATWG Fetch standard, as browsers do:

- `media_type` and the parameter names are in lowercase. The values keep their case and lose their quotes.
- Characters that a URL parser escapes are escaped in the media type and the parameters. For example, `é` becomes `%C3%A9` in a value.
- A missing or malformed media type becomes `text/plain` with `charset=US-ASCII`. If only the type is missing, as in `data:;charset=utf-8,x`, it becomes `text/plain` and the parameters stay.
- A malformed parameter is dropped. If a name occurs twice, the first one counts.
- The first comma ends the media type, also inside quotes. In `data:video/mp4;codecs="avc1, mp4a",x` the body starts with ` mp4a`.
- The body is base64 only if `;base64` is the last part before the comma. Otherwise it is percent-encoded text.
- `body` contains bytes, and it can be empty. The library never converts it to another text encoding.
- A `%` without two hex digits stays in the body. A `+` stays a `+`.
- Base64 can lack its `=` padding and can contain whitespace. The base64url characters `-` and `_` fail.
- Spaces and control characters around the URL are ignored. So are tabs and line breaks anywhere in it, and the fragment (`#` and what follows).

`parse` differs from the standard in two cases:

- A URL with more than 8192 bytes between `data:` and the comma fails. This limits what an untrusted URL can cost.
- A URL that starts with `data:/` has no valid media type. A browser reads the rest as a host or a path, so it can refuse the URL, escape spaces or remove parts such as `a/../`. `parse` treats it like any other malformed media type.

RFC 2397 has other rules. For example, it allows percent escapes in parameter values. `parse` leaves them as they are, so `x=%2C` has the value `%2C`.

### Errors

| `ParseError` | Cause |
|---|---|
| `NotDataUrl` | The text does not start with `data:`. |
| `MissingComma` | No comma comes before the end or the fragment. |
| `MediaTypeTooLong` | More than 8192 bytes are between `data:` and the comma. |
| `InvalidBase64 { at }` | At the byte offset `at` in the URL is a character that is not base64, or the first `=` of wrong padding. For an escape, it is the place of the `%`. |
| `IncompleteBase64` | The base64 ends after the first character of a group of 4. |

`"$e"` is a message that says what is wrong and what is allowed. It never contains text from the URL. The memory that `parse` uses is at most about twice the length of the URL, plus a fixed amount.

## Build a URL

```blood
pub fn build(media_type: str, body: [u8], params: [Param] = []) -> str fails { BuildError }
```

Pass parameters separately, for example `[bdata_uri.Param { name: "charset", value: "utf-8" }]`. The body is always written as base64.

- The media type, names and values can contain ASCII letters, digits and ``!$%&'*+-.^_`|~``. Other characters fail, because browsers do not decode escapes in this part of the URL. `build` does not write quotes, so it refuses some values that `parse` can read.
- An empty name or value fails too, and so does a name that occurs twice.
- The limit of 8192 bytes applies here too. It includes `;base64`.
- `BuildError` is `InvalidMediaType`, `InvalidParamName { index }`, `InvalidParamValue { index }`, `DuplicateParam { index }` or `MediaTypeTooLong`. `index` is the place in `params`.

If the URL goes into an HTML page, consider `html.Url.from_data` from the official `html` package. It accepts only some image, font and audio types and WebAssembly, without parameters. `build` accepts every type, also those that can run scripts, such as `text/html` and `image/svg+xml`.

## License

[ISC](LICENSE). The test data in `wpt/` comes from [web-platform-tests](https://github.com/web-platform-tests/wpt) and has the [3-Clause BSD License](wpt/LICENSE.md).
