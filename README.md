# Sikatuna Discord Bot

A Discord verification and AI support bot for Sikatuna Hosting Inc.

When the bot starts, it posts the rules in channel `1387815042313097357`.
Members who react with `:gabvouchplant:` receive role `1387834551010590821`.

The bot also answers general AI support questions only in channel `1517384961332875346`.
Every AI support answer is sent as a green Sikatuna Hosting Inc. embed and ends with a
ticket reaction prompt. Members can react with the ticket emoji to create a human support ticket in
channel `1517378457640636531`.

## Setup

1. Install Python 3.10 or newer.
2. Install dependencies:

   ```powershell
   pip install -r requirements.txt
   ```

3. Copy `.env.example` to `.env` and configure:

   - `DISCORD_TOKEN`
   - `OPENAI_API_KEY`
   - `OPENAI_BASE_URL` for your custom OpenAI-compatible endpoint
   - `OPENAI_MODEL`, defaulting to `gpt-5.5`
   - `OPENAI_REASONING_EFFORT`, defaulting to `high`

4. Enable these bot settings in the Discord Developer Portal:

   - Server Members Intent
   - Message Content Intent

5. Invite the bot with these permissions:

   - View Channel
   - Send Messages
   - Read Message History
   - Add Reactions
   - Manage Roles
   - Create Private Threads
   - Create Public Threads
   - Send Messages in Threads

6. Run the bot:

   ```powershell
   python bot.py
   ```

Make sure the bot's highest role is above the verified role, or Discord will not let it assign the role.
