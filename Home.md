<head></head><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">VR Object Sorting Research Project — Wiki</h1><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Overview</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">This project is a Unity-based VR experiment investigating whether visual realism affects object recognition and categorization performance. Participants sort objects into labeled bins in VR. The study compares<span class="Apple-converted-space"> </span><strong>realistic (high-fidelity)</strong>vs<span class="Apple-converted-space"> </span><strong>low-poly</strong><span class="Apple-converted-space"> </span>versions of everyday objects, measuring sorting accuracy and reaction time per object.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><strong>Research Hypothesis:</strong><span class="Apple-converted-space"> </span>Visual realism in VR may either improve recognition and categorization speed, or increase cognitive load and hinder performance compared to low-poly models.</p><blockquote style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><p><strong>Study Scope:</strong><span class="Apple-converted-space"> </span>This is a<span class="Apple-converted-space"> </span><strong>pilot study</strong>. Due to timeline constraints (single semester), the sample size is approximately 5–6 participants and results should be treated as preliminary findings. Limitations around model visual similarity and sample size are documented in the thesis writeup.</p></blockquote><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><strong>Platform:</strong><span class="Apple-converted-space"> </span>Meta Quest 3<br><strong>Engine:</strong><span class="Apple-converted-space"> </span>Unity 6 (6000.4.0f1)<br><strong>Input System:</strong><span class="Apple-converted-space"> </span>Unity XR Interaction Toolkit + OpenXR</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Current Project Status (April 2026)</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">What's Working ✅</h3><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li>App builds and deploys to Meta Quest 3</li><li>Participant ID loads from<span class="Apple-converted-space"> </span><code>participant.txt</code><span class="Apple-converted-space"> </span>file pushed via ADB</li><li>Objects spawn one at a time, can be grabbed and placed in bins</li><li>Correct/incorrect placement detected and logged</li><li>CSV saves to headset storage with timestamp in filename</li><li>Scene transitions: Warm UP → Environment</li><li>ADB workflow for participant sessions established</li></ul><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Known Limitations ⚠️</h3><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li>Realistic and low-poly models are visually more similar than intended — addressed as a limitation in the thesis</li><li>No in-app training scene — replaced with verbal instructions before each session</li><li>Occasional object spawning inconsistencies with complex multi-part models — mitigated by reducing object set to stable models</li><li>Small sample size (~5–6 participants) — study framed as pilot</li><li>Participant ID must be pushed via ADB before each session (no in-headset input)</li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Scene Structure</h2><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><code>Warm UP (Scene 0) → Environment (Scene 1)
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Warm UP Scene</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Uses primitive shapes (sphere, cube) to warm up participants before the main task. No meaningful data is recorded here — this scene exists to familiarise participants with the VR controls.</p><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Environment Scene</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">The main experiment scene with realistic and low-poly versions of everyday objects across three categories:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li><strong>Food</strong><span class="Apple-converted-space"> </span>— apple, banana, orange etc.</li><li><strong>Kitchen</strong><span class="Apple-converted-space"> </span>— plates, mugs, bowls</li><li><strong>Tools</strong><span class="Apple-converted-space"> </span>— wrench, scissors, screwdriver</li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Participants sort each object into the correct category bin. All placements are logged.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Scripts Overview</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">TrialTimer.cs</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Tracks total session elapsed time. Starts on participant's first grab, stops when all objects are placed.</p>
Method | Description
-- | --
StartTimer() | Starts the clock. Fires only once due to guard.
StopTimer() | Stops the clock.
GetStartTime() | Returns start time for elapsed calculations.

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Data Flow</h2><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><code>Scene Loads
    │
    ▼
ObjectSpawner.Start() → instantiates first prefab
    │
    ▼
TrialManager.ObjectSpawned() → stamps spawn time
    │
    ▼
[Participant grabs object] → TrialTimer.StartTimer() (fires once)
    │
    ▼
