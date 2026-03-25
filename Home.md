# Oblivion documentation
This wiki contains technical documentation for the mod. For content documentation, please see the [mod's page on the Modded Balatro Wiki](//balatromods.miraheze.org/wiki/Oblivion).

**DISCLAIMER!** This documentation will *not* hide secrets that are intended for players to discover by playing the game normally; <u>read at your own discretion!</u>

# Miscellaneous notes
* Most functions in the mods are located in `modules/funcs.lua` and come with annotations to document the functions, their inputs, and their outputs. There are several functions in there that may be of interest to cross-mod developers.
* If a card's definition has `corrupts_jokers = true`, it will juice corruptible Jokers when it appears.