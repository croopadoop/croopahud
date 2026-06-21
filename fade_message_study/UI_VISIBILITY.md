# Dynahud — UI show/hide logic

How Dynahud decides, every frame, which HUD elements are visible. This covers
the engine in `Main/gamedata/scripts/zzzz_dynahud.script` (plus
`Main/gamedata/scripts/zzz_player_injuries.script`'s own rendering of the
BHS bars it owns). It does not cover FOMOD install/merge mechanics.

## Entry point

Everything is dispatched from one function, registered against the engine's
per-frame actor callback:

```lua
-- zzzz_dynahud.script:875
local function dynahud_actor_on_update()
    if DYNAHUD_MAIN_HUD_AUTOHIDE     then dynahud_main_hud_controller() end   -- health/psy/stamina bars
    if DYNAHUD_DYNAMIC_MINIMAP_AUTOHIDE then dynahud_minimap_controller() end
    if DYNAHUD_BHS_SUPPORT           then dynahud_bhs_hud_controller() end   -- BHS limb HUD
    if DYNAHUD_MAGREDUX_SUPPORT      then dynahud_mag_hud_controller() end
    if DYNAHUD_WEAPON_HUD_AUTOHIDE   then dynahud_weapon_hud_controller() end -- ammo counter/icon, firemode
    if DYNAHUD_ICONS_HUD_AUTOHIDE    then status_icons_controller() end       -- status effect icons
    if DYNAHUD_COLD_SYSTEM_SUPPORT   then cold_system_controller() end
    if DYNAHUD_COMPANION_HUD_AUTOHIDE then update_companion_hud() end
end
```

Each `DYNAHUD_*_AUTOHIDE`/`*_SUPPORT` flag is an MCM on/off switch loaded in
`dynahud_load_mcm_settings()` — if a feature is off in MCM, its controller
never runs and that element behaves like vanilla (always shown/hidden by the
engine itself).

Each controller self-throttles with its own tick interval (e.g. main hud
500ms, BHS hud 1000ms, weapon hud 100ms) rather than running full logic every
single frame:

```lua
-- pattern repeated per controller, e.g. zzzz_dynahud.script:587-598
local bhs_hud_tg_update = 0
local bhs_hud_tg_update_step = 1000 --[ms]
function dynahud_bhs_hud_controller()
    if USE_UPDATE_STEP then
        local tg = time_global()
        if tg < bhs_hud_tg_update then return end
        bhs_hud_tg_update = tg + bhs_hud_tg_update_step
    end
    ...
end
```

## The four techniques used to actually show/hide a widget

1. **Native engine show-flags** — for the vanilla health/psy/stamina bars:
   `ActorMenu.get_maingame().m_ui_hud_states.m_ui_health_bar_show = true/false`
   (also `m_ui_psy_bar_show`, `m_ui_stamina_bar_show`).
2. **Off-screen repositioning** — for elements with no show-flag (main HUD
   background, firemode indicator): flip the window's x/y to negative and
   back via `:GetWndPos()`/`:SetWndPos()`. e.g. `show_mainhud_bg()`,
   `show_firemode_gui()`.
3. **Custom static add/remove** — for fully custom overlays (BHS bars,
   status icons): `hud:AddCustomStatic(name, true)` /
   `hud:RemoveCustomStatic(name)`.
4. **Direct API toggles** — minimap (`maingameui.UIZoneMap.disabled`,
   `ui_options.set("video/hud/show_minimap", show)`), ammo
   counter/icon (`ui_show_cur_ammo(show)`, `ui_show_weapon_icon(show)`).

## Main vitals bars (health / psy / stamina)

`dynahud_main_hud_update()` (`zzzz_dynahud.script:1106`) runs every tick and
sets each bar's show-flag independently:

| Bar | Shown when |
|---|---|
| Psy | `psy_health <= DYNAHUD_MAIN_HUD_HIDE_PSY_THRESHOLD` (default `0.99`, i.e. almost always — only fully-recovered psy hides it), or a "preview" is active |
| Stamina | `db.actor.power <= DYNAHUD_MAIN_HUD_HIDE_POWER_THRESHOLD` (default `0.60`), or preview active |
| Health | the value changed since last tick (`health_delta`), or preview active — otherwise `dynahud_autohide_main_hud()` hides it once stable for `DYNAHUD_MAIN_HUD_HIDE_HEALTH_AUTOHIDE_TIMEOUT` (default 30s) past `DYNAHUD_MAIN_HUD_HIDE_HEALTH_THRESHOLD` (default `0.99`) |

