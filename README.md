# Unofficial MetaHumanVR Studio
 A template for creating your own MetaHuman VR shows using Meta Quest Pro. Not affiliated or endorsed by Epic Games.

Requires the Meta XR plugin:
https://developer.oculus.com/downloads/package/unreal-engine-5-integration/

Download (blue button upper right) and then place either in your 5.2 Unreal Engine/Plugins folder or in the empty 'Plugins' folder.

In project, press Play in VR with your Meta Quest Pro active.

Press Spacebar to cycle the two cameras (control this in the modified Spectator Cam BP).

Tab to toggle on the Spectator Camera

1-9 change VR pixel density

J toggles hair strands or hair cards

0 cycles some quality settings


## Things to Try

1. **Add the Meta XR plugin as described above, then open `MetaHumanVR_Studio.uproject` in Unreal Engine 5.2** — the editor opens on the `Studio_Blue` map (`Content/Maps/Studio_Blue.umap`).
2. **Press Play in VR with a Meta Quest Pro active, then press `Space`** — the `CameraSwap` action fires and the view cycles between the two cameras that the modified Spectator Cam Blueprint controls (if no spectator view is showing, `Tab` toggles the Spectator Camera). Tilting the right thumbstick down, or a right-hand middle-finger pinch, does the same.
3. **Press `J`** — the `HairToggle` action switches the hair between strands and cards. The left controller's Y button and a left-hand middle-finger pinch are bound to it too.
4. **Open `Config/DefaultInput.ini` and search for `HairToggle`** — three `ActionMappings` lines appear, one each for the `J` key, the left controller's Y button and the left-hand middle pinch. `CameraSwap` is listed the same way, and the editor shows the same bindings under Project Settings, Input.

Here's a sample of when it was used: https://www.youtube.com/watch?v=-CTJRABULdI&t=4437s

First pass made by Alex Coulombe, but I'm sure hoping you do some neat stuff with it next.
