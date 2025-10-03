# Overview

This is a Discord bot for the Albion Online game that provides item price tracking, virtual banking system, and guild management features. The bot allows users to search for item prices across different in-game cities, manage virtual currency balances, and post regear requests. It supports multiple languages with localized translations and custom font rendering for different character sets.

**Current Version**: 9.0.0 - v15 Button-Based Role Selection (October 2025)
- ✅ 18 slash commands fully operational
- ✅ Multilingual support (9 core languages)
- ✅ Real-time price tracking from Albion Online
- ✅ Virtual banking system with transaction logs
- ✅ Auto-configuration for new Discord servers
- ✅ **NEW v15**: Button-based role selection (replaces emoji reactions)
- ✅ **NEW v15**: Click buttons to add/remove roles (max 2 roles)
- ✅ **NEW v15**: Persistent views with custom_id (work after bot restart)
- ✅ **NEW v15**: Fully translated command descriptions in /how-to-use (all 18 commands)
- ✅ **NEW v15**: Ephemeral button responses (private to user)
- ✅ Uses existing server roles (DPS, Healer, Tank, Support, BM, Bomb)
- ✅ Auto-generated multilingual documentation
- ✅ Simplified /regear-pay with yes/no deposit question
- ✅ Comprehensive error handling with console debugging
- ✅ Intelligent autocomplete for item names with fuzzy matching
- ✅ Enhanced item suggestions (up to 5 similar items)
- ✅ Improved fine system with threaded notifications
- ✅ CTA filtering by date and time
- ✅ Robust translation system with fallback handling
- ✅ Token environment variable: `DISCORD_BOT_TOKEN`

# User Preferences

Preferred communication style: Simple, everyday language.

# Recent Changes (v15 - 9.0.0)

## New Features v15
- **Button-Based Role Selection (BREAKING CHANGE)**: System migrated from emoji reactions to Discord UI buttons for role assignment
- **Add/Remove with Buttons**: Users click buttons to add roles, click again to remove. No more reaction-based system
- **Persistent Views**: Uses `custom_id` for button persistence - views work even after bot restart
- **Ephemeral Responses**: All button responses are private (ephemeral=True) for better UX
- **Fully Translated Command Descriptions**: All 18 command descriptions in /how-to-use now appear in selected language
- **21 New Translation Keys**: 18 cmd_*_desc keys + 3 button system keys across all 9 languages
- **RoleSelectionView Class**: New discord.ui.View with timeout=None for persistent button interactions
- **Auto-Setup Updated**: Auto-creation and /setup-roles both deploy button-based system
- **Reaction Handlers Removed**: on_raw_reaction_add and on_raw_reaction_remove completely removed

## Previous Version (v14 - 8.0.0)
- Role Selection Uses Existing Roles: System uses existing server roles instead of creating new ones
- Fully Translated Documentation: /how-to-use field names appear in the selected language
- 5 New Translation Keys: Added to all 9 languages for documentation field localization

## Previous Version (v13 - 7.0.0)

### Features v13
- **Role Selection System (/setup-roles)**: Creates #🎭select-your-role channel with emoji reactions for game roles. Users can select max 2 roles. Prevents role removal via reaction (requires ticket/admin).
- **Auto-Documentation (/how-to-use)**: Generates comprehensive multilingual documentation for all 18 commands. Creates/updates #📖how-to-use channel with explanations in selected language.
- **Persistent Role Selection**: Message ID and channel ID saved to `role_selection_data.json` and loaded on bot startup. Reactions work after bot restarts.
- **6 New Translations**: Added for all 9 languages (role selection errors, documentation prompts)

## Previous Version (v12 - 5.0.0)

### Enhanced Features v12
- **Better Item Suggestions**: Increased from 3 to 5 suggestions when items not found, using improved fuzzy matching
- **Command Renamed**: `/money-reset` → `/balance-reset` for consistency with other balance commands
- **Improved Fine System**: "Multado" role notifications now appear inside the fine thread instead of main channel
- **Permission System Verified**: `/regear-post` role checks working correctly
- **All Translations Updated**: All 9 languages updated for command rename

## Previous Version (v10 - 3.0.0)

