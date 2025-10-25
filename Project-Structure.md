## Directory Structure

```
pitp-bot/
├── src/
│   ├── main.rs              # Entry point, bot initialization
│   ├── types.rs             # Shared type definitions
│   ├── config.rs            # Configuration constants
│   ├── logging.rs           # Logging utilities
│   └── commands/
│       ├── mod.rs           # Command coordinator
│       ├── general.rs       # General commands (ping, info)
│       └── utility.rs       # Utility commands (help)
├── Cargo.toml               # Rust dependencies
├── Cargo.lock               # Locked dependency versions
├── .env                     # Environment variables (not in git)
├── .env.example             # Template for .env
├── Dockerfile               # Docker container definition
├── docker-compose.yml       # Docker Compose configuration
├── README.md                # Project overview
└── .github/
    └── workflows/
        └── deploy.yml       # CI/CD automation
```

## File Responsibilities

### Core Files

#### `src/main.rs`
**Purpose**: Bot entry point and initialization

**Responsibilities**:
- Load environment variables
- Set up Poise framework
- Configure error handling
- Register commands
- Start the bot

#### `src/types.rs`
**Purpose**: Shared type definitions

**Contains**:
```rust
pub struct Data {}  // Bot state
pub type Error = Box<dyn std::error::Error + Send + Sync>;
pub type Context<'a> = poise::Context<'a, Data, Error>;
```

#### `src/config.rs`
**Purpose**: Configuration constants

**Contains**:
- Server ID (`GUILD_ID`)
- Channel IDs (`ACTION_LOG_CHANNEL_ID`, `EVENT_LOG_CHANNEL_ID`, `ERROR_LOG_CHANNEL_ID`)
- Other configuration values

#### `src/logging.rs`
**Purpose**: Centralized logging functions

**Functions**:
- `log_action()` - Log bot actions
- `log_event()` - Log events
- `log_error()` - Log errors

### Command Files

#### `src/commands/mod.rs`
**Purpose**: Command coordinator

**Responsibilities**:
- Import all command modules
- Export command functions
- Provide `get_commands()` to register all commands

**Example**:
```rust
mod general;
mod utility;

pub use general::*;
pub use utility::*;

pub fn get_commands() -> Vec<poise::Command<Data, Error>> {
    vec![
        ping(),
        info(),
        help(),
    ]
}
```

#### `src/commands/general.rs`
**Purpose**: Basic bot commands

**Contains**:
- `ping()` - Latency check
- `info()` - Bot information

**Pattern**: Commands that every bot should have

#### `src/commands/utility.rs`
**Purpose**: Utility commands

**Contains**:
- `help()` - List commands

**Pattern**: User-facing helper commands

## Command Organization Guidelines

### When to Create a New File

Create a new command file when you have:
- **3+ related commands** (e.g., moderation: kick, ban, mute)
- **Different permission levels** (admin commands separate from user commands)
- **Different domains** (music commands, game commands, etc.)

### Possible Categories

| Category | File | Example Commands |
|----------|------|------------------|
| General | `general.rs` | ping, info, about |
| Utility | `utility.rs` | help, stats, server |
| Moderation | `moderation.rs` | kick, ban, mute, warn |
| Fun | `fun.rs` | 8ball, roll, meme |
| Music | `music.rs` | play, skip, queue |
| Games | `games.rs` | trivia, hangman |
| Admin | `admin.rs` | config, reload |

## Adding New Command Categories

### Example: Adding Moderation Commands

**1. Create `src/commands/moderation.rs`:**

```rust
use crate::{
    logging::log_action,
    types::{Context, Error},
};

/// Kick a user from the server
#[poise::command(slash_command)]
pub async fn kick(
    ctx: Context<'_>,
    #[description = "User to kick"] user: serenity::User,
) -> Result<(), Error> {
    // ... Implementation
    log_action(&ctx, "Kick", &format!("User kicked: {}", user.tag())).await?;
    Ok(())
}

/// Ban a user from the server
#[poise::command(slash_command)]
pub async fn ban(
    ctx: Context<'_>,
    #[description = "User to ban"] user: serenity::User,
) -> Result<(), Error> {
    // ... Implementation
    log_action(&ctx, "Ban", &format!("User banned: {}", user.tag())).await?;
    Ok(())
}
```

**2. Update `src/commands/mod.rs`:**

```rust
mod general;
mod utility;
mod moderation;  // Add this

pub use general::*;
pub use utility::*;
pub use moderation::*;  // And this

pub fn get_commands() -> Vec<poise::Command<Data, Error>> {
    vec![
        // General
        ping(),
        info(),
        
        // Utility
        help(),
        
        // Moderation
        kick(),
        ban(),
    ]
}
```

## Design Principles

### 1. Separation of Concerns
Each file has a single, clear purpose.

### 2. Minimal main.rs
Entry point stays clean and focused on setup.

### 3. Easy to Navigate
Related code is grouped together.

### 4. Scalable
Easy to add new commands without cluttering existing files.

### 5. Reusable
Shared utilities (logging, types) available everywhere.

## Next Steps

- **[Add commands](Adding-Commands)** - Create new functionality
- **[Manage bot state](Bot-State)** - Store persistent data
- **[Best practices](Best-Practices)** - Code organisation tips