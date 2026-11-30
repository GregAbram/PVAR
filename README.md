# PVAR

ParaView in shared AR. This is the [Locator](https://github.com/GregAbram/Locator)
with PVLink: geometry from ParaView, sent through a
[DataManager](https://github.com/GregAbram/DataManager), appears at a fixed
place in the room, the same place for every viewer on Quest 3 and iPhone. On
Quest you can also talk to ParaView: hold **X**, ask, and the new geometry
appears. [ABRAR](https://github.com/GregAbram/ABRAR) is its ABR counterpart,
showing the same data at the same place and size.

Unity 6000.3.10f1, with [edu.tacc.apriltags](https://github.com/GregAbram/AprilTags),
and PVLink's Unity package and the DataManager package from the DataManager
repository (pinned to one commit in `Packages/manifest.json`). For how the
pieces fit together, see `OVERVIEW.md` in the DataManager repository.

## Using it

1. Find the room as with Locator. On a Quest where the room was surveyed with
   Survey, that's automatic; otherwise scan the room code. Then look at two
   tags. The room's guides (status, tag markers, reference posts) hide a few
   seconds after it's anchored; **Y** brings them back.
2. Run a DataManager and send data to it from ParaView (DataManager user
   guide). PVAR follows the DataManager's current state. A room config or room
   code that names a DataManager ("host" or "host:port") is used; without one,
   PVAR joins the only DataManager it hears announcing on the network.
3. **Right thumbstick:**
   - **Left and right** step through time, for every app on the state. A
     flick moves one step, holding repeats, and stepping stops Play.
   - **Up and down** switch this headset to another state. A label below your
     line of sight names it, with its place among the states sorted by name
     ("GDA-bake, 2 of 5").

The other Quest controls come from the AprilTags package: **A** scans now,
**B** re-anchors, and the left trigger scans a room code. **X** forgets learned
tags, unless voice is on, which takes X over.

PVAR keeps what the DataManager sends in a store on the device
(`/sdcard/DataManager/store` on Quest, shared with ABRAR and the DataManager
example apps), and goes on showing it when the DataManager can't be reached; a
label says so. Only timesteps that have been shown are kept, so play a bake
through once while connected to keep all of it. On Quest the app needs All
files access for that store and for the shared room, once per install:

```bash
adb shell appops set edu.utexas.tacc.pvar MANAGE_EXTERNAL_STORAGE allow
```

## Talking to ParaView (Quest)

Hold **X** and speak; release to send (at most 15 s). What was heard and the
reply show in a small label at the lower right of your view, and the reply is
spoken through the headset. Press X again to cut a spoken reply short.

The request goes to the voice server, `nli_server.py` in the
[PVBridge](https://github.com/GregAbram/PVBridge) repository. It transcribes
the audio, asks a language model, and drives the running ParaView through
pvbridge. ParaView's new geometry then reaches the headset through the
DataManager like any other data.

Voice is off unless the app finds `pvar_voice.json` in its files folder
(`/sdcard/Android/data/edu.utexas.tacc.pvar/files/`):

```json
{"service": "http://<voice server>:9030", "token": "<NLI_TOKEN>", "button": "X"}
```

`button` can be A, B, X or Y. The token is the server's `NLI_TOKEN`; keep
the file off shared drives. Put it on the headset with
`adb push pvar_voice.json /sdcard/Android/data/edu.utexas.tacc.pvar/files/`.
The app asks for microphone permission the first time.

## Where the data goes

`SimContainer` (under `Room`) is a 1 m cube at (0, 1.4, −2) in the room's
frame. With a room surveyed from a `room_base.json` (AprilTags 0.8), the
origin is on the floor below the reference tag, +X is to the right facing it
and +Z runs into its wall: the data's center is 1.4 m up and 2 m out from that
wall. PVLink's `MeshReceiver` fits the data's bounds into the cube, keeping
its proportions, and turns it so ParaView's +Z is up (`UpAxis`). To place the
data elsewhere, move or scale `SimContainer` in the scene.

## Building

Menu **Tools > PVAR**, or batchmode `PVARApp.BuildIOS` / `PVARApp.BuildQuest`
(see the Locator README). Bundle ID `edu.utexas.tacc.pvar`. New scenes get
their PVLink objects from `Assets/Editor/PVARContent.cs`. Quest builds use the
AprilTags package's rendering defaults (AprilTags README: Performance on
Quest).

The DataManager repository is private, so Unity needs your GitHub sign-in to
download its packages. After changing their pin, open the project in the
Editor once so it fetches them; a batch build run over ssh can't sign in.

## Scripts

| File | What it does |
|---|---|
| `Assets/Scripts/PVARDataManager.cs` | Points PVLink at the room's DataManager and caches it on the device. |
| `Assets/Scripts/PVARThumbstick.cs` | The Quest right thumbstick (time and state) and its label. |
| `Assets/Scripts/PVARVoice.cs` | Hold-to-talk: records, sends to the voice server, shows and plays the reply. |
| `Assets/Scripts/PVARStatusToggle.cs` | Hides the room's guides after anchoring; **Y** toggles them. |
| `Assets/Editor/PVARApp.cs` | App info and the build menu. |
| `Assets/Editor/PVARContent.cs` | What new scenes get: the `SimContainer` with PVLink's `MeshReceiver`, and the DataManager link. |
