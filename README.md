<h3 align="center">
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/logos/exports/1544x1544_circle.png" width="100" alt="Logo"/><br/>
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/misc/transparent.png" height="30" width="0px"/>
	Catppuccin for <a href="https://github.com/Ciao1019/ArcMD">ArcMD</a>
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/misc/transparent.png" height="30" width="0px"/>
</h3>

<p align="center">
	<a href="https://github.com/Panahifarah/arcmd/stargazers"><img src="https://img.shields.io/github/stars/Panahifarah/arcmd?colorA=363a4f&colorB=b7bdf8&style=for-the-badge"></a>
	<a href="https://github.com/Panahifarah/arcmd/issues"><img src="https://img.shields.io/github/issues/Panahifarah/arcmd?colorA=363a4f&colorB=f5a97f&style=for-the-badge"></a>
	<a href="https://github.com/Panahifarah/arcmd/contributors"><img src="https://img.shields.io/github/contributors/Panahifarah/arcmd?colorA=363a4f&colorB=a6da95&style=for-the-badge"></a>
</p>

<p align="center">
	<img src="assets/preview.webp"/>
</p>

## Previews

<details>
<summary>🌻 Latte</summary>
<img src="assets/latte.webp"/>
</details>
<details>
<summary>🪴 Frappé</summary>
<img src="assets/frappe.webp"/>
</details>
<details>
<summary>🌺 Macchiato</summary>
<img src="assets/macchiato.webp"/>
</details>
<details>
<summary>🌿 Mocha</summary>
<img src="assets/mocha.webp"/>
</details>

## Usage

ArcMD reads a single `style.json` from its configuration directory (next to
`prefs.json`) and reloads it while running.

1. Pick a flavor and accent from [`themes/`](themes), for example
   `themes/mocha/catppuccin-mocha-mauve.json`.
2. Save it as `style.json` in ArcMD's configuration directory:
   - Linux: `~/.config/ArcMD/style.json`
   - macOS: `~/Library/Application Support/ArcMD/style.json`
   - Windows: `%AppData%\ArcMD\style.json`
3. Set ArcMD's appearance to match the flavor: **light** for Latte, **dark**
   for Frappé, Macchiato and Mocha. Each file only themes that half.
4. In ArcMD's settings, turn on **Use the paper color from style.json**, so
   that a built-in paper preset does not take precedence over the theme.

ArcMD's settings also have a button that opens `style.json` for you.

## 🙋 FAQ

- Q: **_"Can I use Latte in light mode and Mocha in dark mode?"_**\
  A: Yes. Copy the `light` object from a Latte file into a dark flavor's file,
  so that one `style.json` holds both halves.
- Q: **_"Why does the sidebar keep its own colors?"_**\
  A: The sidebar gradient belongs to each space. Set it under
  **••• › Edit theme colors…**, for example to the flavor's `base` color.

## 🧑‍🤝‍🧑 Development

1. Edit [`arcmd.tera`](arcmd.tera).
2. Build the themes with [whiskers](https://github.com/catppuccin/whiskers):
   `whiskers arcmd.tera`

## 💝 Thanks to

- [Amir Husayn Panahifar](https://github.com/Panahifarah)

&nbsp;

<p align="center">
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/footers/gray0_ctp_on_line.svg?sanitize=true" />
</p>

<p align="center">
	Copyright &copy; 2021-present <a href="https://github.com/catppuccin" target="_blank">Catppuccin Org</a>
</p>

<p align="center">
	<a href="https://github.com/catppuccin/catppuccin/blob/main/LICENSE"><img src="https://img.shields.io/static/v1.svg?style=for-the-badge&label=License&message=MIT&logoColor=d9e0ee&colorA=363a4f&colorB=b7bdf8"/></a>
</p>
