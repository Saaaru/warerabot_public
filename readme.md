# 🤖 WarEra Bot - Advanced Discord Bot for WarEra

## ✨ Key Features

### ⚔️ Strategic Intelligence
*   **Battle Analysis**: Monitoring of fronts, RWs, and automatic conflict notifications.
*   **Region Management**: Analysis of resources, buildings, and resistance states (`/rw`, `/searchr`).
*   **Critical Nodes**: Graph algorithms to identify strategic connection regions (`/nexus`).
*   **Military Units**: Complete details of MUs, rankings, and infrastructure (`/muinfo`).

### 💰 Economy & Market
*   **Live Prices**: Tracking item prices with historical trends (`/price`).
*   **Offer Analysis**: Visualization of the best "spreads" and market orders (`/marketorders`).
*   **Profit Calculator**: Optimization of production cycles to maximize return on investment (`/profit`).
*   **Specialized Search**: Locating countries with specific production specialization.

### 👥 User Analysis
*   **Detailed Profiles**: Combat statistics, economy, and skill accumulation (`/userinfo`, `/userinfoskill`).
*   **Talent Search**: Mass filtering of players by country, level, and activity (`/searchu`).
*   **Development Monitoring**: Live data on country and continent growth (`/development`).

---

## 🔧 Technologies and Tools

The project is built on a modern stack focused on speed and data handling:

| Technology | Purpose |
| :--- | :--- |
| **Python 3.11+** | Core system language. |
| **Discord.py** | Asynchronous framework for interaction with the Discord API. |
| **Pandas** | Processing and export of large volumes of financial data. |
| **NetworkX** | Analysis of map topology and strategic routes. |
| **Requests / tRPC** | Efficient communication with internal WarEra services. |
| **Dotenv** | Secure management of secrets and environment configuration. |

---

## 📁 Project Structure

```text
warera_bot/
├── bot.py             # Main orchestrator and Cog loading
├── config.py          # Global configuration and constant management
├── cogs/              # Independent command modules
│   ├── admin/         # Technical control and synchronization
│   ├── background/    # Scheduled tasks and automatic alerts
│   ├── data_export/   # Report generation (CSV/Excel)
│   ├── info/          # Intelligence and strategy commands
│   ├── market/        # Market and economy tools
│   └── user/          # Player management and analysis
├── utils/             # Helpers, formatters, and API clients
└── data/              # Static storage (emojis, JSON caches)
```

---

## 🚀 Installation and Deployment

1. **Clone Repository**:
   ```bash
   git clone https://github.com/Saaaru/warera_bot.git
   cd warera_bot
   ```

2. **Virtual Environment and Install Dependencies**:
   ```bash
   python -m venv venv
   source venv/bin/scripts/activate  # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Environment Variables**:
   Create a `.env` file based on the necessary configuration:
   ```env
   DISCORD_BOT_TOKEN=your_token_here
   BOT_OWNER_ID=your_discord_id
   ```

4. **Execution**:
   ```bash
   python bot.py
   ```

---

## 📝 Command Reference

### ℹ️ Strategy and Information (/info)
| Command | Parameters | Description |
| :--- | :--- | :--- |
| `/battles` | `[country]` | Shows active battles filtered by country. |
| `/info` | `[country]` | Strategic summary (allies, enemies, resources). |
| `/muinfo` | `[name_or_id]` | Details of Military Units and infrastructure. |
| `/nexus` | `[country]` | Critical nodes and strategic connectivity. |
| `/rw` | `[country]` | Conquered regions and building levels. |
| `/searchr` | `[resource]` | Searches for regions with specific resource deposits. |
| `/topbonusproduccion`| - | Country ranking by production bonus (SR). |
| `/alerts enable` | `[channel]` | Enables battle alerts in a channel (Admin). |
| `/alerts disable`| - | Disables the alert system (Admin). |
| `/alerts status` | - | Checks the status of alerts on the server. |
| `/monitor set` | `[link] [time] [channel]` | Live monitoring of a battle (pin message). |
| `/monitor unset` | `[link]` | Stops monitoring a specific battle. |
| `/help` | - | Shows the interactive command list. |

### 💰 Market and Economy (/market)
| Command | Parameters | Description |
| :--- | :--- | :--- |
| `/price` | `[item]` | Current prices and variation over the last few hours. |
| `/marketorders` | `[item]` | Analysis of the best buy/sell offers. |
| `/company` | `[username]` | Detailed summary of a user's companies. |
| `/profit` | - | Interactive profitability calculator. |
| `/specializedsearch`| `[item]` | Finds countries by their productive specialty. |

### 👥 Users and Analysis (/user)
| Command | Parameters | Description |
| :--- | :--- | :--- |
| `/userinfo` | `[username]` | General profile, medals, and rankings. |
| `/userinfoskill`| `[username]` | Breakdown of combat and economy skills. |
| `/development` | `[location]` | Development data of countries or continents. |
| `/builds` | `[country]` | Analysis of citizen statistics (builds). |
| `/searchu` | `[country]` | Search for users grouped by level. |
| `/setalert` | `[resource]` | Personal alert for resource replenishment. |

### ⚙️ Administration and Owner (/admin)
| Command | Parameters | Description |
| :--- | :--- | :--- |
| `/gettransactions` | - | Exports transactions (User/MU/Country) to Excel/CSV. |
| `/sync` | - | Syncs the command tree with Discord. |
| `/globalmsg` | `[msg] [title]` | Sends announcement to all servers (Owner). |
| `/testchannel` | `[id]` | Channel read test by ID. |
| `/testperm` | - | Technical verification of Owner permissions. |

---

## 🎨 Visual Customization
The bot uses a dynamic emoji system defined in `data/emojis.json`. The system prioritizes custom emojis if it has access to the source servers, guaranteeing a premium and visually intuitive interface.

---

## 📄 License
Distributed under the **MIT** License. See `LICENSE` for more information.

---
> *This project is an independent tool and has no official affiliation with WarEra.*
