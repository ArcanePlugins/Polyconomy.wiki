> [!NOTE]  
> This page is accurate as of `Polyconomy v0.4.1`.

This page helps you get started with using and understanding Polyconomy.

***

# Prerequisites

> [!IMPORTANT]
> **Read the [Requirements][requirements] page before installing Polyconomy** to make sure your server will likely work with the plugin.

# Installation

- Download Polyconomy from your preferred official site e.g. Spigot / Hangar / GitHub.
- Move the downloaded plugin JAR file into your `plugins/` directory.
- Start up your server.
  - This will let Polyconomy do its first run and generate its default configs for you.

# Post-Installation

Optionally, configure Polyconomy to your desire in the `plugins/Polyconomy/` directory.

The plugin offers multiple data storage systems you can use:

| Identifier   | Name | Local/Remote? | Type |
| ------ | --- | --- | --- |
| `h2`   | H2 | local | database |
| `json` | JSON | local | flatfile |
| `yaml` | YAML | local | flatfile |

###### More options are [planned][todo] for the near future, such as MySQL / PostgreSQL remote databases.

> [!WARNING]
> Please note, you are unable to migrate data between them at this time, so please choose a 'future proof' option for your server on first setup.
>
> If you only plan on using just your single server (no network via Velocity/BungeeCord etc), the **H2** storage option is almost always the best, otherwise usually **MySQL** (if/when available) would be the best choice.

***

[requirements]: https://github.com/ArcanePlugins/Polyconomy/wiki/Requirements
[todo]: https://github.com/orgs/ArcanePlugins/projects/10