### New Features v10
- **Redesigned /regear-pay**: Complete workflow redesign - asks payment type FIRST (Fully Paid/Partially Paid/Denied), then collects items via modal, with optional balance deposit
- **Intelligent Autocomplete**: Item name autocomplete in /build-price and /regear-pay with fuzzy matching across all 9 languages
- **Smart Suggestions**: When items not found, bot suggests up to 3 similar items based on fuzzy matching
- **CTA Date/Time Filtering**: /cta-close now accepts optional date and time parameters to filter specific CTAs
- **Enhanced Translations**: Robust fallback system to EN-US when translations missing, proper UTF-8 handling for all character sets

### Technical Improvements v10
- **Autocomplete Cache**: Pre-built language-specific caches at startup for instant responses
- **Modular Architecture**: Separated UI components (Views/Modals) from business logic
- **State Management**: Views maintain context across user interactions
- **Regex Parsing**: Robust parsing of CTA thread names for date/time filtering
- **Performance**: O(1) lookup for item names, normalized text caching

# System Architecture

## Bot Framework
- **Technology**: Discord.py with slash commands (app_commands)
- **Language**: Python 3.x
- **Rationale**: Discord.py provides robust integration with Discord's API and supports modern slash commands for better user experience
- **Key Features**: 
  - Async/await pattern for non-blocking operations
  - Thread pool executor for CPU-intensive image generation tasks

## Data Storage
- **Solution**: File-based JSON storage
- **Files**:
  - `bank_data.json`: Stores per-guild virtual banking information (user balances, log channel IDs)
  - `languages.json`: Stores user/server language preferences
  - `items.json`: Cached game item data with localized names
  - `translations.json`: Bot UI translations for multiple languages
- **Rationale**: Lightweight solution suitable for bot scale without need for database infrastructure
- **Structure**: Guild-based data isolation with global fallback settings

## Localization System
- **Supported Languages**: 15+ languages including EN-US, DE-DE, FR-FR, RU-RU, PL-PL, ES-ES, PT-BR, IT-IT, ZH-CN, ZH-TW, KO-KR, JA-JP, ID-ID, TR-TR, AR-SA
- **Font Strategy**: Dynamic font loading based on language requirements
  - Noto Sans family for Asian languages (Japanese, Korean, Chinese variants)
  - Noto Sans Arabic for right-to-left text
  - Fallback system for unsupported glyphs
- **Translation Loading**: JSON-based translation files loaded at startup
- **Design Decision**: Separate font files per language family to support proper character rendering across all scripts

## Image Generation
- **Technology**: Pillow (PIL) for dynamic image creation
- **Use Case**: Generating price comparison tables and item information cards
- **Processing**: Offloaded to ThreadPoolExecutor to prevent blocking async event loop
- **Features**: Custom font rendering, multi-language text support, quality indicators

## Search and Matching
- **Algorithm**: difflib-based fuzzy string matching
- **Purpose**: Allows users to find items even with typos or partial names
- **Normalization**: Unicode normalization for better matching across different character encodings

## Banking System
- **Architecture**: Virtual currency system per Discord guild
- **Features**:
  - User balance tracking
  - Add/remove money operations
  - Leaderboard generation
  - Transaction logging to designated channels
- **Access Control**: Permission-based command execution
- **Data Model**: Hierarchical structure with guild-level isolation

# External Dependencies

## Game Data API
- **Source**: GitHub repository (ao-data/ao-bin-dumps)
- **Endpoint**: `https://raw.githubusercontent.com/ao-data/ao-bin-dumps/refs/heads/master/formatted/items.json`
- **Purpose**: Fetch up-to-date Albion Online item database with localized names and descriptions
- **Update Strategy**: Downloaded and cached at bot startup or on-demand

## Discord API
- **Integration**: Discord.py library
- **Authentication**: Bot token via environment variable `DISCORD_BOT_TOKEN`
- **Features Used**:
  - Slash commands (app_commands)
  - Message embeds
  - Channel/thread management
  - Role-based permissions

## Third-Party Services
- **Price API**: References to Albion Online price checking across cities (Bridgewatch, Thetford, Lymhurst, Fort Sterling, Martlock, Brecilien)
- **HTTP Client**: aiohttp for asynchronous HTTP requests

## Python Libraries
- **Core**: discord.py, aiohttp, Pillow
- **Utilities**: difflib (fuzzy matching), unicodedata (text normalization), asyncio (concurrency)
- **Font Assets**: Noto Sans font family files for international character support