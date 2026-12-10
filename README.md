# Wobble Boxing

Wobbly active-ragdoll boxing in the browser (three.js + Rapier physics), with a Pose Lab for making your own punches and styles.

**Play:** https://stickycoinz.github.io/wobble-boxing/  
**Pose Lab:** https://stickycoinz.github.io/wobble-boxing/poselab.html (or POSE LAB in the game menu)

Made for a PC with an Xbox controller or a keyboard. Chrome or Edge recommended.

## Play online with a friend (1v1)
Each of you plays on your own computer, with your own camera behind your own fighter.

1. Open the game, click **PLAY ONLINE**, and type your name.
2. One of you clicks **Host 1v1**. A 5-letter room code and an invite link appear. Send either one to your friend (**Copy link** / **Copy code**).
3. Your friend opens the link, or clicks **PLAY ONLINE**, types the code and clicks **Join**. Both names show in the player list.
4. The host clicks **Start**. Each of you picks **YOUR STYLE** (your own styles and Pose Lab punches go with you), then clicks **Ready**. The fight starts when both of you are ready.
5. After a fight: **REMATCH** (both press it), **BACK TO LOBBY**, or **LEAVE**.

Netcode notes: the host's computer runs the physics, and the guest sees the fight about 80 ms behind plus the ping. A brief connection hiccup shows as a short freeze and catch-up, not as lost punches. Keep the host's game tab in front: a hidden host tab pauses the fight. Connections go peer-to-peer through the public PeerJS broker. Very strict networks (some school or office Wi-Fi) may block them.

## December 8 impact update
- Online hit events preserve the punch-direction vector, restoring the guest's directional camera kick.
- Clean hits have a stronger, slightly longer camera kick; ordinary clean-hit shake is increased modestly. Blocked-hit feedback stays lighter.
- Default power-punch drive takes 5% longer. Quick-punch chaining and saved custom-punch timing remain unchanged.
- Standing punches briefly retain settled foot placement during the drive; walking, pivoting and balance corrections remain available.
- Automated checks pass for shared hit vectors and guest hold/release/push. Physical controller verification in a live online match is pending user testing.
- Both players should refresh before joining. Saved styles, punches and control preferences are not overwritten.

## December 8 audio and guest-control fixes
- Guest bumper holds and releases now reach the host, as does the two-bumper push. Held-arm state is included in snapshots; lost input releases the held arm. Both players should refresh before joining. Bumper layout provides hold-to-extend; Classic and keyboard retain hold-to-charge. Existing layout preferences are preserved.
- Reduced crowd level and the crowd rise while rocked. On impact, the entire crowd channel dips by 80% for 180 ms and then recovers smoothly, leaving space for the hit transient.
- Validation: six guest punch shapes tested through encoded input into host physics, hold/release and snapshot state, push and neutral-input release. Audio samples were decoded and measured; browser fight playback was exercised, but no subjective listening verdict is claimed.

## December 8 update
- All 12 built-in styles, latest player-controlled combos, lower extended-arm stamina cost, and closer solo/online camera.
- Between rounds, complete the corner mini-game, then both players can press Ready to skip the remaining rest. The timer still works if either player does not ready up.
- Rocking the opponent restores up to 8 stamina and flashes the attacker's meter, limited to once every 8 seconds and never above the stamina cap.
- 69 supplied sound clips are embedded in the game: impact variants, punch swishes, footsteps, ropes, crowd reactions, bells and knockdowns. Click or press a key to enable browser audio. Append ?sfx=0 for the older synthesized sounds, or ?sfxvol=0.7 to reduce sample volume.
- Existing browser-saved styles and Pose Lab edits are not migrated or overwritten.

Verified with two online clients on one PC: landed-punch rock flash on both clients and both-ready transition from the corner mini-game to round 2 before the rest timer expired. Separate-network latency was not tested. Automated checks cover the exact stamina gain/cap/cooldown, single-player ready gate, mini-game score gate, all 12 styles' combo timing and camera-relative controls.

