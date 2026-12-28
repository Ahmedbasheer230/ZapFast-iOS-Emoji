# ZapFast · iOS-style emoji for Windows

[**Download Windows x64 · Portable ZIP (61.7 MB)**](https://github.com/Ahmedbasheer230/ZapFast-iOS-Emoji/releases/download/v0.22.2-emoji.1/ZapFast-0.22.2-Apple-Emoji-Win64.zip) · [Release notes and SHA-256](https://github.com/Ahmedbasheer230/ZapFast-iOS-Emoji/releases/tag/v0.22.2-emoji.1)

The portable download includes the custom emoji artwork and is based on **ZapFast 0.22.2**. The source on `main` tracks **0.23.0**. For the ready-to-run app, choose the portable ZIP above.

Close ZapFast, extract the entire archive into a separate folder, and open `zapfast.exe`. Keep `zapfast-portable.txt` beside it. The modified executable is unsigned and has not been tested on Windows. Keep your original installation for rollback.

This fork of [ZapFast](https://github.com/crmne/zapfast) lets you bundle a compatible color emoji font at build time. The setting affects only the desktop client. WhatsApp messages remain standard Unicode text.

![Example with a custom font](Emoji-Preview.png)

The preview shows a custom Apple-style build. A clean checkout uses the included Noto Color Emoji font. The public source tree excludes the custom font and Windows binary.

## Build from source

1. Install Rust with rustup and the [platform prerequisites](https://zapfast.rocks/getting-started/).
2. Clone this repository and enter the project directory.

```sh
git clone https://github.com/Ahmedbasheer230/ZapFast-iOS-Emoji.git
cd ZapFast-iOS-Emoji
```

3. Optionally place a compatible color emoji font you have permission to use at `assets/fonts/ChatEmoji.ttf`. Use a CBDT/CBLC font covering the emoji listed by ZapFast. This path is ignored by Git. Remove it and rebuild to restore Noto.
4. Run the focused tests and build the application.

```sh
cargo test --locked --lib emoji::tests
cargo build --locked --release
```

The Windows executable is written to `target/release/zapfast.exe`. To preview the interface with sample data, run `cargo run --locked --features demo -- --demo`.

## What changed

[build.rs](build.rs) chooses the font. [src/emoji.rs](src/emoji.rs) uses the bundled renderer so the platform font cannot override it. [emoji.patch](emoji.patch) contains these source changes against [the pinned upstream commit](https://github.com/crmne/zapfast/commit/94d469c3f3da4be03a355907e8b81f9a9ac0fc44). See the [original README](README-upstream.md), [demo guide](DEMO.md) and [packaging guide](PACKAGING.md).

## Credits

ZapFast by Carmine Paolino is distributed under the [MIT license](LICENSE). See [third-party notices](THIRD-PARTY-NOTICES.md), [Noto license](assets/fonts/NotoColorEmoji-LICENSE.txt) and [emoji data license](emoji-data-LICENSE.txt). Preview artwork © Apple Inc. via [emoji-data](https://github.com/iamcal/emoji-data). The code license does not cover the artwork.

This project is unofficial and unaffiliated with the upstream maintainers, Apple, WhatsApp or Meta. Using an unofficial WhatsApp client can put your account at risk.
