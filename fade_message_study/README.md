# PDA fade-message implementation (extracted for study)

Source: `C:\Anomaly\tools\_unpacked\scripts\actor_menu.script`, unpacked from
`db\configs\scripts.db0` via `tools\db_unpacker.bat` / `converter.exe`.
Original functions: `set_fade_msg` (line 178) and `check_hud_fading_msg`
(line 265), vanilla Anomaly — not provided or overridden by any installed mod.

`fade_message.script` in this folder is the same logic with the HUD target
decoupled into a callback (`set_render_target`), so it isn't hardcoded to the
vanilla `"not_enough_money_mine"` custom-static. Everything else — the queue,
the envelope math, the pause handling — is unchanged.

## How it works

- `set_fade_msg(msg, tm, cl, snd)` pushes a message onto a FIFO queue
  (`msg_st`) and, if nothing is currently driving the fade loop, starts one
  via `CreateTimeEvent`.
- `check_hud_fading_msg()` is the per-tick driver. Each call:
  1. Optionally bails out if `is_blocked()` returns true (vanilla uses this
     to wait out actor dialogue), recording `msg_pause`.
  2. On first tick for a message, sets up a 3-phase envelope over the
     message's lifetime `tm`: 600ms fade-in, hold, 600ms fade-out
     (`msg_FI` / `msg_FO` mark the boundaries).
  3. Steps `msg_alpha` by `msg_step` (15) per tick toward 0 or 255 depending
     on which phase we're in, clamped to [0, 255].
  4. Calls `render_target.render(text, argb)` with the current alpha baked
     into the color via `GetARGB`.
  5. When the message's time is up, pops the queue; if more messages are
     queued it immediately starts the next one, otherwise it calls
     `render_target.clear()` and returns `true` to cancel the time-event.
- Resuming after a pause shifts `msg_tm` / `msg_FI` / `msg_FO` forward by the
  pause duration, so the message picks back up mid-fade rather than skipping
  ahead or restarting.

It's a generic alpha-ramp text fader with a queue — nothing here is actually
PDA-specific. The only PDA-flavored bit was *where* it wrote the text
(a specific HUD custom-static), which is why that part is now a callback.

## Reusing it elsewhere

Point it at any text control by wiring up a render target before calling
`set_fade_msg`:

```lua
set_render_target(
	function(text, argb)
		local hud = get_hud()
		if hud then
			hud:AddCustomStatic("my_fading_label", true)
			local wnd = hud:GetCustomStatic("my_fading_label"):wnd()
			wnd:TextControl():SetTextST(text)
			wnd:TextControl():SetTextColor(argb)
		end
	end,
	function()
		local hud = get_hud()
		if hud and hud:GetCustomStatic("my_fading_label") then
			hud:RemoveCustomStatic("my_fading_label")
		end
	end
)

set_fade_msg("Hello, Zone", 5, {R = 200, G = 60, B = 60}, "ui\\ui_pda_notify")
```

If you don't need the dialogue-pause behavior, leave `set_block_predicate`
unset — it defaults to "never blocked."

## Extending to non-text widgets (e.g. the BHS HUD)

`render(text, argb, alpha)` is fired every tick with the alpha value as a
plain number too, not just baked into `argb`. That matters because not every
widget wants the fade's own R/G/B — e.g. `184- Body Health System -
Grokitach`'s `zzz_player_injuries.script` picks its bar color from health
thresholds (`GetConditionFromFloat` -> red/yellow/green), and tints both
text (`wnd:TextControl():SetTextColor(...)`) and progress bars
(`barhandler:SetColor(...)`) with a full ARGB `D3DCOLOR` — alpha included.
Same `SetColor`/`GetARGB(a,r,g,b)` pattern as vanilla, just a different
target widget. So you can drive a BHS-style bar's *fade* while keeping
BHS's *own* color logic:

```lua
set_render_target(
	function(text, argb, alpha)
		local hud = get_hud()
		local cs = hud and hud:GetCustomStatic("body_health_system_text")
		if cs then
			-- keep BHS's own R/G/B (from health thresholds), just modulate alpha
			local r, g, b = 255, 255, 255 -- whatever BHS's own logic picked
			cs:wnd():TextControl():SetTextColor(GetARGB(alpha, r, g, b))
		end
	end,
	function() end
)
```

For a progress bar instead of text, swap `wnd():TextControl():SetTextColor`
for `barhandler:SetColor(GetARGB(alpha, r, g, b))` — same idea, different
widget handle. Nothing in the envelope/queue logic changes; only the last
line of the render callback differs per widget type.

This is not wired into any mod or the game's script VM — it's inert reference
code for study/copy-paste, not a drop-in `.script` for `gamedata/scripts`.