## Default bumper controls
- Left stick: footwork; right stick: slip/duck/lean and choose punch shape at the button press.
- LB: lead hand; RB: rear hand. Center/up selects straight, sideways selects hook, down selects uppercut.
- LT: body modifier; RT: power modifier. B: guard; B + LT: low guard.
- Hold a bumper to leave the arm extended; release to recover. Both bumpers without RT push.
- D-pad left/right: pivot; R3: stance; Start: menu.

## Classic controls (optional layout)
Tap a punch button for a quick punch. Hold it to load a power shot (the whole body winds up) and release to throw.

**Xbox controller — Classic layout**
- Left stick: walk. Right stick: your head (down = deep duck, left / right = slip, up = lean in). RB = full duck
- Y: straight · X: hook · A: uppercut (lead hand; hold **RT** for the rear hand)
- Hold LB: body shot · LT: guard (you can still punch from it; LT + LB = low guard)
- D-pad left / right: pivot · R3: switch stance · Back: change style (not online) · Start: menu

**Keyboard**
- W A S D: walk · J: straight · K: hook · L: uppercut
- Hold Left Shift: rear hand · hold V: body shot · Space: guard
- Z / X: slip · R: lean in · F: duck · C: full duck · Q / E: pivot · T: stance
- H: controls overlay · Esc: menu · Backspace: restart (not online)

Player 2 on the same PC uses the arrows and the number pad. Press **H** in the game for the full list.

## Solo
1 Player vs CPU, 2 Players on one PC, or Watch CPU vs CPU. Win with 3 knockdowns.

---
Written from scratch. Libraries: three.js (MIT), Rapier (Apache-2.0), PeerJS (MIT); see THIRD_PARTY_NOTICES.md.

## December 8 current articulated build
- Publishes the current articulated-body test, with the faster punch release, grounded-leg tracking, head-hook targeting and revised visual wrist alignment.
- Adds the supplied detailed left/right gloves and the fitted shorts while retaining all twelve built-in styles and existing controls.
- Glove Colors is available in the menu and Pose Lab. Each boxer slot has its own color; leather texture detail remains visible. Save gloves uses a separate local browser setting. Colors are not yet synchronized between online peers.
- Existing punches and style saves on this site remain in browser storage. Localhost saves do not automatically transfer to this site's separate browser storage.
- Game and editor were rebuilt together. Automated checks passed for all twelve styles' combo timing, guest held punches/releases/pushes, and independent glove-color persistence and bounded visual wrist rotation. This publish does not claim a new two-computer controller playtest.
- Facial cuts/swelling and replacement shorts assets are not part of this release.

## December 8 settings and endurance update
- Corrects the imported glove palm/back orientation and uses anatomical wrist references: inward guards for Classic and Peek-a-Boo, forward palms for Mummy, controlled punch pronation and return.
- Adds Settings with keyboard mappings for both players and remappable Bumper controller actions. Existing default controls remain unchanged; duplicate controller assignments swap actions. Legacy layouts and corner-minigame prompts retain their own mappings.
- Adds master mute and separate master, effects and crowd volume controls, including synthesized impact sounds, heartbeat, ringing and UI sounds. Settings use their own browser storage key.
- Fixes automatic idle bob/weave consuming stamina; improves regeneration and reduces power-punch cost and body-hit stamina penalties.
- Reduces accumulated head/body wear by 20% while retaining impact forces and counter/knockdown behavior.
- Includes the earlier twelve styles, combo and camera behavior, detailed glove colors and saved-profile support. Existing saved punches/styles are not migrated or overwritten.
- Validation: build, settings remap/audio-routing checks, twelve-style glove orientation and combo checks, guest hold/release/push checks, controlled endurance and durability tests. Visual inspections covered Classic, Peek-a-Boo and Mummy; no new two-computer controller playtest is claimed.

## December 8 punch-damage balance
- Lowers jab damage and accumulated head wear; closes the generic rocked-threshold bypass while retaining flurry and already-rocked finishing rules.
- Normal hooks and uppercuts deal 40% less damage and wear after caps. Existing counter situations retain previous damage. Normal heavy follow-ups have reduced finishing probability.
- Retains controls, saved profiles, punch paths and timing. Controlled hit comparisons cover all twelve styles; combo checks passed.
- Peek-a-Boo step-in/rising head-hook revisions are NOT included in this release; they remain separate local work.

