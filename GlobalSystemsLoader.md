* Ensures only one Global Stack exists throughout application
Only first one found is used. Meaning if you leave a stack in each scene while you're working on the game, it will destroy all consecutive stacks found in other scenes while you're playing.

This is done simply by enabling it's children only on the first one, while destroying others.
This means it's children must be disabled by default, otherwise it will throw error and halt execution.