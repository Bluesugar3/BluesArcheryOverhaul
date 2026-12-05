# Quest headset checklist (for the build after 0.19.17)

Things that compile for Quest but have not been seen working on the headset yet. Tick each one off after a session on the
headset, with the PC game on the same server where it says so.

Before you start:

- Create the empty file `UserData/BluesArcheryOverhaul/quest-watch.txt` on the headset. Without it the `[Archery] Quest: reached:`
  lines below are not written. Delete it afterwards: it costs a little performance.
- Set `[Log] Level` to at least `Summary` in the headset's cfg, so the one-time sound line is logged.
- If a step crashes the game, the last lines of the headset's `MelonLoader/Latest.log` name where it happened. Keep that log.

## New in this build

- [ ] **Quiet sounds are quieter.** Sounds whose Volume setting is under 1 used to play at full volume on Quest. Try the
      Seeking Volley arrival (`[SeekLook] ArriveVolume` 0.5), a Shatter blast, the snap weight's let-go, and a Ricochet jump.
      Each should be clearly quieter than the same sound with its Volume at 1.
  - Log, once: `[Archery] Quest: reached: VolleyFx.PlayQuiet: AudioManager.PlaySoundEffectAt with no params (first quiet sound)`,
    then `[Archery] Sound: Quest quiet sounds: the first one played through the game's AudioManager (with a handle)`.
  - `NO handle` in that line, or the warning `Quest quiet sounds are off for this run`, means the sounds still play at
    full volume. Send me that line.
  - **If the game dies at the first quiet sound**, set `[Volley] QuestQuietSounds = false` in the headset's cfg. That puts
    the sounds back to full volume with no rebuild.
- [ ] **Sparks fade out.** Volley landings, Burst's sparks and Skyfall's landing sparks used to stop dead on Quest. They should
      now dim away over about a third of a second, as on PC. Look at a landing beside the PC game.
  - No log line is expected. The warning `has no _Color or _TintColor; Quest sparks end without fading` means the material
    did not take the fade. Send me that line.
  - Watch the frame rate in the first big landing (a full volley or Skyfall). The fade uses 7 small spark emitters instead
    of 1. They are made once, at the first spark or at Skyfall's warm-up.

## Carried over from the Quest port (still unproven)

- [ ] **`PickupDocker.OnPreDocked` patches run.** It is a one-line game method, so it may be inlined and the patch never
      called.
  - Quiver Gather: shoot an arrow, walk away and let it fly back to the quiver. The ghost arrow should fly in. Log:
    `[Archery] Quest: reached: PickupDocker.OnPreDocked (QuiverGather.ReturnGhost)`.
  - Auto Dock: draw from an empty string with Auto Dock owned. The arrow should land on the string. Log:
    `[Archery] Quest: reached: PickupDocker.OnPreDocked (AutoDock.Arriving)`.
  - If neither line ever shows, the patch is dead on Quest and needs a caller hooked instead.
  - Also watch for a crash right after the first dock: patching a one-line method can overwrite the code beside it.
- [ ] **Other one-line patch targets do not crash** on their first call: `BowString.OnShoot`, `ProfessionSkill.ReleaseEffect`
      (the Fill's glow, log `Fill: patch on ProfessionSkill.ReleaseEffect is live`), `Projectile.Shoot` (Holy Arrow),
      `Arrow.Shoot` (Steady, log `Steady: patch on ... is live`), `PlayerMessageDisplay.Display` (Skyfall's link: cast one
      Skyfall and check no `QSR_SKYFALL_` text shows on the headset).
- [ ] **`ImpactTool.ImpactorsPerCollider`** (Hits.cs): `foreach` over a game dictionary. Hit a creature with a Quickdraw 4
      line shot and a volley. No `Collection was modified` or other exception from `Hits` in the log.
- [ ] **Per-frame line and gradient allocations** (`Il.SetPositions`, `Il.SetKeys`): hold a Fill and a volley's shimmer for
      ten seconds with `[Timing] Enabled = true`. No growing frame time or garbage-collector hitches in the timing report.
- [ ] **The lock's cage** (`Il.SetPositionsEach`): lock Seeking Volley on a creature. The green cage should draw round it,
      without a crash.
- [ ] **`Il.Keep` growth**: it keeps one delegate per skill status. Play a long session (30 minutes or more of shooting) and
      check that the frame time does not creep up.
- [ ] **The Holy wind-up hum** plays on the headset (hold Holy Arrow). It makes the same kind of game call as the new
      quiet sounds, so if it works, the quiet-sound path is very likely safe too.
