# VR Object Sorting Research Project — Wiki
 
## Overview
 
This project is a Unity-based VR experiment investigating whether visual realism affects object recognition and categorization performance. Participants sort objects into labeled bins in VR. The study compares **realistic (high-fidelity)** vs **low-poly** versions of everyday objects, measuring sorting accuracy and reaction time per object.
 
**Research Hypothesis:** Visual realism in VR may either improve recognition and categorization speed, or increase cognitive load and hinder performance compared to low-poly models.
 
**Platform:** Meta Quest 3  
**Engine:** Unity 6 (6000.4.0f1)  
**Input System:** Unity XR Interaction Toolkit + OpenXR  
 
---
 ## Scene Structure
 
The project uses a **warmup scene** built with primitive shapes (cube, sphere) to validate all logic before duplicating the scene with real 3D assets.
 
```
Warm UP (Scene)
├── Set Up
│   ├── Directional Light
│   ├── XR Origin (XR Rig)
│   ├── XR Interaction Manager
│   └── XR Interaction Simulator
├── Scene
│   ├── Area 1              ← Bin 1 (has BinDetector)
│   ├── Area 2              ← Bin 2 (has BinDetector)
│   ├── table
│   ├── floor
│   └── table labels
├── Text
│   ├── Cube Label
│   ├── Cube Label (1)
│   └── Timer Text          ← Displays session timer
├── Objects
│   ├── Cube Prefab         ← Spawned at runtime
│   └── Sphere Prefab       ← Spawned at runtime
└── Trial Objects
    ├── TrialTimer
    ├── TrialManager
    ├── ObjectSpawner
    └── DataLogger
```
 
---
 
## Scripts Overview
 
### TrialTimer.cs
 
**Purpose:** Tracks the total session elapsed time. Starts on the participant's first grab and stops when all objects have been placed.
 
**Key methods:**
| Method | Description |
|--------|-------------|
| `StartTimer()` | Starts the clock. Only fires once due to `trialStarted` guard. |
| `StopTimer()` | Stops the clock and logs total time to Console. |
| `ResetTimer()` | Resets all state for a new trial. |
| `GetStartTime()` | Returns the `startTime` float for elapsed calculations in TrialManager. |
 
**Important notes:**
- Uses `Time.time - startTime` rather than a running accumulator — this is reliable as long as the scene is not paused mid-trial.
- The `timerText` field must have a **TextMeshPro** component assigned in the Inspector with a font asset set, or the display will not update.
- `StartTimer()` is wired to the `SelectEntered` event on each object's **XR Grab Interactable** component so it fires automatically on first grab.
 
```csharp
// Temporary auto-start for Editor testing only — remove before final build
void Start() { StartTimer(); }
```
 
---
 
### TrialManager.cs
 
**Purpose:** The central coordinator. Tracks how many objects have been placed, calculates per-object time, and tells the DataLogger what to record. When all objects are placed it stops the timer and saves the CSV.
 
**Key fields (Inspector):**
| Field | Description |
|-------|-------------|
| `timer` | Reference to the TrialTimer component |
| `dataLogger` | Reference to the DataLogger component |
| `participantID` | String identifier for the current participant (e.g. "P01") |
| `totalObjects` | Must match the number of prefabs in ObjectSpawner's list |
 
**Key methods:**
| Method | Called by | Description |
|--------|-----------|-------------|
| `ObjectSpawned(string name)` | ObjectSpawner | Stamps the time a new object appeared |
| `ObjectPlaced(string obj, string bin, bool correct)` | BinDetector | Calculates object time, logs data, checks if trial is complete |
 
**Note:** `TrialManager` and `TrialTimer` are on **separate GameObjects** in the hierarchy, so the `timer` field must be manually dragged into the Inspector slot — `GetComponent<TrialTimer>()` will fail if they are not on the same GameObject.
 
---
 
### BinDetector.cs
 
**Purpose:** Sits on each bin (Area 1, Area 2). Detects when a `SortableObject` enters the trigger collider, determines if placement was correct, reports to TrialManager, destroys the object, and triggers the next spawn.
 
