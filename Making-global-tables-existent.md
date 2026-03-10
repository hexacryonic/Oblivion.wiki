This is a general concept in cross-mod development: Most mods typically create a global table that is referred to across the entire mod. Sometimes, other mods may add to this table, but the table needs to exist first, which is not always the case if mod priorities differ. Additionally, one must be careful to not accidentally override a mod table.

To make a global table existent, first check if the table exists in some global variable; if it does not, make the table. This should be done, even in the "canonical" mod that primarily uses this table.

```lua
if not Oblivion then
    Oblivion = {}
end

-- More compact, not as obvious
Oblivion = Oblivion or {}
```

It is not recommended to add content directly into the newly created global table, as it may not be registered due to the global table already existing.

```lua
-- AVOID:
Oblivion = Oblivion or {
    foo = 123
}

-- INSTEAD, do:
Oblivion = Oblivion or {}
Oblivion.foo = 123
```

For the sake of brevity throughout this wiki, when documentation mentions making a table-in-a-table existent, it means making the parent table (which is global) existent before making the nested table existent:

```lua
-- "Make Oblivion.example_table existent"
Oblivion = Oblivion or {}
Oblivion.example_table = Oblivion.example_table or {}

-- "Make Oblivion.example_table.some_keys existent"
Oblivion = Oblivion or {}
Oblivion.example_table = Oblivion.example_table or {}
Oblivion.example_table.some_keys = Oblivion.example_table.some_keys or {}
```