[Participant places object in bin] → BinDetector.OnTriggerEnter()
    │
    ├── TrialManager.ObjectPlaced() → DataLogger.LogPlacement()
    │       └── if last object → SaveFile() + LoadScene(nextScene)
    ├── Destroy(object)
    └── ObjectSpawner.SpawnNext() [after 0.5s delay]
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Project Settings (Required)</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><strong>Player Settings:</strong></p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li>Scripting Backend: IL2CPP</li><li>Target Architecture: ARM64</li><li>Minimum API Level: Android 10 (API 29)</li><li>Package Name:<span class="Apple-converted-space"> </span><code>com.shaniabrown.ResearchVR</code></li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><strong>XR Settings:</strong></p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li>Android tab: OpenXR checked</li><li>Meta Quest Support enabled</li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Development Roadmap</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Completed ✅</h3><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li>XR rig, bins, table, floor setup</li><li>TrialTimer, TrialManager, BinDetector, SortableObject, ObjectSpawner, DataLogger</li><li>Participant ID system via ADB</li><li>Timestamped CSV output</li><li>Scene transition Warm UP → Environment</li><li>12 objects (6 realistic, 6 low-poly) across 3 categories</li><li>Full end-to-end test confirmed on Meta Quest 3</li></ul><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Not Implemented (Future Work)</h3><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li>In-app training scene (replaced with verbal instructions)</li><li>In-headset participant ID entry</li><li>Post-task questionnaire in-app</li><li>Counterbalanced condition order</li><li>More visually distinct realistic vs low-poly models</li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Resources</h2><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li><a href="https://docs.unity3d.com/6000.0/Documentation/Manual/">Unity Manual (Unity 6)</a></li><li><a href="https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@3.0/manual/index.html">XR Interaction Toolkit Docs</a></li><li><a href="https://developer.oculus.com/documentation/unity/unity-gs-overview/">Meta Quest Developer Setup</a></li><li><a href="https://developer.android.com/tools/adb">ADB Commands Reference</a></li><li><a href="https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html">Application.persistentDataPath</a></li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><em>Last updated: April 2026 — Full end-to-end build confirmed on Meta Quest 3. Pilot study ready for participants.</em></p># VR Object Sorting Research Project — Wiki

## Overview

This project is a Unity-based VR experiment investigating whether visual realism affects object recognition and categorization performance. Participants sort objects into labeled bins in VR. The study compares **realistic (high-fidelity)** vs **low-poly** versions of everyday objects, measuring sorting accuracy and reaction time per object.

**Research Hypothesis:** Visual realism in VR may either improve recognition and categorization speed, or increase cognitive load and hinder performance compared to low-poly models.

> **Study Scope:** This is a **pilot study**. Due to timeline constraints (single semester), the sample size is approximately 5–6 participants and results should be treated as preliminary findings. Limitations around model visual similarity and sample size are documented in the thesis writeup.

**Platform:** Meta Quest 3  
**Engine:** Unity 6 (6000.4.0f1)  
**Input System:** Unity XR Interaction Toolkit + OpenXR  

---

## Current Project Status (April 2026)

### What's Working ✅
- App builds and deploys to Meta Quest 3
- Participant ID loads from `participant.txt` file pushed via ADB
- Objects spawn one at a time, can be grabbed and placed in bins
- Correct/incorrect placement detected and logged
- CSV saves to headset storage with timestamp in filename
- Scene transitions: Warm UP → Environment
- ADB workflow for participant sessions established

### Known Limitations ⚠️
- Realistic and low-poly models are visually more similar than intended — addressed as a limitation in the thesis
- No in-app training scene — replaced with verbal instructions before each session
- Occasional object spawning inconsistencies with complex multi-part models — mitigated by reducing object set to stable models
- Small sample size (~5–6 participants) — study framed as pilot
- Participant ID must be pushed via ADB before each session (no in-headset input)

---

## Scene Structure

```
Warm UP (Scene 0) → Environment (Scene 1)
```

