# Contributing

Bug reports, translations, docs, and code are welcome. Anyone can open a pull request. `main` accepts changes through a pull request, and it needs a review from [@Smithey](https://github.com/Smithey) before it merges. This repository is the free Shotsmith app under the MIT licence.

Commits need a [Developer Certificate of Origin](https://developercertificate.org/) sign-off:

```sh
git commit -s
```

That certifies you can contribute the change under the project licence.

## What belongs here

Capture, the editor, presets, history, and the other free features in [docs/ROADMAP.md](docs/ROADMAP.md).

## Checks

```sh
cargo test --workspace
pnpm typecheck
```

## Releasing

Merging to `main` publishes a release when the version has not been released yet. The version comes from `app/src-tauri/tauri.conf.json`, and the release is tagged `v<version>`. If that tag already exists, the release workflow skips publishing.

To cut a release, open a pull request that sets the same new version in:

- `app/src-tauri/tauri.conf.json`
- `package.json`, `app/package.json` and `ui/package.json`
- `version` under `[workspace.package]` in `Cargo.toml`, then `cargo check` to update `Cargo.lock`

The workflow fails if the `package.json` versions differ from `tauri.conf.json`. After the merge it builds the macOS disk image and the Windows installers, then publishes them with `SHA256SUMS`, generated release notes and a build attestation. To test the build without releasing, run the Release workflow by hand with "Publish a release" off.

### Publishing to winget

After a release is published, the `winget` job opens a pull request against [microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs) with the new version of `Smithey.Shotsmith`, using the `x64-setup.exe` installer. The job does nothing until a `WINGET_TOKEN` repository secret exists.

The secret is a GitHub personal access token with the `public_repo` scope (classic), or a fine-grained token with write access to the fork below. It belongs to the account that owns a fork of `microsoft/winget-pkgs`; by default that is the owner of this repository, so the fork is `Smithey/winget-pkgs`.

The package has to exist in winget-pkgs before the job can update it, so the first version is submitted by hand, for example with `wingetcreate new`. Releases after that are submitted automatically. Each pull request still goes through Microsoft's validation and review before it appears in `winget`.
