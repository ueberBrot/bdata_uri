# Working on bdata_uri

This is a Blood package (`package.blood` and `.blood` files). Read `.agents/skills/blood/SKILL.md` before you change Blood code. `blood guide list` shows the topics of the built-in guide.

Before you finish, run:

```sh
blood check --all-errors
blood lint
blood test
```

A Stop hook runs the same commands when `.blood` files have uncommitted changes. Blood 0.0.26 has no formatter, so match the code around your change.

- `parse` follows the "data: URL processor" of the WHATWG Fetch standard, together with the URL, MIME Sniffing and Infra standards that it refers to. If the behavior is unclear, those standards decide. The README lists the exceptions.
- The input can be hostile. Keep the time and the memory in proportion to its length, and keep text from the URL out of the errors.
- `caps` must stay `[]`. `test_caps` has `.Fs` because two tests read the files in `wpt/`.
- Do not edit the files in `wpt/`. They are copies from `fetch/data-urls/resources/` in web-platform-tests, commit `7c79d998ff42e52de90290cb847d1b515b3b58f7`. If you update them, copy the license too and change the commit here.
- Do not commit symlinks. Blood refuses to install a package from a Git repository that contains one. That is why `CLAUDE.md` and `.claude/skills/blood/SKILL.md` are small files that point to the real ones.
- Write examples as tests in `examples/*_tests.blood`, each with its own namespace. A `main` that prints needs the `Stdio` capability, and then everyone who installs the library must grant it.
- If you change the behavior, update the doc comments and the README.
- If you change `toolchain` in `package.blood`, run `blood pkg update` and add the new checksums to `.github/blood-checksums.txt`.
- After a change in `.github/`, run `actionlint` and `zizmor .github`.
- Do not push, tag or publish without approval from the maintainer.
