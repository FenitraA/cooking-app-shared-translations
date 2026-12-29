# My App – Shared Translations

This repository contains the shared translation files used by the My App frontend and backend.

The translations are maintained in one central location to ensure consistent language support across the application.

## Supported Languages

| Locale | Language |
|---|---|
| `en` | English |
| `fr` | French |
| `ja` | Japanese |

## Project Structure

```text
my-app-translations/
├── messages/
│   ├── en.json
│   ├── fr.json
│   └── ja.json
├── README.md
└── LICENSE
```

## Usage

This repository is included as a Git submodule in both the frontend and backend projects.

- **Frontend:** Translation messages are loaded using `next-intl`.
- **Backend:** Translation messages are loaded from JSON files using Python.

## Adding or Updating Translations

1. Update the appropriate JSON files.
2. Ensure that all supported locales contain the same translation keys.
3. Validate the JSON syntax.
4. Commit and push the changes.
5. Update the submodule reference in the frontend and backend repositories.

## Translation Guidelines

- Keep translation keys consistent across all locales.
- Use descriptive, meaningful keys.
- Preserve placeholders such as `{user}`, `{item}`, and `{recipe}`.
- Avoid hardcoding translated messages in application code.
- Use UTF-8 encoding.
- Keep notification translations under the `PushNotifications` namespace.

## Important

This repository is the single source of truth for shared translations.

Applications should reference a specific commit of this repository rather than independently modifying their copies.
