Several aspects of the mod are designed to streamline cross-mod interactions. This involves the use of Oblivion's global tables, which should be made [existent](../wiki/Making-global-tables-existent) first.

# Corruptible Jokers
* Global tables: `Oblivion.corruption_map`, `Oblivion.corruption_condtion`

To define the corrupted version of a Joker, add a key-value pair to `Oblivion.corruption_map`:

```lua
Oblivion.corruption_map[initial_joker_key] = corrupted_joker_key
-- initial_joker_key   <- '<STRING>' | SMODS.Joker key
-- corrupted_joker_key <- '<STRING>' | SMODS.Joker key
```

Note that through this method, a Joker can only corrupt into one corrupted Joker. On initialization, the game generates the table `Oblivion.purity_map`, which contains key-value pairs; keys are strings corresponding to SMODS.Joker keys, and values are either a string corresponding to SMODS.Joker keys, or a list of such strings.

Optionally, a corruption condition can be defined by adding a key-value pair to `Oblivion.corruption_condition`:

```lua
Oblivion.corruption_condition[initial_joker_key] = {'<STRING>', function() ... return '<BOOLEAN>'} end
-- initial_joker_key <- '<STRING>' | SMODS.Joker key
```
The first item in the table is a string that needs to be used in the Other localization entry `"ovn_corruption_condition_"..'<STRING>'`. The second item is a function that, if it returns `true`, allows the Joker to be corrupted.

# Corruptible enhancements
* Global table: `Oblivion.enhancement_corrupt`

To define the corrupted version of an enhancement, add a key-value pair to `Oblivion.enhancement_corrupt`:
```lua
Oblivion.enhancement_corrupt[initial_enh_key] = corrupted_enh_key
-- initial_enh_key   <- '<STRING>' | SMODS.Enhancement key 
-- corrupted_enh_key <- '<STRING>' | SMODS.Enhancement key 
```

Note that through this method, an enhancement can only corrupt into one corrupted enhancement.

On initialization, the game generates the table `Oblivion.enhancement_purify`, which contains key-value pairs; both keys and values are strings corresponding to SMODS.Enhancement keys.

# Corruptible seals
* Global table: `Oblivion.seal_corrupt`

To define the corrupted version of a seal, add a key-value pair to `Oblivion.seal_corrupt`:
```lua
Oblivion.seal_corrupt[initial_seal_key] = corrupted_seal_key
-- initial_seal_key   <- '<STRING>' | SMODS.Seal key
-- corrupted_seal_key <- '<STRING>' | SMODS.Seal key
```

Note that through this method, a seal can only corrupt into one corrupted seal.

On initialization, the game generates the table `Oblivion.seal_purify`, which contains key-value pairs; both keys and values are strings corresponding to SMODS.Seal keys.

# Corrupt Ghost Deck logic
* Global table: `Oblivion.spectral_logic`

For Corrupt Ghost Deck to use your consumables (Spectral cards most strongly recommended), its key must be added through a key-value pair (value is a Table) in `Oblivion.spectral_logic` as follows:

```lua
Oblivion.spectral_logic[consumable_key] = {
    select          = '<INTEGER>',
    select_area     = function() return '<TABLE>' end,
    card_point_calc = function(card) return '<NUMBER>' end -- OPTIONAL,
    usable          = function() return '<BOOLEAN>' end
}

-- consumable_key <- '<STRING>' | SMODS.Consumable Key

-- select          -- How many cards the consumable can select
-- select_area     -- The returned '<TABLE>' contains a list of card areas the consumable can act on
    -- OPTIONAL if the consumable does not need cards to be selected
-- card_point_calc -- Iterated on each card in each card area from select_area
    -- The returned '<NUMBER>' is a point value for the card. Higher points, higher priority for usage
    -- OPTIONAL if the consumable does not need cards to be selected
-- usable          -- If 'true' is returned, the consumable can be used in the current circumstances
```

(Additional note regarding Corrupted Ghost Deck: Card selection by the player is disabled while the consumable is being used.)

# Master of Puppets effect extension
* Global table: `Oblivion.rarity_modifier_map`

Master of Puppets, upon selling a Joker of specific rarity, gives a specific card modifier type to a random Jack lacking that card modifier. This is noted in a tabular list in the Joker's description.

All Vanilla and Oblivion rarities are already defined. Mods may extend the list of supported rarities by adding key-value pairs (value is a Table) to `Oblivion.rarity_modifier_map`:

```lua
Oblivion.rarity_modifier_map[rarity_key] = {
    display_order = '<NUMBER>', -- OPTIONAL for hidden
    hidden        = '<BOOLEAN>', -- OPTIONAL
    modifier      = '<List: STRING> OR "*"',

    whitelist = '<Table STRING:<List: STRING>>', -- OPTIONAL
    include   = '<Table STRING:<List: STRING>>', -- OPTIONAL
    blacklist = '<Table STRING:<List: STRING>>', -- OPTIONAL

    modifier_loc_key    = '<STRING>',      -- OPTIONAL for hidden
    modifier_loc_colour = '{ColourTable}', -- OPTIONAL
    rarity_loc_key      = '<STRING>',      -- OPTIONAL for hidden
    rarity_loc_colour   = '{ColourTable}', -- OPTIONAL
}

-- rarity_key <- '<STRING'> | key of an SMODS.Rarity

-- display_order -- Specifies position of a rarity in Master of Puppets's table; Can be fractional
    -- OPTIONAL especially if hidden = true
-- hidden        -- Rarity does not appear in Master of Puppets's table
    -- OPTIONAL especially if false
-- modifier      -- A list of keys from `Oblivion.modifier_def` (see next section)
    -- Available by default: "enhancement", "seal", "edition"
    -- If equal to the string "*", the rarity will map to ALL defined modifiers automatically

-- PREAMBLE:
-- By default, the randomizer list used is the default pools of each `modifier`
-- Following three parameters are Tables | keys are a key in `Oblivion.modifier_def`, values are a list of object keys
-- Following three parameters are OPTIONAL
------------
-- whitelist -- This list overrides the randomizer list
-- include   -- Entries in this list are added to the randomizer list
-- blacklist -- Entries in this list are removed from the randomizer list

-- PREAMBLE: Following four parameters are for use in Master of Puppets's table
------------
-- modifier_loc_key    -- Localization key for modifier type name
    -- OPTIONAL if hidden = true
-- modifier_loc_colour -- Colour for modifier type name; OPTIONAL
-- rarity_loc_key      -- Localization key for rarity name
    -- OPTIONAL if hidden = true
-- rarity_loc_colour   -- Colour for rarity name; OPTIONAL
```

## Modifier definition
* Global table: `Oblivion.modifier_def`

A key-value pair needs to be added to `Oblivion.modifier_def` if your mod adds new modifier types that are intended to be used by Master of Puppets:
```lua
Oblivion.modifier_def[some_key] = {
    pool = '<STRING>',
    has_no_modifier = function(card) return '<BOOLEAN>' end,
    apply_random_modifier = function(card, options) ... end
}
-- some_key <- '<STRING>' | Intended to be used in `Oblivion.rarity_modifier_map`
-- pool                  -- A string that would be used as the first argument in the vanilla function `get_current_pool`
-- has_no_modifier       -- Returns 'true' if `card` lacks a modifier type
    -- Must be manually specified due to a lack of universal method to determine such
-- apply_random_modifier -- Selects a random modifier from `options` and applies it to `card`
    -- Must be manually specified due to differing methods to do so
```