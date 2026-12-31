<div align="center">

<img src=".github/media/RepoBanner.png" alt="WinClient repository banner" />

# WinClient
A Minecraft launcher fork maintained by Win Studios.

WinClient is an open-source Minecraft client and launcher built from the OneClient codebase. It brings instance management, mod browsing, and launcher tools together in one desktop application.

**Branding and development:** Win Studios · winrkiddo

</div>

## Project status

WinClient is an independent rebrand and fork of the upstream OneClient project. This repository preserves the upstream GPL-3.0 license and required third-party notices. Original contributors and dependencies remain credited in their respective files.

## Building

The project targets **Rust 1.97** or later. Install Rust with [rustup](https://rustup.rs/).

```sh
# Run the app
cargo run -p oneclient_app

# Build a release binary
cargo build -p oneclient_app --release
```

## Packaging

Installers are produced with [cargo-packager](https://github.com/crabnebula-dev/cargo-packager).

```sh
cargo install cargo-packager --locked
cargo build --release -p oneclient_app
cargo packager --release -p oneclient_app --formats <targets>
```

## Contributing

Contributions to WinClient should be made through this repository's branches and pull requests. Please retain the existing license headers, attribution, and third-party notices when modifying upstream-derived code.

## License

WinClient is distributed under the GNU General Public License, version 3.0 only (GPL-3.0-only). See [LICENSE](LICENSE) for the full license text.
