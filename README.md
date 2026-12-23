# Simple Code File Viewer

View and edit code files inside [Obsidian](https://obsidian.md), and choose exactly which file extensions appear in the file explorer.

Obsidian hides files it does not recognise, unless you turn on **Detect all file extensions**, which shows everything. With this plugin you list only the extensions you want, for example `py, sh, yaml`. Those files appear in the file explorer and open in a code editor with syntax highlighting. Everything else stays hidden.

![Code files listed in the file explorer](https://raw.githubusercontent.com/Protonotarios/simple-code-file-viewer/HEAD/docs/images/explorer.png)

![A Python script open in the editor](https://raw.githubusercontent.com/Protonotarios/simple-code-file-viewer/HEAD/docs/images/editor.png)

The plugin does not run code. It makes no network requests and collects no data.

## Quick start

1. Install and enable the plugin.
2. Open **Settings → Simple Code File Viewer** and list your extensions, separated by commas. The default is `py, sh`.
3. Restart Obsidian.
4. Click a file in the file explorer. Changes are saved automatically, as with notes.

![Plugin settings](https://raw.githubusercontent.com/Protonotarios/simple-code-file-viewer/HEAD/docs/images/settings.png)

### Extensions

- **Enabled extensions:** the ones you want to see, e.g. `py, sh, yaml`.
- **Use all supported extensions:** turns everything on. A second field then lets you exclude some.
- **Custom extension mappings:** gives any other extension the highlighting of a supported language, e.g. `gan=xml, desktop=properties`. The extension on the left is enabled automatically.

Changes to extensions need a restart of Obsidian. If Obsidian or another plugin already handles an extension, it is skipped.

### Editor options

These apply immediately.

| Option | Default |
|---|---|
| Full width | on |
| Line numbers | on |
| Line wrapping | on |
| Font size offset (px) | 0 |

The settings are available in English and Greek, following Obsidian's language.

<details>
<summary><strong>Supported languages and extensions</strong></summary>

Use the name in the first column on the right-hand side of a custom mapping.

| Name | Extensions |
|---|---|
| `python` | `.py` `.pyw` |
| `shell` | `.sh` `.bash` `.zsh` `.fish` |
| `json` | `.json` `.jsonc` |
| `yaml` | `.yaml` `.yml` |
| `toml` | `.toml` |
| `properties` | `.conf` `.cfg` `.ini` `.env` |
| `nginx` | `.nginx` |
| `dockerfile` | `.dockerfile` |
| `sql` | `.sql` |
| `cypher` | `.cypher` |
| `sparql` | `.sparql` |
| `xquery` | `.xq` |
| `javascript` | `.js` `.mjs` `.cjs` |
| `css` | `.css` |
| `scss` | `.scss` |
| `sass` | `.sass` |
| `less` | `.less` |
| `stylus` | `.styl` |
| `rust` | `.rs` |
| `go` | `.go` |
| `d` | `.d` |
| `ruby` | `.rb` |
| `perl` | `.pl` `.pm` |
| `lua` | `.lua` |
| `tcl` | `.tcl` |
| `r` | `.r` |
| `haskell` | `.hs` `.lhs` |
| `elm` | `.elm` |
| `ocaml` | `.ml` `.mli` |
| `fsharp` | `.fs` `.fsx` |
| `clojure` | `.clj` `.cljs` |
| `scheme` | `.scm` `.ss` |
| `commonlisp` | `.lisp` `.cl` |
| `swift` | `.swift` |
| `groovy` | `.groovy` |
| `kotlin` | `.kt` |
| `powershell` | `.ps1` `.psm1` |
| `vb` | `.vb` |
| `vbscript` | `.vbs` |
| `xml` | `.xml` `.svg` `.xsl` `.xslt` |
| `diff` | `.diff` `.patch` |
| `latex` | `.tex` `.sty` `.cls` |
| `textile` | `.textile` `.rst` |
| `vhdl` | `.vhd` `.vhdl` |
| `verilog` | `.v` `.sv` |
| `gas` | `.asm` `.s` |
| `z80` | `.z80` |
| `julia` | `.jl` |
| `octave` | `.m` |
| `fortran` | `.f` `.f90` `.f95` |
| `cmake` | `.cmake` |
| `crystal` | `.cr` |
| `erlang` | `.erl` `.hrl` |
| `gherkin` | `.feature` |
| `pug` | `.pug` `.jade` |
| `puppet` | `.pp` |
| `coffeescript` | `.coffee` |
| `haxe` | `.haxe` |
| `jinja2` | `.jinja2` |
| `mathematica` | `.mathematica` |
| `apl` | `.apl` |
| `cobol` | `.cobol` |
| `pascal` | `.pascal` |
| `smalltalk` | `.smalltalk` |
| `brainfuck` | `.brainfuck` |
| `txt` | `.txt` |
| `log` | `.log` |

</details>

## Installation

**From Obsidian:** search for *Simple Code File Viewer* in **Settings → Community plugins → Browse**.

**Manually:** download `main.js`, `manifest.json` and `styles.css` from the [latest release](https://github.com/Protonotarios/simple-code-file-viewer/releases/latest) and put them in `<vault>/.obsidian/plugins/simple-code-file-viewer/`. Then restart Obsidian and enable the plugin.

## Why it exists

If you use Obsidian together with an AI assistant, you have probably ended up with a computer full of small scripts. I have, especially on Linux. The most practical place I found for them is the vault itself, next to the notes that explain what each one does. There I can see them all together, read their manuals and make small changes. All that was missing was a way to show those files without showing everything else. I made this plugin for my own vault, and I am sharing it because I suspect others have the same need.

## How it was made

All of the code was written by [Claude](https://claude.ai), Anthropic's AI model. I did not write any of it myself. I wrote the specifications, made the design decisions and tested the result in daily use. I would rather say this plainly, so that you can decide for yourself whether to use it. The source is here for anyone who wants to review it.

## Maintenance and contributions

I use the plugin every day on Linux, and it does what I need. It is a small project that I look after in my spare time, so here is what you can expect:

- **Bug reports are welcome.** Please open an issue, even for something small. I read them all and answer when I can.
- **Problems that are serious, or that affect my own use, come first.** I don't plan to add many new features.
- **Windows and macOS:** I don't use them, so I can't test or fix problems there on my own. Help is especially welcome.

I would be glad to share the work with one or two people, mainly for Windows and macOS, but for Linux too. If you are interested, open an issue and point me to your work on GitHub. Because the plugin has access to people's vaults, I give write access only to people with an established record in open source.

I keep the final say on what goes into the project, so that it stays small and true to its purpose. In practice this is about new features: please open an issue before you start on one. Bug fixes are much simpler, above all for the systems I can't test. And if you would like to take the idea somewhere else, the licence lets you fork it freely.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the practical details.

## License

[MIT](LICENSE)
