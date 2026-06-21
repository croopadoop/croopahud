## Inspiration Mods
`C:\Users\matt\Documents\Dynahud`

`C:\Gamma\mods\G.A.M.M.A. Medications Balance\scripts\zzz_player_injuries.script`

## Objectives

* Show the full UI while the player is hurt.
* Show the stamina bar while the player is sprinting.
     * Hide it when the player has full stamina.
* Show the radiation bar while the player is taking radiation damage.
     * Hide it when the player has zero radiation damage.
* Show the psy bar while the player is taking physical damage.

## IDs for UI components
| UI Friendly Name | UI Element | How To Show/Hide
| -- | -- | -- |
| Health Bar |  `ActorMenu.get_maingame().m_ui_hud_states.m_ui_health_bar_show` | True/False |
| Psy Bar | `ActorMenu.get_maingame().m_ui_hud_states.m_ui_psy_bar_show` | True/False |
| Stamina Bar | `ActorMenu.get_maingame().m_ui_hud_states.m_ui_stamina_bar_show` | True/False |

## BHS (G.A.M.M.A. Medications Balance) locals to de-localize

File: `C:\Gamma\mods\G.A.M.M.A. Medications Balance\gamedata\scripts\zzz_player_injuries.script`

To register show/hide logic against the BHS HUD from another script, these six
`local` declarations need their `local` keyword stripped (everything else in
the file can stay untouched):

| Identifier | Line | Declaration to edit |
| -- | -- | -- |
| `showtexthud` | 64 | `local showtexthud=...` -> `showtexthud=...` |
| `show_hud_type` | 65 | `local show_hud_type=2` -> `show_hud_type=2` |
| `show_hud_change_time` | 66 | `local show_hud_change_time=0` -> `show_hud_change_time=0` |
| `healthstatus` | 68 | `local healthstatus=true` -> `healthstatus=true` |
| `HUDUpdate` | 812 | `local function HUDUpdate()` -> `function HUDUpdate()` |
| `on_key_press` | 1188 | `local function on_key_press(dik)` -> `function on_key_press(dik)` |

Already global, no edit needed: `health`, `maxhp`, `timedhp`, `preview`
(lines 89/81/116/97) — readable as-is via `zzz_player_injuries.health.head`,
etc.

## Data sources / events for psy, health, stamina, radiation

Reference: `C:\Users\matt\Documents\Dynahud\Dynahud\Main\gamedata\scripts\zzzz_dynahud.script`

No engine event fires "on radiation damage" / "on psy damage" — everything
below is polled every tick off `db.actor`, hung off one callback:

```lua
RegisterScriptCallback("actor_on_update", dynahud_actor_on_update)  -- :2092
```

Dynahud throttles its own poll to every 500ms via a `time_global()` gate
(`main_hud_tg_update_step = 500`, `:571-585`) rather than running full logic
every engine frame.

| Vital | Source | Notes |
| -- | -- | -- |
| Health | `db.actor.health` | 0.0-1.0. Cache previous value (`myhealth`) and compute `health_delta = myhealth - db.actor.health` each tick (`:1130`) to detect *any* change — drives "show while hurt/healing." |
| Psy | `get_psy_health()` if the `arszi_psy` mod's function exists, else `db.actor.psy_health` (`:1112-1117`) | Soft-dependency probe: try the smarter psy mod's accessor first, fall back to the vanilla field. |
| Stamina | `db.actor.power` | 0.0-1.0 ("power" is the engine's stamina field). For "show while sprinting" the relevant check is move-state, not this field directly: `IsMoveState("mcSprint")` (`isActorSprinting()`, `:688-692`). |
| Radiation | `db.actor.radiation` | Not normalized 0-1 like the others. Dynahud just checks `> 0` (`:1076`). Dynahud's own radiation bar widget (`dynahud_ui.script`) doesn't gate show/hide on this — it shows whenever the main HUD is visible and just renders the value, so true show/hide-on-radiation needs to be added. |

### Pattern for "hide after stable"

Health already has the template to copy for radiation: `last_time_health_change`
is stamped whenever `health_delta` is nonzero, and `dynahud_autohide_main_hud()`
(`:1053`) only hides the bar once `time_global() - last_time_health_change`
exceeds a timeout. Same shape applies to radiation — stamp a timestamp on any
change to `db.actor.radiation`, autohide after N seconds spent at 0.

## Generic state-change controller design

Goal: drive all four vitals (health, psy, stamina, radiation) through one
shared update shape instead of bespoke logic per vital (diff for health,
threshold for psy/radiation, boolean move-state for stamina/sprint).

Decision: show/hide the whole HUD as a single block, not each element on its
own independent timer. Four elements fading in/out at different moments looks
messy — instead, each vital only contributes a boolean ("am I active right
now"), and one shared aggregator owns the actual show/hide decision and the
one `autohide_tg` for the whole group. This mirrors how BHS's own
`show_hud_type` already works — one all-or-nothing display mode for the whole
limb HUD, not per-limb visibility — just applied one level up, to the whole
custom HUD block.

Per-vital instance — now just the inputs to a boolean, no show/hide state of
its own:

```lua
local vital = {
    threshold  = 0.99,   -- player-configurable later (MCM)
    prev_value = nil,    -- last tick's raw value, seeded on first read
}
```

`is_active(vital, value)` per vital — takes the vital's own table (so it can
reach `threshold` or `prev_value`, whichever it needs) plus the fresh reading:

| Vital | `is_active(vital, value)` | configurable knob |
| -- | -- | -- |
| Health | `vital.prev_value ~= nil and value ~= vital.prev_value` (any delta) | epsilon — how much delta counts as a change |
| Psy | `value <= vital.threshold` | the threshold itself |
| Stamina | `IsMoveState("mcSprint") or value <= vital.threshold` | threshold (sprint check stays a hard rule) |
| Radiation | `value >= vital.threshold` | threshold (default `0.20`) |

The `vital.prev_value ~= nil` guard on health avoids treating the very first
tick (`prev_value` still unset) as a spurious "changed" event.

One shared group object owns the actual visibility and timer — this replaces
the per-vital `state`/`last_change`/`show_fn`/`autohide_tg` from the earlier
draft of this design:

```lua
local group = {
    visible         = false,
    last_active_tg  = 0,
}
local autohide_tg_ms = 5000  -- one shared timeout for the whole HUD
```

Per tick:

1. For each vital: read `value`, compute `active = is_active(vital, value)`,
   store `vital.prev_value = value`.
2. `any_active = health_active or psy_active or stamina_active or radiation_active`.
3. If `any_active`, stamp `group.last_active_tg = time_global()`.
4. `should_show = any_active or (time_global() - group.last_active_tg < autohide_tg_ms)`.
5. If `should_show ~= group.visible`: this is the (one) state change — call a
   single `show_fn(should_show)` for the whole HUD block, set
   `group.visible = should_show`.

Effect: the instant any vital goes active, the whole HUD appears as one
action. While any vital stays active, the timer keeps refreshing and the HUD
stays up. Only once *all four* have been inactive continuously for
`autohide_tg_ms` does it hide, and it hides as one action too — no per-element
stagger in either direction.

`show_fn` is whatever mechanism the actual widgets use (see "IDs for UI
components" above for health/psy/stamina; BHS variables for the BHS bars) —
the aggregator only needs to call it once per flip, it doesn't need to know
which of the four show/hide techniques sits behind it.
