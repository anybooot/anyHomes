# ⌂ AnyHomes
### Premium Home Management for Minecraft

<p align="center">
  <strong>A modern, configurable and performance-focused home management plugin for Minecraft servers.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Minecraft-1.21.x%2B-3C8527?style=for-the-badge&logo=minecraft&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-21%2B-orange?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Platform-Paper%20%7C%20Purpur-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Build-Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" />
</p>

---

## ✨ Overview

**AnyHomes** is a premium home management plugin designed to provide Minecraft servers with a flexible, intuitive and highly customizable teleportation system.

Built with modern server software in mind, AnyHomes combines asynchronous processing, configurable GUI menus, dynamic permissions and an extensive placeholder system.

Whether you're running a small survival server or a large Minecraft network, AnyHomes gives players and administrators complete control over home management.

## 🚀 Features

| Feature | Description |
|---|---|
| ⚡ Async Processing | Asynchronous database operations and chunk loading support. |
| 🏠 Home Management | Create, teleport to and delete personal homes. |
| 📦 Advanced GUI | Fully configurable inventory menus with pagination. |
| 🔐 Dynamic Permissions | Customizable permission nodes and home limits. |
| 🎨 Modern Color Support | MiniMessage, HEX gradients and legacy color codes. |
| 🔌 PlaceholderAPI | Support for external and internal placeholders. |
| 🛡️ Admin Tools | Manage other players' homes with administrative commands. |
| ⚙️ YAML Configuration | Customize menus, messages and plugin settings. |

## 📋 Requirements

Before installing AnyHomes, make sure your server meets the following requirements:

- **Java:** 21 or newer
- **Minecraft:** 1.21.x+
- **Server Software:** Paper or Purpur
- **LuckPerms:** Optional integration for permission-based home limits.
- **PlaceholderAPI:** Optional integration for external placeholders.

## 📥 Installation

1. Download the latest AnyHomes JAR.
2. Stop your Minecraft server.
3. Place `AnyHomes-1.0.0.jar` inside your server's `plugins/` directory.
4. Start your server.
5. Configure the generated files inside `plugins/AnyHomes/`.
6. Restart your server or use `/anyhomes reload`.

Your server is now ready to use AnyHomes!

## ⌨️ Commands & Permissions

### Player Commands

| Command | Description | Permission |
|---|---|---|
| `/home [name]` | Teleport to a saved home. | `anyhomes.home` |
| `/sethome [name]` | Create a home at your current location. | `anyhomes.sethome` |
| `/delhome <name>` | Delete a saved home. | `anyhomes.delhome` |
| `/homes` | Open the home management GUI. | `anyhomes.list` |

### Administrative Commands

| Command | Description | Permission |
|---|---|---|
| `/homes <player>:[home]` | View or teleport to another player's home. | `anyhomes.admin` |
| `/sethomes <player>:<home>` | Set a home for another player. | `anyhomes.admin` |
| `/delhomes <player>:<home>` | Delete another player's home. | `anyhomes.admin` |
| `/anyhomes reload` | Reload plugin configurations. | `anyhomes.admin` |

> **Note:** Permission nodes can be customized through the plugin configuration.

## 🎨 Advanced Formatting

AnyHomes supports multiple modern text formatting systems.

### MiniMessage

```yaml
prefix: "<gradient:#00c6ff:#7b2ffc>AnyHomes</gradient>"
```

### HEX Colors

```yaml
message: "<#00c6ff>Welcome to AnyHomes!"
```

### Legacy Formatting

```yaml
message: "&bWelcome &7to &dAnyHomes!"
```

### Raw HEX

```yaml
message: "#00c6ffWelcome to AnyHomes!"
```

## 🔗 PlaceholderAPI Integration

AnyHomes supports PlaceholderAPI placeholders throughout its menus, messages, titles and action bars.

### Built-in Placeholders

| Placeholder | Description |
|---|---|
| `<prefix>` | Plugin prefix |
| `<home>` | Home name |
| `<world>` | World name |
| `<coords>` | Home coordinates |
| `<count>` | Current number of homes |
| `<max>` | Maximum home limit |
| `<seconds>` | Cooldown or warmup duration |
| `<player>` | Target player |

### External Placeholders

Examples:

```text
%player_name%
%vault_eco_balance%
%essentials_nickname%
```

These require the corresponding PlaceholderAPI expansions and integrations.

## 📦 GUI & Customization

AnyHomes features configurable inventory menus, allowing server owners to customize the home management experience.

Menu configuration files are located in the `menus/` directory.

### Example: homes.yml

```yaml
rows: 5

home-slots:
  - 20
  - 21
  - 22
  - 23
  - 24

items:
  help:
    slot: 42
    material: COMPASS
    display-name: "<gradient:#00c6ff:#7b2ffc>Help & Commands</gradient>"
    action: OPEN_HELP
```

### GUI Capabilities

- Custom inventory layouts.
- Configurable inventory rows.
- Custom item materials.
- Custom display names and lore.
- Player head textures.
- Configurable item actions.
- Automatic home pagination.

By default, homes occupy slots 20–24. Additional homes can be accessed through pagination.

## ⚡ Performance

Performance is an important part of AnyHomes.

The plugin uses:

- HikariCP connection pooling.
- Asynchronous database processing.
- Paper asynchronous chunk loading support.
- Modern Java 21 features.

These technologies help minimize unnecessary blocking on the server's main thread.

## 🛠️ Building from Source

Want to compile AnyHomes yourself?

**Requirements:**
- Java Development Kit 21+
- Apache Maven

Clone the repository:

```bash
git clone https://github.com/anybooot/anyHomes.git
```

Enter the project directory:

```bash
cd anyHomes
```

Build the plugin:

```bash
mvn clean package
```

The compiled JAR will be generated inside:

```text
target/AnyHomes-1.0.0.jar
```

## 🌐 Links

- **GitHub Repository:** https://github.com/anybooot/anyHomes
- **Issues & Bug Reports:** https://github.com/anybooot/anyHomes/issues
- **Source Code:** https://github.com/anybooot/anyHomes

Found a bug or have a suggestion? Feel free to open an issue!

---

<p align="center">
  <strong>⌂ AnyHomes</strong>
  <br />
  <sub>Making home management better, one teleport at a time.</sub>
  <br /><br />
  Made with ❤️ for the Minecraft community.
</p>
