# NOTT for Alacritty

Nótt and Dagr, the dark and light variants of [NOTT theme](https://github.com/nott-theme/nott), for Alacritty.

<!-- screenshot -->

## Install

Copy `nott.toml` or `dagr.toml` beside `alacritty.toml`. Add the file to the import list under `[general]`, for example `import = ["nott.toml"]`.

## Manual install

1. Open `~/.config/alacritty/alacritty.toml` on macOS or Linux, or `%APPDATA%\alacritty\alacritty.toml` on Windows.
2. Copy both theme files into the same folder.
3. Find or add `[general]`. Set `import = ["nott.toml"]` or `import = ["dagr.toml"]`. If an import list exists, append the chosen file.
4. Remove any conflicting colour overrides and save the config.

## Contributing

Issues and pull requests are welcome. The colours come from the palette in [nott-theme/nott](https://github.com/nott-theme/nott), so a colour change starts there.

## License

[MIT](./LICENSE)