### Warm UP Scene
Uses primitive shapes (sphere, cube) to warm up participants before the main task. No meaningful data is recorded here — this scene exists to familiarise participants with the VR controls.

### Environment Scene
The main experiment scene with realistic and low-poly versions of everyday objects across three categories:
- **Food** — apple, banana, orange etc.
- **Kitchen** — plates, mugs, bowls
- **Tools** — wrench, scissors, screwdriver

Participants sort each object into the correct category bin. All placements are logged.

---

## Scripts Overview

### TrialTimer.cs
Tracks total session elapsed time. Starts on participant's first grab, stops when all objects are placed.

| Method | Description |
|--------|-------------|
| `StartTimer()` | Starts the clock. Fires only once due to guard. |
| `StopTimer()` | Stops the clock. |
| `GetStartTime()` | Returns start time for elapsed calculations. |

---

### TrialManager.cs
Central coordinator. Tracks placements, calculates timing, tells DataLogger what to record.

**Inspector fields:**
| Field | Description |
|-------|-------------|
| `timer` | Reference to TrialTimer |
| `dataLogger` | Reference to DataLogger |
| `participantID` | Overwritten at runtime from participant.txt |
| `totalObjects` | Must match number of prefabs in ObjectSpawner |
| `nextScene` | Scene to load when trial completes (leave blank for last scene) |
| `sceneLabel` | Label written to CSV — set to `"Warmup"` or `"Environment"` |

**Duplicate placement prevention:** Uses `lastPlacedObject` string to prevent multi-collider objects from triggering multiple placements for the same object.

---

### BinDetector.cs
Sits on each bin. Detects SortableObject trigger entry, checks correctness, reports to TrialManager, destroys object, spawns next.

**Setup:**
- Bin must have a Collider with **Is Trigger** checked
- `binName` must exactly match `correctBinName` on SortableObject (case-sensitive)
- Uses coroutine delay (0.5s) before spawning next object to prevent collision issues
- Only **one bin** needs the `spawner` reference — or all bins can have it with the duplicate prevention in TrialManager

---

### SortableObject.cs
Data component on every grabbable object. No logic — just fields read by BinDetector.

| Field | Example | Description |
|-------|---------|-------------|
| `objectName` | `"Apple"` | Logged to CSV |
| `correctBinName` | `"FoodBin"` | Must match bin's `binName` exactly |
| `realism` | `"Realistic"` / `"LowPoly"` | Condition label |

**Tag requirement:** Every object must have Unity Tag set to `SortableObject`.

---

### ObjectSpawner.cs
Manages ordered queue of objects. Instantiates one prefab at a time at the spawn point.

**Setup:**
- SpawnPoint must be positioned above table, away from all bin trigger zones
- All object prefabs must be in the Project as prefabs (not placed in scene)
- Populate `objectPrefabs` list in Inspector in desired trial order

---

### DataLogger.cs
Writes CSV to device storage. One row per placement.

**CSV structure:**
```
ParticipantID,ObjectName,BinPlaced,Correct,ObjectTime,SessionTime,Realism
P01,Real Plate,FoodBin,TRUE,3.21,3.21,Environment
P01,Lowpoly Apple,FoodBin,TRUE,5.44,8.65,Environment
```

**File location on Quest:**
```
/sdcard/Android/data/com.shaniabrown.ResearchVR/files/trial_data_[timestamp].csv
```

Files are timestamped so each session creates a new file — no overwriting.

---

## Participant Session Workflow

### Before each session:
```bash
# 1. Update participant ID
echo -n "P01" > "/Users/shaniabrown/Desktop/HP/Research Project/participant.txt"

# 2. Push to headset
adb push "/Users/shaniabrown/Desktop/HP/Research Project/participant.txt" /sdcard/Android/data/com.shaniabrown.ResearchVR/files/participant.txt

# 3. Launch app on headset (Unknown Sources → ResearchVR)
```

