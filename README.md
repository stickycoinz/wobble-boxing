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

## Controls
Tap a punch button for a quick punch. Hold it to load a power shot (the whole body winds up) and release to throw.

**Xbox controller**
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
