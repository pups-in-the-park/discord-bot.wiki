Learn how to add new commands to the PITP bot.

## Quick Start: Simple Command

### 1. Choose a File

Add to existing file (`src/commands/general.rs`) or create new category.

### 2. Write the Command

```rust
/// Echo a message back
#[poise::command(slash_command)]
pub async fn echo(
    ctx: Context<'_>,
    #[description = "Message to echo"] message: String,
) -> Result<(), Error> {
    ctx.say(&message).await?;
    
    log_action(
        &ctx,
        "Echo Command",
        &format!("User {} echoed: {}", ctx.author().tag(), message),
    )
    .await?;
    
    Ok(())
}
```

### 3. Register the Command

In `src/commands/mod.rs`:

```rust
pub fn get_commands() -> Vec<poise::Command<Data, Error>> {
    vec![
        ping(),
        info(),
        help(),
        echo(),  // Add here
    ]
}
```

### 4. Deploy

```bash
git add .
git commit -m "Add echo command"
git push origin main
```

Commands appear in Discord after 5-10 minutes.

---

## Command Anatomy

### Basic Structure

```rust
/// Command description shown in Discord
#[poise::command(slash_command)]
pub async fn command_name(
    ctx: Context<'_>,
    // Parameters go here
) -> Result<(), Error> {
    // Command logic
    Ok(())
}
```

### Components

1. **Doc comment (`///`)**: Shows up as command description
2. **Attribute (`#[poise::command(...)]`)**: Configures command type
3. **Function name**: Becomes the command name in Discord
4. **Parameters**: Command arguments
5. **Return type**: Always `Result<(), Error>`

---

## Command Parameters

### Simple Parameters

```rust
#[poise::command(slash_command)]
pub async fn greet(
    ctx: Context<'_>,
    #[description = "Person to greet"] name: String,
) -> Result<(), Error> {
    ctx.say(format!("Hello, {}!", name)).await?;
    Ok(())
}
```

### Multiple Parameters

```rust
#[poise::command(slash_command)]
pub async fn calculate(
    ctx: Context<'_>,
    #[description = "First number"] a: i64,
    #[description = "Second number"] b: i64,
) -> Result<(), Error> {
    ctx.say(format!("{} + {} = {}", a, b, a + b)).await?;
    Ok(())
}
```

### Optional Parameters

```rust
#[poise::command(slash_command)]
pub async fn say(
    ctx: Context<'_>,
    #[description = "Message"] message: String,
    #[description = "Number of times"] times: Option<usize>,
) -> Result<(), Error> {
    let times = times.unwrap_or(1);
    let response = message.repeat(times);
    ctx.say(response).await?;
    Ok(())
}
```

### User/Role/Channel Parameters

```rust
use poise::serenity_prelude as serenity;

#[poise::command(slash_command)]
pub async fn userinfo(
    ctx: Context<'_>,
    #[description = "User to get info about"] user: serenity::User,
) -> Result<(), Error> {
    let info = format!(
        "**{}**\nID: {}\nCreated: {}",
        user.tag(),
        user.id,
        user.created_at()
    );
    ctx.say(info).await?;
    Ok(())
}
```

### Choices (Dropdown)

```rust
#[poise::command(slash_command)]
pub async fn pick(
    ctx: Context<'_>,
    #[description = "Choose an option"]
    #[choices("Rock", "Paper", "Scissors")]
    choice: String,
) -> Result<(), Error> {
    ctx.say(format!("You picked: {}", choice)).await?;
    Ok(())
}
```

---

## Response Types

### Simple Text Response

```rust
ctx.say("Hello!").await?;
```

### Formatted Response

```rust
ctx.say(format!("Hello, {}!", name)).await?;
```

### Embed Response

```rust
use poise::serenity_prelude as serenity;

ctx.send(
    poise::CreateReply::default().embed(
        serenity::CreateEmbed::new()
            .title("Title")
            .description("Description")
            .color(0x5865F2)
            .field("Field 1", "Value 1", false)
            .field("Field 2", "Value 2", true)
            .thumbnail("https://example.com/image.png")
    )
).await?;
```