"Preview" (`preview_vitals()`) is a timed window (`DYNAHUD_MAIN_HUD_PREVIEW_TIME`,
default 5s) that forces all three bars visible — triggered whenever the main
HUD background transitions from hidden to shown (`autoshow_main_hud_bg()`),
so the player briefly sees their full status instead of bars popping in from
nothing.

The HUD **background** panel (`m_back`) is a separate layer on top of that:
`main_hud_bg_controller()` checks `check_all_mainhud_bars_hidden()` (true only
when psy/stamina/health bars are all hidden *and* radiation is 0) and hides
the background after `DYNAHUD_MAIN_HUD_BG_AUTOHIDE_TIMEOUT` (default 5s) of
all bars being hidden, or shows it immediately when any bar needs to appear.

## BHS limb-health HUD (the "GAMMA BHS" bars)

The bars themselves are drawn by `zzz_player_injuries.script`'s `HUDUpdate()`
based on a single variable, `show_hud_type`, which **only that script reads**
but which the Main engine writes:

- `show_hud_type = 0` → hidden
- `show_hud_type = 1` → graphical mode only shows the colored background bars (no foreground)
- `show_hud_type = 2` → fully shown (text or graphical, per `TEXT_BASED_PATCH` MCM option)

A second variable, `healthstatus` (bool), is a master kill-switch checked
alongside `show_hud_type` in every render branch.

Dynahud's engine (`zzzz_dynahud.script`) decides the *value* of
`show_hud_type` via `dynahud_dynamic_bhs_hud_update()` (`:1579`), called every
~1s when `DYNAHUD_DYNAMIC_BHS_HUD_AUTOHIDE` is on:

```
every DYNAHUD_DYNAMIC_BHS_HUD_UPDATE_TICK (default 1s):
  check_limbs_fully_healed()   -- recomputes limbs_fully_healed from current HP
  if any limb injured AND not dismissed AND not always_hide():
      show_hud_type = 2   (show)
  else if still hidden-eligible after DYNAHUD_DYNAMIC_BHS_HUD_UPDATE_HIDE_TIMEOUT (default 10s):
      show_hud_type = 0   (hide)   -- skipped while inventory is open
```

Additional rules layered on top:
- **Dismiss hotkey** (default `Ctrl+H`, configurable) — holding it for 0.5s
  (`create_dismiss_bhs_event`) force-hides the HUD and sets
  `bhs_hud_dismissed = true`, which suppresses auto-show until either the
  injury state changes or `DYNAHUD_DYNAMIC_BHS_HUD_DISMISS_TIMEOUT` (default
  5 min) elapses (`dynahud_bhs_hud_dismiss_update`). Dismissing is blocked
  while seriously injured unless `DYNAHUD_DYNAMIC_BHS_HUD_DISMISS_FORCE` is on.
- **`always_hide()`** — if `DYNAHUD_DYNAMIC_BHS_HUD_ALWAYS_HIDE` is enabled,
  the HUD is suppressed unless the player is "seriously injured" (any limb
  below a hardcoded HP floor: head/torso < 4, arms/legs < 3 —
  `is_serious_injury()`), in which case it still shows unless
  `DISMISS_FORCE` is also set.
- **Inventory open/close** (`ActorMenu_on_mode_changed`) — opening the
  inventory always forces `show_hud_type = 2` (so you can see your limbs
  while triaging); closing it restores either `0` (dynamic mode, if limbs
  are healed or the HUD was dismissed) or whatever the user's manual
  preference was (`dynahud_pref_hud_type`, toggled by plain `H` without the
  modifier — see `dynahud_bhs_hud_switcher()`), if dynamic mode is off.
- **Static vs dynamic mode** — `dynahud_pref_hud_type` (`0` static-off /
  `2` static-on) is the user's manual override via the bare `H` key; the
  dynamic logic above only runs when the user hasn't pinned the HUD to
  always-on (`dynahud_dynamic_bhs_hud_on == false`).

