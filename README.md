# bdata_uri

[![BloodPkg](https://bloodpkg.org/badge/ueberbrot/bdata_uri.svg)](https://bloodpkg.org/pkg/ueberbrot/bdata_uri/)

A Blood library that reads a `data:` URL into its media type and bytes, and builds one from them.

> [!WARNING]
> **Do not use `bdata_uri` in production.**
>
> It is written in [Blood](https://github.com/anomalyco/blood), a new language that is not stable yet. The API can change without notice. Nobody has reviewed the security of Blood or `bdata_uri`.

## Install

```sh
blood pkg add github:ueberBrot/bdata_uri@v0.0.2
```

You need Blood 0.0.28. The library has no dependencies and needs no capabilities. It is tested on macOS and Linux, but not on Windows.

## Example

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

pub struct Content {
    pub media_type: str
    pub params: Vec<Param>
    pub body: Vec<u8>
}

pub fn Content.param(c: Content, name: str) -> Option<view str>
pub fn Content.content_type(c: Content) -> str
```

`parse` follows the [WHATWG Fetch standard](https://fetch.spec.whatwg.org/#data-url-processor), as browsers do:

- The media type and the parameter names are in lowercase. The values keep their case.
- A missing or malformed media type becomes `text/plain;charset=US-ASCII`. If only the type is missing, as in `data:;charset=utf-8,x`, the parameters stay.
- A malformed parameter is dropped. If a name occurs twice, the first one counts.
- The first comma ends the media type, also inside quotes.
- The body is base64 only if `;base64` is the last part before the comma. Otherwise it is percent-encoded text.
- The body stays bytes. The `charset` does not change it.
- Base64 can lack its `=` padding and can contain whitespace. The base64url characters `-` and `_` fail.
- Spaces and control characters around the URL, tabs and line breaks anywhere, and the `#fragment` are ignored.

It differs from browsers in two cases:

- More than 8192 bytes between `data:` and the comma fail. This limits what an untrusted URL can cost.
- For `data:/` URLs, browsers resolve path segments such as `..` and write spaces as `%20`. With `data://`, they also parse the host and port. `parse` skips those steps. So it keeps `/x/../y` in `data:/,/x/../y`, decodes the base64 in `data:/;base64 ,aGk=`, which is text in browsers, and accepts `data://test:test/,X`, which browsers reject.

`content_type` returns the media type with its parameters, as in a `Content-Type` header. It does not check fields that you set yourself.

| `ParseError` | Cause |
|---|---|
| `NotDataUrl` | The text does not start with `data:`. |
| `MissingComma` | There is no comma before the end or the fragment. |
| `MediaTypeTooLong` | More than 8192 bytes are between `data:` and the comma. |
| `InvalidBase64 { at }` | The character at byte `at` is not base64, or the `=` padding that starts there is wrong. |
| `IncompleteBase64` | The base64 ends after the first character of a group of 4. |

The message of an error says how to fix it. It never contains text from the URL.

## Build a URL

```blood
pub fn build(media_type: str, body: [u8], params: [Param] = []) -> str fails { BuildError }
```

The body is always base64. Pass parameters separately:

```blood
bdata_uri.build("text/plain", b"hi", [bdata_uri.Param { name: "charset", value: "utf-8" }])?
```

- The type, names and values can have ASCII letters, digits and ``!$%&'*+-.^_`|~``.
- A name can occur only once. Names and values cannot be empty.
- The limit of 8192 bytes includes `;base64`.

`build` accepts types that can run scripts, such as `text/html` and `image/svg+xml`. For a URL in an HTML page, use `html.Url.from_data` from Blood's `html` package. It accepts only WebAssembly and some image, font and audio types.

## License

[ISC](LICENSE). The test data in `wpt/` comes from [web-platform-tests](https://github.com/web-platform-tests/wpt) and has the [3-Clause BSD License](wpt/LICENSE.md).
