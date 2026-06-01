import 'dotenv/config';
import { REST, Routes } from 'discord.js';
import { readdirSync } from 'node:fs';
import { fileURLToPath, pathToFileURL } from 'node:url';
import { dirname, join } from 'node:path';

const __dirname = dirname(fileURLToPath(import.meta.url));
const commands = [];
const cmdDir = join(__dirname, 'commands');
for (const file of readdirSync(cmdDir).filter(f => f.endsWith('.js'))) {
  const mod = await import(pathToFileURL(join(cmdDir, file)).href);
  if (mod.data) commands.push(mod.data.toJSON());
}

const rest = new REST({ version: '10' }).setToken(process.env.DISCORD_TOKEN);
const clientId = process.env.CLIENT_ID;
const guildId = process.env.GUILD_ID;

try {
  if (guildId) {
    await rest.put(Routes.applicationGuildCommands(clientId, guildId), { body: commands });
    console.log(`[deploy] ${commands.length} guild commands → ${guildId}`);
  } else {
    await rest.put(Routes.applicationCommands(clientId), { body: commands });
    console.log(`[deploy] ${commands.length} global commands`);
  }
} catch (e) {
  console.error('[deploy] failed', e);
  process.exit(1);
}