Within a single visible frame, `zzz_player_injuries.lua`'s own `ParamBar()`
helper additionally hides/shows the *background* strip of each bar
independently from its *foreground* fill — background only when
`show_hud_type == 1`, foreground whenever `show_hud_type >= 1` (with a 50ms
debounce after a mode switch, `show_hud_change_time`, to avoid a one-frame
flash of stale data).

## Minimap

`dynahud_minimap_controller` (logic at `zzzz_dynahud.script:~750-870`) toggles
via `show_minimap(true/false)`, which sets `UIZoneMap.disabled` and
`ui_options.set("video/hud/show_minimap", ...)`. Triggers, each independently
togglable in MCM:

- **Hide when a weapon/PDA is equipped** (`DYNAHUD_DYNAMIC_MINIMAP_HIDE`) —
  fires the instant a weapon is raised or the PDA opens.
- **Show when the weapon is lowered** (`DYNAHUD_DYNAMIC_MINIMAP_SHOW_ON_WPN_LOWERED`)
  — shows immediately on lowering, hides immediately on raising again (with a
  short delayed-hide grace period if the player was sprinting).
- **Show while sprinting** (`DYNAHUD_DYNAMIC_MINIMAP_SHOW_ON_ACTOR_SPRINT`) —
  only after `DYNAHUD_DYNAMIC_MINIMAP_SHOW_ON_WPN_LOWERED_TIMEOUT` (default
  1s) of continuous sprinting.
- **Hide on PDA** (`DYNAHUD_DYNAMIC_MINIMAP_HIDE_ON_PDA`).
- **Autoshow after unequip** — once a weapon/PDA is put away, a token is
  armed and the minimap reappears after `DYNAHUD_DYNAMIC_MINIMAP_AUTOHIDE_TIMEOUT`
  (default 5s), gated by `DYNAHUD_DYNAMIC_MINIMAP_SHOW`.

## Status icons (buffs/debuffs row)

`status_icons_controller()` (`:1266`) calls `actor_status.activate_hud()` /
`deactivate_hud()`. Hidden once the main HUD background has been hidden for
`DYNAHUD_ICONS_HUD_AUTOHIDE_TIMEOUT` (default 20s) — unless a tracked icon's
timer is about to expire (`DYNAHUD_ICONS_HUD_TIMERS_EXPIRING` window), which
keeps it visible. Re-shown immediately if the main HUD background reappears,
or briefly previewed (`DYNAHUD_ICONS_HUD_PREVIEW_TIME`) on certain triggers
(item use, inventory close) via `show_status_icons()`.

## Weapon/ammo HUD (ammo counter, weapon icon, firemode indicator)

`hide_ammo_hud()` / `show_ammo_hud()` (`:962`/`:978`) call
`ui_show_cur_ammo()`, `ui_show_weapon_icon()`, `show_firemode_gui()`, and (if
present) `ui_bartgac_mcm.BGAC_ON/OFF()` for Bart's Ammo Counter. Shown on
firing, reload, or ammo-check (`update_shooting_tg()`), and on weapon-zoom-in
if `DYNAHUD_DYNAMIC_WEAPON_HUD_AIM_SHOW` is set; auto-hidden by
`autohide_ammo_hud()` after `DYNAHUD_DYNAMIC_WEAPON_HUD_AUTOHIDE_TIMEOUT`
(default 5s) of inactivity, or immediately on zoom-out if
`..._AIM_SHOW_QUICKHIDE` is set.

## Companion HUD

`update_companion_hud()` (`:2059`) shows it whenever any companion squad is
"in danger" (`is_companions_squad_in_danger()` — in combat, or farther than
`DYNAHUD_COMPANION_SAFE_DISTANCE` if distance-checking is enabled) via
`axr_companions.activate_hud()`/`deactivate_hud()`, with a preview window on
init so it isn't hidden the instant you spawn.

## Cold system HUD

`cold_system_update()` (`:1369`) shows the cold HUD (`ui_mcm.set("cold_system/hud", true)`)
once accumulated cold passes `DYNAHUD_DYNAMIC_COLD_SYSTEM_CRITICAL_THRESHOLD`,
or transiently at each `DYNAHUD_DYNAMIC_COLD_SYSTEM_BREAKPOINT` interval while
cold is rising past the safe threshold, and optionally stays visible
continuously while cold is decreasing (`..._SHOW_RECOVERY`).