### Verbal instructions to give participant:
> "You'll see objects appear on the table in front of you one at a time. Use the trigger button to grab each object and place it in the bin you think it belongs in — Food, Kitchen, or Tools. You can reach out to grab objects or use the ray pointer from a distance. There's no time limit, just sort as naturally as you can."

### After each session:
```bash
# Pull all data files
adb pull /sdcard/Android/data/com.shaniabrown.ResearchVR/files/ "/Users/shaniabrown/Desktop/HP/Research Project/Data"
```

### Participant ID naming convention:
- `P01`, `P02`, `P03` etc. for real participants
- `TEST` or `DEMO` for test runs

---

## Build & Deploy

### Build steps:
1. Connect Quest via USB
2. File → Build Settings → confirm Warm UP is Scene 0, Environment is Scene 1
3. **Build and Run** → save APK to Desktop (NOT inside project folder)
4. App installs and launches automatically

### Common errors:
| Error | Fix |
|-------|-----|
| 999+ compiler errors | Close Unity → delete `Library/Bee` and `Library/il2cpp_cache` → reopen |
| Duplicate symbol errors | Check for duplicate .cs files: `grep -rl "class ObjectSpawner" Assets/` |
| App shows only skybox | Check XR Origin Tracking Origin Mode → set to Floor |
| Objects fall through table | Check table has Box Collider with Is Trigger unchecked |
| Participant ID shows DEFAULT | Push participant.txt BEFORE launching app, not after |
| iCloud sync issues | Right click project folder in Finder → Keep Downloaded |

---

## Data Flow

```
Scene Loads
    │
    ▼
ObjectSpawner.Start() → instantiates first prefab
    │
    ▼
TrialManager.ObjectSpawned() → stamps spawn time
    │
    ▼
[Participant grabs object] → TrialTimer.StartTimer() (fires once)
    │
    ▼
[Participant places object in bin] → BinDetector.OnTriggerEnter()
    │
    ├── TrialManager.ObjectPlaced() → DataLogger.LogPlacement()
    │       └── if last object → SaveFile() + LoadScene(nextScene)
    ├── Destroy(object)
    └── ObjectSpawner.SpawnNext() [after 0.5s delay]
```

---

## Project Settings (Required)

**Player Settings:**
- Scripting Backend: IL2CPP
- Target Architecture: ARM64
- Minimum API Level: Android 10 (API 29)
- Package Name: `com.shaniabrown.ResearchVR`

**XR Settings:**
- Android tab: OpenXR checked
- Meta Quest Support enabled

---

## Development Roadmap

### Completed ✅
- XR rig, bins, table, floor setup
- TrialTimer, TrialManager, BinDetector, SortableObject, ObjectSpawner, DataLogger
- Participant ID system via ADB
- Timestamped CSV output
- Scene transition Warm UP → Environment
- 12 objects (6 realistic, 6 low-poly) across 3 categories
- Full end-to-end test confirmed on Meta Quest 3

### Not Implemented (Future Work)
- In-app training scene (replaced with verbal instructions)
- In-headset participant ID entry
- Post-task questionnaire in-app
- Counterbalanced condition order
- More visually distinct realistic vs low-poly models

---

## Resources

- [[Unity Manual (Unity 6)](https://docs.unity3d.com/6000.0/Documentation/Manual/)](https://docs.unity3d.com/6000.0/Documentation/Manual/)
- [[XR Interaction Toolkit Docs](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@3.0/manual/index.html)](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@3.0/manual/index.html)
- [[Meta Quest Developer Setup](https://developer.oculus.com/documentation/unity/unity-gs-overview/)](https://developer.oculus.com/documentation/unity/unity-gs-overview/)
- [[ADB Commands Reference](https://developer.android.com/tools/adb)](https://developer.android.com/tools/adb)
- [[Application.persistentDataPath](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html)](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html)

---

*Last updated: April 2026 — Full end-to-end build confirmed on Meta Quest 3. Pilot study ready for participants.*