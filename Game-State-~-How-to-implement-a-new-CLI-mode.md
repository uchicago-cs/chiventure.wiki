When working on our run_battle function, Emilio, Nafis, and I realized we would need to switch our mode into battle mode, but we were unsure how to do so and what exactly that meant. This document goes through how to switch to the desired mode and how CLI works in each mode. We will use the battle mode as an example.

How CLI uses modes:

What is a mode operation?

What is a cli_callback function?

How to implement a mode:

The first step in the process is adding the desired entry to the normal mode. This will take in a command name, operation of added entry, an action type, and a lookup table.