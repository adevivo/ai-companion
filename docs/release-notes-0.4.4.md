# AI Companion 0.4.4 — for Minecraft 1.21.11

A fix release for companions and portals. Playing 1.20.1? Version 0.2.9 is still the one for you.

## Fixes

- **She keeps listening after a portal.** After following you into the Nether (or back), a companion stopped responding. She only answered while you stood in the dimension she had left, and even then she didn't do anything you asked. Leaving and rejoining the world was the only way out. She now picks up on the other side and remembers what you were talking about.
- **She keeps following you through a portal.** She used to come through and then just stand there, and because she remembered agreeing to follow you, she could ignore being told to follow again. Following and bodyguard now carry on through portals, when her area unloads and reloads, and when you leave and rejoin the world.
- **She knows when a job was interrupted.** Other work, such as farming or gathering, doesn't restart on its own in a new place. She knows it stopped, and says so if you ask, rather than claiming she's still on it.

## Tips

- **Going through a portal together:** walk through slowly, and give her a moment to catch up before moving on. She follows, but she needs to reach the portal herself.

## Requirements

Minecraft 1.21.11 · Fabric Loader 0.17.2+ · Fabric API · **Architectury API**.
Optional: Cloth Config and Mod Menu (settings screen), and Kokoro in Docker (voice).
You still need a model to think with: a local server (llama.cpp, Ollama, LM Studio) or a hosted OpenAI-compatible API key.

## Known issues

- If you go through a portal and she doesn't, she can't hear you from the other side, and nothing tells you why. Go back for her.
- If a companion is unloaded or moved mid-job, the job stops (following and bodyguard are the exceptions). Just ask again.
- If a companion is in an unloaded area, for example left behind in another dimension, `/companion spawn` can create a second one with the same name. Use `/companion despawn` on the extra one, after taking back anything it carries.
- Free hosted models struggle with large builds. Small ones are fine.
- Stopping a build doesn't cancel the plan her model is already writing.
- Goats, axolotls, frogs, camels, armadillos and sniffers won't follow her food yet. Cows, sheep, pigs, chickens, rabbits and horses will.
- Land-claim mods can't see companions (they aren't players), so on a protected server a companion could break blocks inside a claim.