**Setup requirements:**
- The bin GameObject must have a **Collider** with **Is Trigger** checked
- `binName` must exactly match the `correctBinName` on the corresponding SortableObject (case-sensitive, no extra spaces)
- `trialManager` and `spawner` slots must be filled in the Inspector
 
**Correctness logic:**
```csharp
bool correct = (sortable.correctBinName == binName);
```
 
**Temporary keyboard test** (remove before final build):
```csharp
// Press T in Play mode to simulate a placement without grabbing
if (Keyboard.current.tKey.wasPressedThisFrame)
    trialManager.ObjectPlaced("TestObject", binName, true);
```
 
> ⚠️ Requires `using UnityEngine.InputSystem;` — the project uses the **New Input System**, not `UnityEngine.Input`.
 
---
 
### SortableObject.cs
 
**Purpose:** A data component attached to every grabbable object. Holds all the metadata the logging system needs. No logic — just fields read by BinDetector and ObjectSpawner.
 
**Fields:**
| Field | Example value | Description |
|-------|---------------|-------------|
| `objectName` | `"Apple"` | Display name logged to CSV |
| `correctBinName` | `"Area1"` | Must exactly match a BinDetector's `binName` |
| `realism` | `"Realistic"` / `"LowPoly"` / `"Warmup"` | Condition label for data analysis |
 
**Tag requirement:** Every object with this component must have its Unity Tag set to `SortableObject`. Create this tag via the Tag dropdown → Add Tag if it doesn't exist.
 
---
 
### ObjectSpawner.cs
 
**Purpose:** Manages the ordered queue of objects. Instantiates one prefab at a time at a designated spawn point. Called by BinDetector after each successful placement.
 
**Setup requirements:**
- Attach to the **Trial Objects** GameObject
- Create an empty GameObject called **SpawnPoint** and position it above the table. Drag it into the `spawnPoint` slot.
- Populate the `objectPrefabs` list in the Inspector with prefabs in the desired trial order
- Object prefabs must **not** exist in the scene at start — they live only in the Project as prefabs and are instantiated at runtime
 
**Flow:**
1. Scene loads → `Start()` calls `SpawnNext()`
2. First prefab instantiates at spawn point
3. `TrialManager.ObjectSpawned()` is called with the object's name
4. Participant places object in bin → BinDetector destroys it and calls `SpawnNext()`
5. Repeat until `currentIndex >= objectPrefabs.Count`
 
---
 
### DataLogger.cs
 
**Purpose:** Writes a CSV file to disk with one row per object placement. The file persists on the device after the session ends.
 
**CSV structure:**
```
ParticipantID,ObjectName,BinPlaced,Correct,ObjectTime,SessionTime,Realism
P01,Cube,Area1,True,2.34,2.34,Warmup
P01,Sphere,Area2,True,4.11,6.45,Warmup
```
 
**File location:**
- **Quest device:** `/sdcard/Android/data/com.[company].[appname]/files/trial_data.csv`
- **Unity Editor (Mac):** `/Users/[username]/Library/Application Support/[company]/[appname]/trial_data.csv`
- The exact path is printed to Console when the scene starts: `DataLogger initialized. Saving to: ...`
 
**Retrieving data from the Quest:**
```bash
adb pull /sdcard/Android/data/com.yourcompany.appname/files/trial_data.csv ~/Desktop/
```
 
**Notes:**
- `SaveFile()` is called automatically via `OnApplicationQuit()` as a safety net
- It is also called explicitly by `TrialManager` when the last object is placed
- Data is held in a `StringBuilder` during the session and written all at once at save time
 
---
 
## Data Flow Diagram
 