### Ephemeral Response (Only visible to user)

```rust
ctx.send(
    poise::CreateReply::default()
        .content("Secret message!")
        .ephemeral(true)
).await?;
```

### Deferred Response (For slow commands)

```rust
ctx.defer().await?;  // Shows "Bot is thinking..."

// Do slow work
tokio::time::sleep(Duration::from_secs(5)).await;

ctx.say("Done!").await?;
```

---

## Advanced Features

### Subcommands

```rust
/// Parent command
#[poise::command(
    slash_command,
    subcommands("add", "remove", "list")
)]
pub async fn todo(_ctx: Context<'_>) -> Result<(), Error> {
    Ok(())
}

/// Add a todo item
#[poise::command(slash_command)]
pub async fn add(
    ctx: Context<'_>,
    #[description = "Task"] task: String,
) -> Result<(), Error> {
    ctx.say(format!("Added: {}", task)).await?;
    Ok(())
}

/// Remove a todo item
#[poise::command(slash_command)]
pub async fn remove(
    ctx: Context<'_>,
    #[description = "Task ID"] id: usize,
) -> Result<(), Error> {
    ctx.say(format!("Removed task {}", id)).await?;
    Ok(())
}

/// List all todos
#[poise::command(slash_command)]
pub async fn list(ctx: Context<'_>) -> Result<(), Error> {
    ctx.say("Todo list...").await?;
    Ok(())
}
```

Register parent only:
```rust
pub fn get_commands() -> Vec<poise::Command<Data, Error>> {
    vec![
        todo(),  // Automatically includes subcommands
    ]
}
```

### Permission Checks

```rust
#[poise::command(
    slash_command,
    required_permissions = "ADMINISTRATOR"
)]
pub async fn admin_only(ctx: Context<'_>) -> Result<(), Error> {
    ctx.say("Admin command!").await?;
    Ok(())
}
```

### Custom Checks

```rust
async fn is_moderator(ctx: Context<'_>) -> Result<bool, Error> {
    // Check if user has moderator role
    Ok(true)  // Implement your logic
}

#[poise::command(slash_command, check = "is_moderator")]
pub async fn moderate(ctx: Context<'_>) -> Result<(), Error> {
    ctx.say("Moderator action!").await?;
    Ok(())
}
```

### Cooldowns

```rust
use std::time::Duration;

#[poise::command(
    slash_command,
    cooldown = 60  // 60 seconds between uses per user
)]
pub async fn limited(ctx: Context<'_>) -> Result<(), Error> {
    ctx.say("This command has a cooldown!").await?;
    Ok(())
}
```

---

## Best Practices

### 1. Always Add Logging

```rust
log_action(
    &ctx,
    "Command Name",
    &format!("User {} used command", ctx.author().tag()),
).await?;
```

### 2. Use Descriptive Parameter Names

```rust
// Good
#[description = "User to kick"] user: serenity::User

// Bad
#[description = "User"] u: serenity::User
```

### 3. Handle Errors Gracefully

```rust
match some_operation() {
    Ok(result) => ctx.say(format!("Success: {}", result)).await?,
    Err(e) => {
        ctx.say("Something went wrong!").await?;
        log_error(&ctx, "command_name", &e.to_string()).await?;
    }
}
```

### 4. Validate Input

```rust
if amount < 1 || amount > 100 {
    ctx.say("Amount must be between 1 and 100!").await?;
    return Ok(());
}
```

### 5. Use Deferred Responses for Slow Operations

```rust
ctx.defer().await?;  // Show "thinking" indicator
// ... slow operation ...
ctx.say("Done!").await?;
```

---

## Example: Complete Command

