# Purple Night

A dark theme for [Zed](https://zed.dev). Deep purple backgrounds, with syntax colors borrowed from Night Owl.

## Palette

Background layers go from `#0B0718` (editor) to `#110B22` (panels) and `#15102C` (popups). Foreground sits at `#E6E1F5`.

Syntax highlights:

- Keywords: `#C792EA`, italic
- Functions and methods: `#82AAFF`
- Types and enums: `#FFCB8B`
- Strings and attributes: `#ECC48D`
- Operators, tags, constructors: `#7FDBCA`
- Numbers and constants: `#F78C6C`
- Booleans and special values: `#FF5874`
- Properties and member variables: `#ADDB67`
- Comments: `#637777`, italic

Status colors (errors, warnings, git diff, terminal ANSI) follow the same palette.

## Install

Open the command palette (`cmd+shift+p`), run `zed: open extensions`, search for "Purple Night", then click Install.

To use it, open settings and set:

```json
"theme": {
  "mode": "dark",
  "dark": "Purple Night"
}
```

## Credits

Syntax palette inspired by [Night Owl](https://github.com/sdras/night-owl-vscode-theme) by Sarah Drasner.

## License

[MIT](LICENSE)
