# Saccharine

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![JetBrains Platform](https://img.shields.io/badge/platform-JetBrains%20IDEA-7c3aed.svg)](https://plugins.jetbrains.com/)
[![Version](https://img.shields.io/badge/version-1.0.0-ff62bb.svg)](resources/META-INF/plugin.xml)

Saccharine is a candy-toned theme pack for JetBrains IDEs based on the IntelliJ Platform. It combines soft pinks, violets, warm cream tones, and deep purple backgrounds into a consistent interface for the editor, tool windows, menus, popups, controls, and status areas.

Created by Pralexio and published by [TickrateFrance](https://tickrate.fr/).

## Preview

### Editor

| Saccharine | Saccharine Medium | Saccharine Light |
|------------|-------------------|------------------|
| ![Saccharine dark editor preview](resources/screenshots/IDE_Dark.png) | ![Saccharine medium editor preview](resources/screenshots/IDE_Medium.png) | ![Saccharine light editor preview](resources/screenshots/IDE_Light.png) |

### Settings

| Saccharine | Saccharine Medium | Saccharine Light |
|------------|-------------------|------------------|
| ![Saccharine dark settings preview](resources/screenshots/Settings_Dark.png) | ![Saccharine medium settings preview](resources/screenshots/Settings_Medium.png) | ![Saccharine light settings preview](resources/screenshots/Settings_Light.png) |

## Themes

- **Saccharine**: a dark purple-black theme with bright pink and violet accents.
- **Saccharine Medium**: a muted mauve variant for a softer dark experience.
- **Saccharine Light**: a warm cream variant with pink highlights and gentle contrast.

Each variant includes a matching editor color scheme and UI styling for the main IDE surfaces.

## Features

- Three coordinated theme variants.
- Matching editor color schemes.
- Styled editor, gutter, tabs, tool windows, menus, popups, notifications, buttons, inputs, lists, trees, tables, and status areas.
- Custom icon color palette aligned with the theme identity.
- MIT licensed source files.

## Installation

### JetBrains Marketplace

1. Open your JetBrains IDE.
2. Go to **Settings** or **Preferences**.
3. Open **Plugins**.
4. Search for **Saccharine** in the Marketplace tab.
5. Install the plugin and restart the IDE if requested.
6. Select the theme from **Settings** or **Preferences**, then **Appearance & Behavior**, then **Appearance**.

### Manual Installation

1. Download the latest plugin archive from the repository releases.
2. Open your JetBrains IDE.
3. Go to **Settings** or **Preferences**, then **Plugins**.
4. Open the plugin options menu and choose **Install Plugin from Disk**.
5. Select the downloaded plugin archive.
6. Restart the IDE if requested.

## REQUIREMENTS

- A JetBrains IDE based on the IntelliJ Platform.
- IDE build `252.25557` or newer.
- Supported products include IntelliJ IDEA, PhpStorm, PyCharm, WebStorm, Rider, CLion, DataGrip, RubyMine, GoLand, and other compatible JetBrains IDEs.

## Repository Structure

```text
resources/
  META-INF/
    plugin.xml
    pluginIcon.svg
  screenshots/
    IDE_Dark.png
    IDE_Light.png
    IDE_Medium.png
    Settings_Dark.png
    Settings_Light.png
    Settings_Medium.png
  theme/
    SaccharineTheme.theme.json
    SaccharineTheme.xml
    SaccharineMedium.theme.json
    SaccharineMedium.xml
    SaccharineLight.theme.json
    SaccharineLight.xml
```

## Development

This repository contains the theme resources and plugin metadata used by the IntelliJ Platform.

The main files are:

- `resources/META-INF/plugin.xml`: plugin metadata, vendor information, compatibility, and theme registrations.
- `resources/theme/*.theme.json`: UI theme definitions.
- `resources/theme/*.xml`: editor color schemes.
- `resources/META-INF/pluginIcon.svg`: plugin icon.

## Contributing

Contributions are welcome. Please keep changes focused on theme quality, readability, compatibility, and documentation.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Open a pull request with a clear description.

## Reporting Issues

Use GitHub Issues to report visual inconsistencies, unreadable colors, compatibility issues, or missing UI coverage.

Please include:

- JetBrains IDE name and version.
- Operating system.
- Theme variant.
- Screenshot of the affected area.
- Steps to reproduce the issue.

## License

Saccharine is licensed under the [MIT License](LICENSE).

## Support

- Website: [tickrate.fr](https://tickrate.fr/)
- Contact: [contact@tickrate.fr](mailto:contact@tickrate.fr)
