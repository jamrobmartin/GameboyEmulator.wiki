This page documents the high level steps taken to create the Gameboy Emulator.

1. Create the base form. This is just a basic form with some components to make the form look like a gameboy. [Commit 47bc341](https://github.com/jamrobmartin/GameboyEmulator/commit/47bc341788b0afa53b2670293c6611c25aaea169)
2. We added a Button Pressed event and wired up each of the buttons to fire this event. [Commit f104c43](https://github.com/jamrobmartin/GameboyEmulator/commit/f104c43bcacffc81f9dab83dd6a7c41b35a4e149)
3. We added a debug window, similar to a command prompt, so that we can view some debug information. [Commit 5e45d26](https://github.com/jamrobmartin/GameboyEmulator/commit/5e45d265d3409c0f6f82819a672884f3c0d99a8c)