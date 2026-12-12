# Changelog

## 1.4.4

VR only. Flat-screen behaviour is unchanged.

### Changed

- **Steps aside for KKS_VR in the H scene.** That mod brings its own H-scene POV and head hiding,
  and running both means two systems fighting over the camera and over the head renderers. While
  the H scene is loaded and KKS_VR is installed, PerspectiveX's VR support is off: no VR POV, no
  rig placement, no controller mapping, no rotation-follow button. Outside the H scene nothing
  changes - KKS_VR has no POV there, so PerspectiveX's is the only one and stays available.
  Pressing the POV key while a VR rig is running in that state now refuses with a log line instead
  of entering a POV you cannot see (which would have moved nothing but still hidden the head).
  Flat-screen play is untouched, and the standalone Main Game VR plugin is not affected.

## 1.4.3

VR only. Flat-screen behaviour is unchanged.

### Fixed

- **Entering POV from a dragged world put your view in the wrong place.** Entry alignment only
  turned you around the vertical axis; pitch and roll were inherited from however you had dragged
  the world, so you could end up looking up at her chin or down at her collarbone instead of
  along her face. Entry now aligns the full 3D orientation to her head, so no matter what you did
  to the world before, you come out looking exactly where she looks. This also fixes the head
  sometimes not hiding: the hide test needs your view within about 53 degrees of her face, and an
  inherited pitch could push it just past that (`dot` stuck at 0.596 instead of 0.6).

- **The camera crept upward every time you re-entered POV.** The saved pose was measured from the
  head bone but restored from the eye position, and the two are about 10 cm apart, so each
  enter/exit cycle added that gap again until it crossed the 30 cm threshold where the head comes
  back. Both ends now use the same reference and repeated entry no longer moves you at all.

- **The view rolled a little further on every entry with an animated character.** The saved angle
  was measured against her head rotation at the moment you *left* but restored against it at the
  moment you *entered*. With a head that is moving - idle, talking, an H scene - those differ, and
  the difference was added to your saved angle every cycle: press the POV key often enough and the
  view slowly rotates about itself and ends up facing backwards, then keeps going round. The
  reference is now the head rotation captured when the view was aligned, so entry is idempotent.
  A completely still character never showed this, which is why it took a while to find.

### Added

- **Per-character pose memory.** Adjust the angle or distance while in POV, leave, and pressing
  the POV key again puts you back exactly where you left it - stored relative to her head, so it
  still follows her when she turns or changes pose. Each character keeps its own, so switching
  back and forth no longer drags one character's adjustment onto another. Walking into a head and
  switching characters always align to her face and ignore the memory; the roll-reset key clears
  the current character's memory.

- **`VR -> Leave POV by moving your real headset out` (on by default).** Off means only the POV
  key leaves POV. Moving your headset away then keeps POV running, the animation still tracked
  and her head shown again, exactly like dragging the world out of her head.

### Changed

- **The POV key returns you to where you entered, unless you really walked away.** Dragging the
  world around inside her head no longer moves the spot you return to; only taking the headset
  more than 30 cm out does. Drag out and back in and the entry spot is restored.

- **Defaults tuned for new installs.** VR forward offset 0, VR near clip plane 0 (leave the VR
  mod's own setting alone), Studio head hiding on, controller touchpad-left mapped to Backspace.

- **Less garbage per frame.** The VR-mod POV check no longer boxes a `bool` every frame, and head
  hiding no longer allocates a renderer array on every rescan. No behaviour change.

### Notes

- Existing `bucky.kk.perspectivex.cfg` files keep their current values - the new defaults only
  apply to fresh installs. The old `Leave POV by moving your head out` key is no longer read and
  can be deleted from the file.
- Pose memory lives in RAM only. It is cleared when the game restarts or the scene changes.

## 1.4.2

VR only. Flat-screen behaviour is unchanged.

### Fixed

- **The head vanished during a kiss.** POV entry only looked at distance, so a character leaning
  in for a kiss pushed her head into the headset and teleported you into POV mid-kiss. Entry now
  also requires the headset to face roughly the same way as the character (`dot > 0.6`, about
  53 degrees), the same test `KKCharaStudioVR` uses for its head hiding. Coming in from behind
  still works; coming in from the front no longer triggers, which also stops a close look at a
  face, or at the back of a head, from grabbing the view.

- **The head came back too early after dragging the world out.** One 30 cm threshold was doing
  both jobs, so dragging back in hid the head while you were still 20 cm away. Hiding again now
  needs the 9 cm entry radius, so the round trip behaves like the original entry.

- **Re-hiding ignored facing.** After a drag-out the in-POV re-hide path only checked distance,
  so a kiss hid the head again. It now applies the same facing test.

- **Head hiding could stick.** While still in POV the head renderers were never re-enabled, so
  leaving the head left it invisible until POV was exited. They are now restored as soon as the
  headset is clearly outside the head.

### Changed

- **VR controller mapping now runs only in Studio, and in the main game only while an H scene is
  loaded.** `KK_MainGameVR` maps controller buttons to keys in the main game itself, and two
  plugins sending a key for the same physical button means one press fires two different keys
  (its `2` toggles the game's own look tracking, ours sends Backspace). Studio is unaffected
  because the Studio VR plugins have no mapping of their own.

### Notes

- No new settings, no config migration. Existing `bucky.kk.perspectivex.cfg` keeps working.
- The two thresholds in VR are now: head shown beyond 30 cm, head hidden again inside 9 cm
  **and** facing the same way.
- Entering POV from the front no longer triggers. If you preferred that, the POV hotkey
  (Backspace by default) still enters from any angle.