```
Scene Loads
    │
    ▼
ObjectSpawner.Start()
    │ Instantiates first object prefab
    ▼
TrialManager.ObjectSpawned(name)
    │ Stamps objectSpawnTime
    ▼
[Participant grabs object]
    │ XR Grab Interactable → SelectEntered event
    ▼
TrialTimer.StartTimer()          ← only fires once (guarded)
    │
    ▼
[Participant places object in bin]
    │ OnTriggerEnter fires on BinDetector
    ▼
BinDetector checks correctBinName == binName
    │
    ├── Calls TrialManager.ObjectPlaced(name, bin, correct)
    │       │ Calculates objectTime and sessionTime
    │       │ Calls DataLogger.LogPlacement(...)
    │       └── If last object → StopTimer() + SaveFile()
    │
    ├── Destroy(object)
    │
    └── ObjectSpawner.SpawnNext()
            │ Instantiates next prefab
            └── Loops back to TrialManager.ObjectSpawned()
```
 
---
 
## Scene Hierarchy
 
### Setting up a new bin
 
1. Create or select a GameObject to act as a bin
2. Add a **Box Collider** → check **Is Trigger**
3. Add Component → **BinDetector**
4. Set `binName` (e.g. `Area1`) — no spaces, exact case
5. Drag **TrialManager** into the `trialManager` slot
6. Drag the **Trial Objects** GameObject into the `spawner` slot
 
### Setting up a new sortable object prefab
 
1. Create the GameObject in the scene with a mesh and collider
2. Add Component → **SortableObject** — fill in all three fields
3. Add Component → **XR Grab Interactable**
4. On XR Grab Interactable, scroll to **Events → SelectEntered** → `+` → drag TrialTimer → select `StartTimer()`
5. Set the **Tag** to `SortableObject` (create it first if needed)
6. Drag the GameObject from Hierarchy into the **Project window** to create a prefab
7. Delete the original from the scene — it will be spawned at runtime
 
---
 
## How to Run a Session
 
1. Open Unity → open the **Warm UP** scene (or the duplicate with real assets)
2. Set the **Participant ID** on the TrialManager component in the Inspector (e.g. `P02`)
3. Connect the Quest via USB
4. File → Build Settings → **Build and Run**
5. Put the headset on the participant
6. Participant grabs and sorts objects — data logs automatically
7. When all objects are placed, the session ends and `trial_data.csv` is saved
8. Retrieve the CSV via ADB (see DataLogger section above)
 
> **Participant ID workflow** is currently set manually in the Inspector before each build/session. A future update will add an in-headset input panel so the researcher can enter the ID without a rebuild.
 
---
 
## Data Output
 
Each session produces a single CSV file. Example output:
 
```csv
ParticipantID,ObjectName,BinPlaced,Correct,ObjectTime,SessionTime,Realism
P01,Cube,Area1,True,3.21,3.21,Warmup
P01,Sphere,Area2,False,5.44,8.65,Warmup
```
 
**Column definitions:**
| Column | Type | Description |
|--------|------|-------------|
| `ParticipantID` | String | Set in TrialManager Inspector before session |
| `ObjectName` | String | From SortableObject.objectName |
| `BinPlaced` | String | Which bin the object was dropped in |
| `Correct` | Bool | Whether BinPlaced matched correctBinName |
| `ObjectTime` | Float (2dp) | Seconds from object spawn to placement |
| `SessionTime` | Float (2dp) | Seconds from first grab to this placement |
| `Realism` | String | `Realistic`, `LowPoly`, or `Warmup` |
 
---
 
## Build & Deploy to Quest
 
**Required Player Settings (Edit → Project Settings → Player):**
- Scripting Backend: **IL2CPP**
- Target Architecture: **ARM64** (only)
- Minimum API Level: **Android 10 (API 29)**
- Api Compatibility Level: **.NET Standard 2.1**
 
**Required XR Settings (Edit → Project Settings → XR Plug-in Management):**
- Android tab (robot icon): **OpenXR** checked
- Features: **Meta Quest Support** enabled
 
**Common build errors:**
| Error | Fix |
|-------|-----|
| `An item with the same key has already been added: mscorlib` | Delete `Library/`, `Temp/`, `obj/` folders. Ensure project path has no spaces. |
| `Select at least one supported Android CPU architecture` | Set Scripting Backend to IL2CPP first, then ARM64 becomes selectable. |
| `Failed to connect` in Console | Use Android Logcat package (Window → Analysis → Android Logcat) for more reliable device logging. |
 
