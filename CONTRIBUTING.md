# Contributing

Thank you for taking the time.

## Reporting a bug

Open an issue with your operating system, your Obsidian version, the plugin version and the steps that cause the problem. If possible, check first whether it also happens with other plugins turned off.

## Suggesting a feature

Open an issue before writing any code. The plugin is meant to stay small, so many reasonable ideas will not fit. Each new feature needs the author's approval.

## Sending a fix

1. Fork the repository and create a branch.
2. Run `npm ci`, make the change, then run `npm run lint` and `npm run build`.
3. Test it in a separate vault, not in the one you use every day.
4. Open a pull request that says what was wrong and on which system you tested it.

AI-assisted code is fine; the whole plugin was written that way. Please understand and test what you send.

## Translations

Copy `lang/en.json`, translate the values, and add the new file to `src/i18n.ts`.

## Helping to maintain the plugin

Open an issue with a link to your GitHub work and the systems you can test on. Maintainers can review and merge bug fixes. New features and releases stay with the author.
