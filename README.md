# Claude Code Marketplace

Severity1's curated collection of Claude Code plugins for enhanced development workflows.

## Installation

To add this marketplace to your Claude Code installation:

```bash
claude plugin marketplace add severity1/claude-code-marketplace
```

Or using the slash command in Claude Code:

```
/plugin marketplace add severity1/claude-code-marketplace
```

## Available Plugins

Currently, this marketplace is being set up and will soon include plugins for:

- Development workflow automation
- Code quality and security tools
- Productivity enhancements
- Testing and deployment utilities

## Installing Plugins

Once you've added the marketplace, you can browse and install plugins using:

```
/plugin install <plugin-name>@claude-code-marketplace
```

Or simply:

```
/plugin install <plugin-name>
```

## Contributing

To contribute a plugin to this marketplace:

1. Create your plugin following the [Claude Code plugin guidelines](https://docs.claude.com/en/docs/claude-code/plugins)
2. Submit a pull request with your plugin added to the `plugins/` directory
3. Update the `marketplace.json` file to include your plugin

## Plugin Structure

Each plugin should be placed in the `plugins/` directory with the following structure:

```
plugins/
└── your-plugin-name/
    ├── .claude-plugin/
    │   └── plugin.json
    ├── skills/
    ├── commands/
    └── hooks/
```

## Marketplace Manifest

The marketplace is defined in `.claude-plugin/marketplace.json`. Each plugin entry includes:

- **name**: Unique identifier for the plugin
- **description**: What the plugin does
- **version**: Semantic version number
- **author**: Plugin author information
- **source**: Path to the plugin directory
- **category**: Plugin category (development, productivity, security, learning)

## License

MIT

## Contact

For questions or support, please open an issue on this repository.