> **Project path note:** Keep the project folder path free of spaces. Current path `/Desktop/HP/Research Project/` can cause IL2CPP failures. Recommended: `/Users/[name]/Documents/ResearchProject/`
 
---
 
## Development Roadmap
 
### Warmup Scene (In Progress)
- [x] Scene setup with XR rig, bins, table, floor
- [x] TrialTimer — session-level timing
- [x] TrialManager — placement tracking and coordination
- [x] BinDetector — trigger detection and correctness check
- [x] SortableObject — metadata component
- [x] ObjectSpawner — one object at a time queue
- [x] DataLogger — CSV output
- [ ] Fix objects falling through table (floor/table collider sizing)
- [ ] Participant ID input panel (in-headset, no rebuild required)
- [ ] Full on-device test with Quest 3
 
### Main Study Scene (Planned)
- [ ] Duplicate Warmup scene
- [ ] Replace primitive prefabs with realistic 3D object prefabs
- [ ] Duplicate again for low-poly condition
- [ ] Counterbalance condition order per participant
- [ ] Post-task questionnaire scene (cognitive load, presence/immersion ratings)
 
### Data & Analysis (Planned)
- [ ] Multi-session CSV naming (include participantID + timestamp in filename)
- [ ] Summary statistics export
- [ ] IRB compliance review of data handling
 
---
 
## Unity Resources
 
### Core Unity Docs
- [Unity Manual (Unity 6)](https://docs.unity3d.com/6000.0/Documentation/Manual/)
- [MonoBehaviour lifecycle (Awake, Start, Update order)](https://docs.unity3d.com/6000.0/Documentation/Manual/ExecutionOrder.html)
- [Physics — Colliders and Triggers](https://docs.unity3d.com/6000.0/Documentation/Manual/CollidersOverview.html)
- [Tags and Layers](https://docs.unity3d.com/6000.0/Documentation/Manual/Tags.html)
- [Prefabs](https://docs.unity3d.com/6000.0/Documentation/Manual/Prefabs.html)
- [Time.time vs Time.deltaTime](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Time-time.html)
 
### XR Interaction Toolkit
- [XR Interaction Toolkit Manual](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@3.0/manual/index.html)
- [XR Grab Interactable](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@3.0/manual/xr-grab-interactable.html)
- [XR Interaction Simulator](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@3.0/manual/xr-device-simulator-overview.html)
- [SelectEntered event (grab detection)](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@3.0/api/UnityEngine.XR.Interaction.Toolkit.Interactables.XRBaseInteractable.html)
 
### New Input System
- [Input System Package docs](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.7/manual/index.html)
- [Keyboard input in New Input System](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.7/manual/Keyboard.html)
- [Migration from old Input Manager](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.7/manual/Migration.html)
 
### TextMeshPro
- [TextMeshPro Getting Started](https://docs.unity3d.com/Packages/com.unity.textmeshpro@3.0/manual/index.html)
- [Import TMP Essential Resources](https://docs.unity3d.com/Packages/com.unity.textmeshpro@3.0/manual/FontAssetsCreator.html)
- [World-space text in VR](https://docs.unity3d.com/Packages/com.unity.textmeshpro@3.0/manual/TMPro_Component_Text.html)
 
### Android / Quest Build
- [Building for Android](https://docs.unity3d.com/6000.0/Documentation/Manual/android-building-your-app.html)
- [Meta Quest developer setup](https://developer.oculus.com/documentation/unity/unity-gs-overview/)
- [Android Logcat package](https://docs.unity3d.com/Packages/com.unity.mobile.android-logcat@1.4/manual/index.html)
- [ADB commands reference](https://developer.android.com/tools/adb)
 
### File I/O & Data
- [Application.persistentDataPath](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html)
- [System.IO.File.WriteAllText](https://learn.microsoft.com/en-us/dotnet/api/system.io.file.writealltext)
- [StringBuilder for CSV](https://learn.microsoft.com/en-us/dotnet/api/system.text.stringbuilder)
 
---
 
*Last updated: April 2026 — Warmup scene core loop complete and verified in Editor.*