```rust
use crate::{
    logging::{log_action, log_error},
    types::{Context, Error},
};
use poise::serenity_prelude as serenity;
use rand::Rng;

/// Roll a dice
#[poise::command(slash_command)]
pub async fn roll(
    ctx: Context<'_>,
    #[description = "Number of sides (default: 6)"] sides: Option<u32>,
) -> Result<(), Error> {
    let sides = sides.unwrap_or(6);
    
    // Validate input
    if sides < 2 || sides > 100 {
        ctx.say("Dice must have between 2 and 100 sides!").await?;
        return Ok(());
    }
    
    // Roll the dice
    let mut rng = rand::thread_rng();
    let result = rng.gen_range(1..=sides);
    
    // Send response with embed
    ctx.send(
        poise::CreateReply::default().embed(
            serenity::CreateEmbed::new()
                .title("🎲 Dice Roll")
                .description(format!("**{}**", result))
                .field("Sides", sides.to_string(), true)
                .color(0x5865F2)
        )
    ).await?;
    
    // Log the action
    log_action(
        &ctx,
        "Dice Roll",
        &format!("User {} rolled a d{}: {}", ctx.author().tag(), sides, result),
    ).await?;
    
    Ok(())
}
```

Don't forget to add `rand = "0.8"` to `Cargo.toml`!

---

## Testing Commands

### 1. Local Testing

```bash
cargo run
```

Test in your Discord server immediately.

### 2. Check Logs

Monitor `docker-compose logs -f` or console output for errors.

### 3. Verify Logging

Check your log channel to ensure logging works.

---

## Common Patterns

### Pattern: Toggle Command

```rust
#[poise::command(slash_command)]
pub async fn feature(
    ctx: Context<'_>,
    #[description = "Enable or disable"]
    #[choices("enable", "disable")]
    action: String,
) -> Result<(), Error> {
    match action.as_str() {
        "enable" => {
            // Enable feature
            ctx.say("✅ Feature enabled!").await?;
        }
        "disable" => {
            // Disable feature
            ctx.say("❌ Feature disabled!").await?;
        }
        _ => unreachable!(),
    }
    Ok(())
}
```

### Pattern: Info Command

```rust
#[poise::command(slash_command)]
pub async fn serverinfo(ctx: Context<'_>) -> Result<(), Error> {
    let guild = ctx.guild().unwrap();
    
    ctx.send(
        poise::CreateReply::default().embed(
            serenity::CreateEmbed::new()
                .title(guild.name.clone())
                .thumbnail(guild.icon_url().unwrap_or_default())
                .field("Members", guild.member_count.to_string(), true)
                .field("Created", format!("<t:{}:R>", guild.id.created_at().unix_timestamp()), true)
                .color(0x5865F2)
        )
    ).await?;
    
    Ok(())
}
```

### Pattern: List Command

```rust
#[poise::command(slash_command)]
pub async fn listcommands(ctx: Context<'_>) -> Result<(), Error> {
    let commands = vec![
        ("ping", "Check bot latency"),
        ("info", "Show bot information"),
        ("help", "List commands"),
    ];
    
    let description = commands
        .iter()
        .map(|(name, desc)| format!("`/{}` - {}", name, desc))
        .collect::<Vec<_>>()
        .join("\n");
    
    ctx.send(
        poise::CreateReply::default().embed(
            serenity::CreateEmbed::new()
                .title("📋 Commands")
                .description(description)
                .color(0x5865F2)
        )
    ).await?;
    
    Ok(())
}
```

---

## Troubleshooting

### Command Not Appearing

**Wait 5-10 minutes** - Discord caches slash commands

**Try**:
- Kick and reinvite the bot
- Check command is registered in `get_commands()`
- Verify no syntax errors in command definition

### Command Errors

**Check logs** for error messages

**Common issues**:
- Missing `await?`
- Wrong parameter types
- Missing imports
- Logic errors

### Permission Errors

**Ensure bot has**:
- Send Messages permission
- Embed Links permission
- Use Slash Commands permission

---

## Next Steps

- **[Bot state](Bot-State)** - Store data between commands

## Resources

- [Poise Documentation](https://docs.rs/poise)
- [Serenity Documentation](https://docs.rs/serenity)
- [Discord API Documentation](https://discord.com/developers/docs)