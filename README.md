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
