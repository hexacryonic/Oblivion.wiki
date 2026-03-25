<table>

<tr>
<th>Primary key</th>
<th>Context table, description</th>
</tr>

<!-------------------->

<tr>
<td><code>ovn_repetition_from_
playing_card</code></td>
<td>

```lua
{
  ovn_repetition_from_playing_card = true,
  other_card = Card
  cardarea = G.play --[[etc.]],
  scoring_hand = cards --[[TABLE]],
}
```
----
Used for adding repetitions *from* playing cards with modifiers. Sent during the main scoring loop, received by enhancements, seals, editions, and stickers, and defined by the `SMODS.calculate_repetitions` hook. (Much thanks to [Paperback](//github.com/Balatro-Paperback/paperback) for the code for this context.)

</td>
</tr>

<!-------------------->

<tr>
<td><code>ovn_corrupted_from</code></td>
<td>

```lua
{
  ovn_corrupted_from = true,
  ovn_former_form_key = card_key --[[STRING]],
  ovn_former_form_ability = ability_table --[[card.ability]]
}
```
----
Sent to the newly transformed (corrupted) Joker after a previous Joker was corrupted. Sent by `Ovn_f.corrupt_joker`.

</td>
</tr>

<!-------------------->

<tr>
<td><code>ovn_purified_from</code></td>
<td>

```lua
{
  ovn_purified_from = true,
  ovn_former_form_key = card_key --[[STRING]],
  ovn_former_form_ability = ability_table --[[card.ability]]
}
```
----
Sent to the newly transformed (purified) Joker after a previous Joker was purified. Sent by `Ovn_f.purify_joker`.

</td>
</tr>

<!-------------------->

<tr>
<td><code>ovn_corruption_occurred</code></td>
<td>

```lua
{
  ovn_corruption_occurred = true,
  ovn_corruption_type = "Joker"|"Enhancement"|"Seal", --[[STRING]]
  ovn_former_form_key = card_key|enhancement_key|seal_key, --[[STRING]]
  ovn_corrupted_card = card
  -- ovn_corrupted_card can instead be nil
  -- when corrupting a card destroys it
  -- (e.g. Apache Tears absorption)
}
```
----
Occurs when Joker corruption occurs. Sent by `Ovn_f.corrupt_joker`, `Ovn_f.corrupt_modifiers`, or `Ovn_f.corrupt_enhancement`.

</td>
</tr>

<!-------------------->

<tr>
<td><code>ovn_purification_occurred</code></td>
<td>

```lua
{
  ovn_purification_occurred = true,
  ovn_purification_type = "Joker"|"Enhancement"|"Seal", --[[STRING]]
  ovn_former_form_key = card_key|enhancement_key|seal_key, --[[STRING]]
  ovn_corrupted_card = card
}
```
----
Occurs when Joker, enhancement, or seal purification occurs. Sent by `Ovn_f.purify_joker`, `Ovn_f.purify_modifiers`, or `Ovn_f.purify_enhancement`.

</td>
</tr>

<!-------------------->

<tr>
<td><code>ovn_run_started</code></td>
<td>

```lua
{
  ovn_run_started = true,
  new_run = true -- False if game loaded from save
  -- Recommended to check G.STATE as well
}
```
----
Occurs when a run is started or loaded. Sent by the `Game.start_run` hook.

</td>
</tr>

<!-------------------->

<tr>
<td><code>ovn_ice_degraded</code></td>
<td>

```lua
{
  ovn_ice_degraded = true,
  other_card = ice_card,
  ovn_ice_xmult = number
}
```
----
Occurs when an Ice card degrades. Sent by the Ice enhancement register.

</td>
</tr>

<!-------------------->

<tr>
<td><code>ovn_card_removed</code></td>
<td>

```lua
{
  ovn_card_removed = true,
  card = card,
  from_debuff = boolean
}
```
----
Occurs when a card is removed from deck via selling, destruction, or specified removal. Triggers in the same context as a card's `remove_from_deck` function.

</td>
</tr>

<!-------------------->

<tr>
<td><code>ovn_stop_drag</code></td>
<td>

```lua
{
  ovn_stop_drag = true,
  card = self
}
```
----
Occurs when a card is released from being dragged around. (Many thanks to slimestuff for the context's basis)

</td>
</tr>

<!-------------------->

</table>