## December 8 hook response and weighted steps
- Publishes the current local build: Peek-a-Boo head-hook step/rise and arc, without the extra windup delay; shorter Classic head-hook preparation. Jab/straight paths, controls and combo timing retained.
- Slows rapid foot stepping, extends planted holds and adjusts leg tracking and foot grip. These foot-only changes retain punch motor settings and the endurance update.
- Includes all twelve built-in styles, current jab/heavy-hit balance, settings, gloves and editor. Existing browser saves and storage keys are unchanged.
- Checks: 72 punch starts, twelve-style combos, guest holds/releases/pushes, endurance, controlled heavy-hit balance and build. Moving Classic CPU review registered lead/rear head-hook contacts. Foot metrics improved cadence and average planted speed in three tested styles, but do not establish that all visible floating is eliminated. Overall CPU durability remains a tuning issue; existing counters retain their previous damage.
- Supersedes the earlier note that Peek-a-Boo hook revisions were local-only. No new two-computer controller test is claimed.

## December 9 local-build publication
- Publishes the current 12-style build, including the previously local guard, whiff, exhaustion and durability fixes, controller focus/disconnect reset, and slower stepping.
- Foot planting now includes damped contact-point rotation and bounded downward settling; ordinary walking steps start from the actual foot position. Punch paths, motor gains, combos, damage/stamina settings and control mappings were not changed in this foot pass.
- Removes the torso/hips angle readout while retaining the existing torso movement and power hint.
- Landscape touch weave pad moved away from the centre; redundant head-control help hidden in short landscape views.
- Adds dedicated corner-game touch buttons with queued press edges, separate from combat controls. Cutman and mitt taps verified through the browser UI at 844x390. Physical tablet testing remains necessary; this does not introduce a new two-thumb movement/weave/punch scheme.
- Reviewed a new 24-second real-time Mummy-versus-CPU recording as sequential frames, including turns, contact and retreat. Foot settling is improved, not perfectly motionless under contact. Shared simulation checks cover Classic, Peek-a-Boo and Mummy release/retreat in both player slots; this release was not retested on a physical tablet or an actual 160 ms connection.
- Saved styles/punches are not migrated or overwritten. Both players should reload before joining an online match.
- Previous published version preserved at `backup/github-before-planted-feet-touch-2026-12-09` (24520a4).

## December 9 combined touch gestures
- Touch only: keep the left movement stick held while dragging from STR, HOOK or UPPER to slip/duck/lean with the right thumb. Releasing the button uses the existing punch release logic.
- Dragging across another punch button keeps the originally selected punch; gaps in the punch cluster weave without throwing.
- Weave carries for 180 ms between touches, then returns smoothly using elapsed time rather than frame count. Touch cancellation clears that gesture without releasing the movement finger.
- Controller and keyboard mappings, punch mechanics, stamina, and save storage are unchanged. Pose Lab is unchanged by this release.
- Verified through synthetic multi-touch browser events during the live fight, including button crossing, separate releases/cancellation and return to neutral. Physical tablet testing remains for the player.
- Previous published build preserved at `backup/github-before-combined-touch-2026-12-09` (fcb014e).

## December 9 online jitter recovery
- Corrects guest snapshot clock estimation: least-delayed packets have the largest host-minus-arrival offset. Delayed bursts no longer establish a persistently stale display clock.
- Bounds queued outgoing snapshots to roughly two snapshot sizes instead of 64 KB; reliable input and event delivery are retained.
- Online status includes host FPS, worst frame interval and outgoing queue size to distinguish host stalls from packet delay.
- Handles rejected pointer-lock promises and selects the supported PCF shadow mode directly.
- A controlled 600 ms packet-stall test recovered to 100 ms display age instead of 679 ms. Two real PeerJS clients with approximately 42 ms baseline RTT and recurring simulated delivery stalls received and executed guest straight/hook/upper inputs with movement and weave, returned to neutral, and delivered hit events. Physical devices and the Texas connection still need player testing; this is not proof that all reported lag is resolved.
- Punch mechanics, stamina, control mappings and save storage are unchanged. Temporary test hooks are excluded. Both players must reload before retesting.
- Previous published version preserved at `backup/github-before-online-jitter-fix-2026-12-09` (e1cb919).
