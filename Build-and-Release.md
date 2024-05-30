## 1. Creating a Release Build
```sh
cargo build --release
```
This command outputs the `./target/release/obo`.

## 2. Distributing the Binary
### 2-1. Upload to GitHub Releases Page
Upload the release build binary to the GitHub Releases page to make it easy for users to download:
1. Go to the GitHub repository page.
2. Click on the `Releases` section on the right.
3. Click on `Draft a new release`.
4. Enter the version number and release notes.
5. Drag and drop the `./target/release/obo` binary into the Attach binaries section.
6. Click Publish release.