# AI Companion 0.4.4 — for Minecraft 1.21.11

A fix release for companions and portals. Playing 1.20.1? Version 0.2.9 is still the one for you.

## Fixes

- **Your companion keeps listening after a portal.** After following you into the Nether (or back), a companion stopped responding. It only answered while you stood in the dimension it had left, and even then it didn't do anything you asked. Leaving and rejoining the world was the only way out. Your companion now picks up on the other side and remembers what you were talking about.
- **Your companion keeps following you through a portal.** Companions used to come through and then just stand there. Because they remembered agreeing to follow you, they could ignore being told to follow again. Following and bodyguard now carry on through portals, when the companion's area unloads and reloads, and when you leave and rejoin the world.
- **Your companion knows when a job was interrupted.** Other work, such as farming or gathering, doesn't restart on its own in a new place. Your companion knows it stopped, and says so if you ask, rather than claiming it's still on the job.

## Tips

- **Going through a portal together:** walk through slowly, and give your companion a moment to catch up before moving on. It follows, but it needs to reach the portal itself.

## Requirements

Minecraft 1.21.11 · Fabric Loader 0.17.2+ · Fabric API · **Architectury API**.
Optional: Cloth Config and Mod Menu (settings screen), and Kokoro in Docker (voice).
You still need a model to think with: a local server (llama.cpp, Ollama, LM Studio) or a hosted OpenAI-compatible API key.

## Known issues

- If you go through a portal without your companion, it can't hear you from the other side, and nothing tells you why. Go back for it.
- If a companion is unloaded or moved mid-job, the job stops (following and bodyguard are the exceptions). Just ask again.
- If a companion is in an unloaded area, for example left behind in another dimension, `/companion spawn` can create a second one with the same name. Use `/companion despawn` on the extra one, after taking back anything it carries.
- Free hosted models struggle with large builds. Small ones are fine.
- Stopping a build doesn't cancel the plan the model is already writing.
- Goats, axolotls, frogs, camels, armadillos and sniffers won't follow a companion's food yet. Cows, sheep, pigs, chickens, rabbits and horses will.
- Land-claim mods can't see companions (they aren't players), so on a protected server a companion could break blocks inside a claim.
