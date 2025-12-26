#Minecraft!#

Skeleton install. Minecraft is a big world, but with gpt-5.2 (or gemini 3 pro) help this should only take an hour or 2 total:
- First install minecraft server. Once downloaded, I set creative, then run:
- Downloads/minecraft/server$ java -Xmx4G -Xms2G -jar server-1.20.4.jar nogui
- Install mineflayer (npm install mineflayer@latest)
- then (mineflayer_bot.js will be in scenarions/minecraft shortly):
  - node mineflayer_bot.js
- finally, if you want to watch or play in the same world with Jill, install the java client, then run
  - client / viewer: minecraft-launcher
  - Client will grab the cursor. Grr. Use **`F3 + P`** to stop the game from pausing when you look away. 
  - Then just open the Chat (`/') to free the mouse cursor.

run jill-minecraft.yaml after the minecraft server and mineflayer bot are running.

in the viewer window (again I assume you know something about minecraft):
- /op bdambrosi1947
- /gamemode spectator
- /spectate JillBot       view from JillBot
- /spectate                 exit back to me


Mouse / keyboard operation of minecraft from client (minimal, again, minecraft is its own large world):
W / A / S / D → move forward / left / back / right
Mouse → look around
Space → move up
Shift (usually Left Shift) → move down
So if you’re flying and want to descend:
Hold Shift


possible early tasks for Jill (in the Jill UI entry window, press submit to run):
check status, report health.

“Determine whether you are standing on a solid stone platform or the surface of a larger underground structure.”

“Find and report the nearest block that is not stone.”

“Find a block that could plausibly be useful for building or crafting.”

Notes:
There are a number of .md files in scenarios/minecraft. These are loaded at startup into a collection named minecraft, so Jill can search as needed. This set will probably grow.