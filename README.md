# WiCare Data Studio

WiCare captures real ESP32 CSI, camera video and manual ground truth into a
project folder you choose. You annotate the persisted video/CSI timeline and
export labeled data. The landing page is at `/`; sign in at `/care` for the
administrator, caregiver, and doctor assigned-room workspaces. Administrator
capture is at `/capture`; `/monitor` remains the local administrator model tool.
The old `/doctor` entry redirects to the assigned-room portal. Older operational
demo routes remain separate and require administrator access.

For everyday use open the existing `./Start-WiCare.ps1` launcher and choose
menu **5: Start WiCare**. The same menu prepares/reuses the optimized app and
starts acquisition without flashing receivers. `./Start-WiCare.ps1 -SkipFirmware`
is the direct-start form; `npm run local` is only an optional alias for it.
Do not use `npm run dev` for recording: development mode compiles routes on
demand and can reload the page when source files change. Save any recording
and close the old launcher before starting the optimized production launcher.

## New multi-room care setup

**Offline receiver updates:** double-click [Update-Receivers-Offline.cmd](Update-Receivers-Offline.cmd)
or choose **U** in the launcher. Connect receivers one at a time; the launcher identifies
each board and uses the saved phone/router firmware without downloading or rebuilding.
See the [short update instructions](OFFLINE_RECEIVER_UPDATE.md).

**Offline local access:** start `./Start-WiCare.ps1 -SkipFirmware`, connect all
users to the same Wi-Fi, and open **http://wicare.local:3000/care**. If the Wi-Fi
blocks local names, use the laptop IP URL printed by the launcher. No internet
is required after dependencies are installed. The launcher reuses an optimized
production build; all three care dashboards use tabs, dialogs and paginated
lists within one screen. See [offline setup](CARE_SYSTEM.md#offline-wi-fi-and-compact-workspace-2026-11-13).

For a guided private password prompt on Windows, run `./Setup-Care.ps1` in this
application folder. This provisions the current care portal; the older
`Setup-Doctor.ps1` only manages the retired single-room account store.

Run `node scripts/provision-care.mjs --username admin --name "Administrator" --role administrator`
locally in this application folder to create the first administrator with a
private password prompt. Sign in at `/care`. That administrator creates caregiver/doctor accounts, room and
patient-code assignments, and one room relay credential per laptop. Phone
hotspot or regular Wi-Fi router + ESP32-C5 acquisition uses launcher hardware configuration **3**.
The room laptop and its receivers join that room's hotspot; receivers do not
each need to create an access point.

Read [the complete setup and D-NLG design](CARE_SYSTEM.md) and
[the hotspot compatibility guide](firmware/wicare-idf/HOTSPOT.md).
Cross-hotspot delivery requires your reachable HTTPS central server and the
private room relay configuration. No external server has been deployed by this
update. Changing the sensing access point/source requires compatible baseline,
data and model validation; the existing fixed-three-receiver model must not
silently accept a different sensing link.

## Current combined model and doctor workflow

The three real Cosugian/UIC participant sessions have been combined for an
exploratory CNN/CNN-LSTM experiment. See the [combined results](reports/ml/combined-20261112/MODEL_CARD.md),
[PNG figures and prediction tables](reports/ml/combined-20261112/figures/),
[ML usage](ml/README.md), and [25 Hz preparation](ml/SAMPLING_RATES.md).
Held-person performance remains weak; the only fall annotation is P003's
fall simulation. These are research estimates requiring human confirmation.

The assigned-room notification center supports automatic urgent review delivery
and explicit caregiver requests. Doctors sign in, open requests, and acknowledge
them. Use [the current care setup guide](CARE_SYSTEM.md). The older
[single-room doctor guide](DOCTOR_PORTAL.md) documents the legacy implementation;
its accounts are not automatically imported into the new role registry.

For a doctor on a separate trusted LAN device, start the web server with:

```powershell
.\Start-WiCare.ps1 -SkipFirmware -AllowLanDoctor
```

Keep the laptop connected to the C5 sensing network. The current C5's four-client
limit accommodates three receivers and the laptop; use a second laptop network
connection/Ethernet to a trusted LAN for a separate doctor device. Open
`http://<laptop-LAN-IP>:3000/doctor`. This local HTTP setup needs HTTPS and broader
access controls before any wider deployment. The alert relay starts and stops
with the launcher, and saves pending doctor requests while browsers are closed.

After training a verified real-data candidate in a separate directory,
[Activate-WiCareModel.ps1](Activate-WiCareModel.ps1) preserves monitor history,
backs up replaced weights, and installs it for the **next** launcher start.
For example, the trained 25 Hz research candidate is installed with:

```powershell
.\Activate-WiCareModel.ps1 `
  -ModelDirectory .\ml\artifacts\25hz-candidate `
  -ReportDirectory .\reports\ml\combined-20261112-25hz
```

Save recordings and stop/restart the launcher so the new model service loads.
Its current held-person activity scores are weak and do not improve over the
50 Hz candidate on this small dataset. Hardware 25 Hz flashing and timestamp
verification are still required before using this model for new collection.

## Hardware configurations

The five requested configurations have source and launcher support under the
common **2.4 GHz / 20 MHz / 802.11n-compatible profile**:

| Menu configuration | Access point | Three receivers | Stimulus source |
| --- | --- | --- | --- |
| 1 | ESP32-C5 | Classic ESP32 | AP sends scheduled UDP packets to registered receivers |
| 2 | Phone hotspot | Classic ESP32 | Receivers request ICMP echo replies from the gateway |
| 3 | Phone hotspot | ESP32-C5 | Receivers request ICMP echo replies from the gateway |
| 4 | Classic ESP32 | ESP32-C5 | AP sends scheduled UDP packets to registered receivers |
| 5 | ESP32-C5 | Three additional ESP32-C5 boards | AP sends scheduled UDP packets to registered receivers |

These are **technically feasible profiles, not a claim that all five have been
physically verified**. See [firmware status](firmware/wicare-idf/README.md#verification-status).
C5 supports additional radio capabilities, but this implementation intentionally
uses 2.4 GHz for every profile. Phone hotspots must use WPA2-Personal, allow
client-to-client traffic and answer gateway pings. Some phones rate-limit or
block ICMP; those phones may provide connectivity but inadequate CSI stimulus.

The connected board was read from its bootloader on 2026-11-11:
**ESP32-C5 revision 1.0 on COM3**. This identifies the chip, not the exact
commercial module/flash-size variant. COM ports can change. CP2102/CP210x is
a USB bridge description and must never be used as the chip identity.

### Network versus sensing transmitter

An AP supplies association, DHCP and local network connectivity. A sensing
transmitter emits the packets whose channel estimates are measured at the
receiver. The native ESP32 AP firmware does both jobs. Receivers register with
the AP on UDP 4213; the AP targets up to three receiver IPs on UDP 4214 at a
nominal 50 Hz per receiver (configurable 5-100 Hz). Scheduling/send counts do not
prove delivered RF packet rate. Verify the actual CSI rate and loss/jitter.

```mermaid
flowchart LR
    AP["Phone or ESP32 access point"] -->|"Sensing packets: scheduled UDP or gateway ping replies"| RX["Receiver: CSI measured here"]
    RX -->|"CSI batches through AP; TCP 4211"| SERVICE["Laptop acquisition service"]
    SERVICE -->|"Local WebSocket 4212"| APP["Browser Data Studio"]
    APP --> DISK["Selected project folder"]
```

The laptop and receivers join the same AP. The laptop advertises discovery on
UDP 4210; each receiver opens a TCP stream to the laptop. The AP forwards those
packets and does not process the CSI records. The acquisition service persists
records before acknowledging them. USB is for flashing, serial diagnostics and
power; CSI uploads use Wi-Fi.

A dedicated ESP32 AP is a reasonable controlled pilot because its channel and
packet schedule are configurable. It shares its radio between sensing traffic
and uploads, so forwarding, delivered rate, loss and three-receiver loading
still need physical validation. It provides no internet/NAT and is not a
separate, interference-free sensing link. Download dependencies before joining
an isolated ESP32 network.

References: [Espressif SoftAP API](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/wifi.html),
[Espressif router-CSI example](https://github.com/espressif/esp-csi/tree/master/examples/get-started/csi_recv_router).

## One terminal menu for setup and startup

Run [Start-WiCare.ps1](Start-WiCare.ps1) from this checkout:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Start-WiCare.ps1 -Menu
```

Running it without options also opens the menu. It works from another working
directory when invoked by its full path. The execution-policy option affects
only that PowerShell process.

Prerequisites:

- Windows PowerShell 5.1+ or PowerShell 7.
- Node.js 20.9+ and npm for the desktop application.
- **ESP-IDF 6.1**, with the `esp32` and `esp32c5` toolchains and its Python
  environment, for the new firmware. Install this through Espressif's
  Installation Manager/VS Code setup; the launcher does not install the whole
  ESP-IDF SDK automatically. Existing PlatformIO alone cannot build the C5 code.
- Internet for the first npm/SDK downloads. It is not needed for local capture.
- Current Chrome/Edge, a camera, a USB **data** cable and a writable dataset folder.

The launcher discovers a compatible ESP-IDF installation from explicit options,
the active IDF environment or the local Espressif installer registry. If needed:

```powershell
.\Start-WiCare.ps1 -Menu -IdfPath C:\Users\hp\esp-idf -IdfToolsPath C:\Espressif
```

Use your actual SDK paths on another computer.

### Menu actions

| Action | What it does |
| --- | --- |
| G Easy setup | Detects the port, identifies the first board and asks T=transmitter/AP or R=receiver. Uses standard project settings; connect receivers one at a time and choose Done when finished. |
| 1 Select configuration | Selects one of the five rows; saves the plan locally without choosing boards by guesswork. |
| 2 Identify board | Automatically selects a single COM port; asks for a choice only when several are present. Probing resets the selected board but does not write flash. |
| 3 Configure Wi-Fi | Asks for Wi-Fi name/password; uses channel 6 and nominal 50 packets/second per receiver. |
| A Advanced Wi-Fi | Lets you change channel/rate for manual provisioning. Guided setup G always restores the standard project profile. |
| 4 Build/upload | Select AP or receiver slot 1/2/3 and COM port. Checks the chip, builds the role, rechecks the MAC, then uploads. |
| 5 Start desktop | Installs locked npm packages when needed, builds acquisition, starts both servers and opens Data Studio. |
| 6 Status/help | Shows ports, saved board assignments and live receiver rate/counters from acquisition. Does not start a capture. |
| 7 Build all | Builds classic/C5 receiver and AP variants without uploading. Without credentials these are build-only placeholder images. |
| 8 Evidence | Displays successful build/upload records. Upload is labeled physical validation pending. |
| 9 Remove old assignment | Removes only a local provisioning assignment. It does not erase or reflash the old board. |
| 0 Quit | Stops only the server process trees this launcher created. |

Credentials are saved in plaintext in ignored `.wicare-tools/network.h` and
embedded in the firmware; the password is not printed or stored in the plan
JSON. Do not share that header or firmware binaries containing credentials.
Private logs, per-role build directories and board/evidence files stay under
ignored `.wicare-tools/`.

**The uploader identifies actual silicon before selecting an image** and checks
the MAC again after a long build. A C5 cannot receive a classic image through
this flow. Each C5 receiver needs a unique logical slot (RX01/RX02/RX03); the
launcher rejects an already assigned slot belonging to a different MAC. Retire
or reflash an old board before reusing its slot.

### Easiest first setup: guided board sequence

Firmware compilation runs locally using the installed ESP-IDF tools. Internet
is needed for initial downloads or missing dependencies, not for each compiler
step. Classic ESP32 receivers share the saved receiver-1 build because each
gets its identity from its own MAC address. Later uploads check that local build
and compile only what changed. C5 receiver slots retain separate builds because
their RX01/RX02/RX03 identities are compiled into the firmware. AP and receiver
roles, different chips, and changed Wi-Fi settings may require separate or
updated builds. A running launcher keeps its loaded code until restarted.

Run the menu and choose **G**. The guided flow asks:

1. Connect the **first ESP32/ESP32-C5** by USB and press Enter. With only one
   serial device connected, its port is selected automatically. If no port is
   present, the launcher waits for one to appear; Q cancels. If several are
   present, the launcher selects a single newly appearing port when it has a
   previous port list to compare. Otherwise choose its list number or unplug
   unrelated boards. Chip/MAC checks still apply before any upload.
2. **Is this first board the transmitter/access point?** Choose **T** for
   transmitter/AP or **R** for receiver. With a phone hotspot, choose R.
3. Select a compatible configuration (Enter accepts the displayed default).
   Enter the Wi-Fi name/password, or reuse saved credentials. Channel and packet
   rate are automatic; no receiver-count question is needed.
4. If T was selected, upload the AP firmware to the first board and keep it
   powered. If R was selected, it becomes receiver 1; a separate ESP32 AP can
   be configured first if needed, or the phone supplies the network.
5. Connect **receiver 1**. After upload, press **D** for Done, or Enter to add
   another receiver (up to three). Keep completed boards powered from separate
   supplies when moving the USB cable. Each chip and MAC is checked before
   upload, even when different boards reuse the same COM number.
6. Join the shared network on the laptop and choose whether to start both
   servers. Verify actual receiving rates before recording.

**G builds and uploads firmware**; it is not a read-only questionnaire. You can
enter Q at a choice/connection prompt to stop before the next upload. Wrong
inputs are asked again. A missing port, wrong board or failed build/upload keeps
you on the current board step; successful earlier uploads are kept. Role
selection in the wizard does not imply that the new firmware has been physically
verified; the pending build/validation limits below still apply.

#### Why these settings are automatic

- **Channel 6** is the project's fixed 2.4 GHz AP channel. A phone hotspot
  controls its own channel. Channel 6 is a consistent starting point, not a
  guarantee of the least interference in every room.
- **50 packets/second per receiver** is the nominal stimulus schedule: packets
  provide opportunities for CSI measurements. Actual received CSI rate can be
  lower; check menu 6 before recording.
- **Receiver count** is simply the number of boards you finish uploading, up to
  three. The transmitter is separate and is never counted as receiver 1.

G reapplies channel 6 and rate 50 even if an older saved setup used channel 1
or rate 5. Reflash all affected boards so they share the profile. For a deliberate
experiment with other settings, use menu A followed by individual uploads in
menu 4. The laptop and every receiver must join the Wi-Fi name you entered.

### Manual first setup: ESP32-hosted network (configurations 1, 4 or 5)

1. While the laptop has internet, install the prerequisites above and download
   dependencies with menu 5 (then quit), or the setup-only command below.
2. Select configuration 1, 4 or 5 in menu 1.
3. Use menu 3 to enter the AP network name/password. Channel 6 and nominal
   rate 50 are automatic; menu A offers custom settings. AP and receivers must
   share the same settings.
4. Connect **only the intended board** with a USB data cable. Use menu 2 to
   identify it. Close serial monitors before uploading.
5. Menu 4: choose AP, select its COM port, and upload the matching chip image.
   Keep it powered. Do not flash an AP role onto a board you intend to keep as
   one of the three receivers.
6. Connect each receiver in turn. Menu 4: choose receiver 1, 2 or 3 and the correct
   COM port. The selected configuration determines the required receiver chip.
7. Join the new ESP32 Wi-Fi network on the laptop. “No internet” is expected;
   keep this network connected for collection. The AP normally uses 192.168.4.1.
8. Menu 5 starts WiCare. Allow Node.js through Windows Firewall for this trusted
   network if prompted. Menu 6 should show three distinct receivers with
   nonzero CSI rates; begin with one receiver during the initial validation.
9. Keep the AP and receivers at fixed positions with stable USB power.
   Internet is not forwarded by the AP.

### First setup: phone hotspot (configurations 2 or 3)

1. Set the phone's hotspot explicitly to **2.4 GHz**, WPA2-Personal; disable
   automatic band switching/client isolation where available.
2. Select configuration 2 or 3 in menu 1. Menu 3: enter the phone's exact hotspot
   SSID/password. Phone mode uses gateway ping replies; no AP image is flashed.
3. Identify and flash receiver slots 1/2/3 from menu 4.
4. Connect the laptop and receivers to the same hotspot; start servers with
   menu 5. Verify actual receiving rates with menu 6. If pings are blocked or
   heavily limited, use a different AP rather than treating association as
   usable CSI.
5. Keep phone/receivers/furniture fixed throughout baseline/activity pairs.

### Daily startup and command-line options

```powershell
# Start existing receivers and both servers without flashing.
.\Start-WiCare.ps1 -SkipFirmware

# Read-only checks; does not install, reset chips, flash or run servers.
.\Start-WiCare.ps1 -CheckOnly

# Desktop downloads/build only, no servers or firmware.
.\Start-WiCare.ps1 -SkipFirmware -SetupOnly

# Build every native chip/role without flashing.
.\Start-WiCare.ps1 -BuildAllFirmware

# Configure and flash an identified C5 AP for configuration 1; prepare desktop too.
.\Start-WiCare.ps1 -HardwareConfiguration 1 -ConfigureWifi -FlashAccessPoint -AccessPointPort COM3 -SetupOnly

# Configuration 3: flash three identified C5 receivers into distinct slots.
.\Start-WiCare.ps1 -HardwareConfiguration 3 -ConfigureWifi -FlashReceivers -ReceiverPort COM3,COM4,COM5 -SetupOnly

# Restore missing Node packages; do not change firmware.
.\Start-WiCare.ps1 -SkipFirmware -RepairDependencies

# Do not open another browser tab.
.\Start-WiCare.ps1 -SkipFirmware -NoBrowser
```

Use actual COM ports, not the example numbers. Keep the launcher open while its
servers run. Menu 0 or Ctrl+C stops its own servers. It never takes over/kills
pre-existing listeners; stop your old WiCare terminals first. Logs are in
`.wicare-tools/logs/<timestamp>/`. Camera/folder permissions and recording
remain manual. The helper does not change your phone band or laptop Wi-Fi.

## Collect an empty-room baseline

Use **Data Capture** at <http://localhost:3000>, not the operational demo.

1. Allow camera access for localhost. If denied, change the browser's site
   permission and click **Retry camera**. Camera readiness is required for the
   baseline too.
2. Click **Choose folder** and allow read/write access to an empty project folder.
3. Wait for **Acquisition service: CONNECTED**. In **Receiver diagnostics**, enable
   one receiver and confirm it is configured, connected and receiving real
   packets. Inspect its packet rate and diagnostic counters.
4. Select **Empty-room baseline**. Fill Annotator, Site, Room and Room
   configuration, including equipment placement. Set **Duration to at least
   2 minutes** for the initial quality run: Phase 1 warns below 110 seconds.
   Use your approved study duration for the actual corpus.
5. Remove people/moving objects, keep hotspot/receivers/furniture fixed, and tick
   **Confirm room is completely empty and static**.
6. Click **Start recording**. The planned duration is active time; pauses do not
   consume it. The app stops/saves at the target, or use **Stop & save**.
   Wait for saving to complete before closing the page.
7. Review **Last capture quality** and its reasons. Inspect saved raw streams
   and the quality report before collecting the main corpus. Explain retained
   warnings in research notes; do not silently treat a failed capture as good.

## Collect participant activities

1. Keep the same site, room configuration, hotspot/receiver positions and exact
   selected receiver ID set as the baseline.
   Baseline continuity issues such as signal gaps or packet loss appear as
   **Baseline quality warning** and do not block recording new CSI. They remain
   visible in the baseline's saved quality report for analysis review.
2. Select **Human activity** and its matching saved baseline.
3. Enter a participant code such as `P001` and a planned activity: Sitting,
   Standing or Walking. Planned activity is not a substitute for later
   time-range annotation of what actually happened.
4. Set duration and record each activity as its own dataset for the initial
   pilot. **Pause / Resume** excludes paused video/CSI from the active clock.
5. After **Stop & save**, enter **both independently measured HR and RR for every
   displayed minute**, then **Save HR / RR**. If unmeasured, use **Skip HR / RR**.
   Never enter guessed/example values as ground truth.
6. Check quality/files, then repeat according to the approved protocol.
   Recollect a baseline after changing the physical geometry.

## Annotate and export

1. Under **Recent sessions**, click **Annotate** on a human-activity dataset.
   If storage is unavailable, return to Data Capture and reconnect its original
   project folder. Annotation reloads persisted video and receiver streams.
2. Play/seek the video. Drag on the **Annotation selection track**, or enter
   **Start (s)** and **End (s)**.
3. Choose Participant, Activity, Posture, Movement level and Annotation confidence;
   add Notes if useful. Click **Create annotation**. Select an existing interval
   and use **Update annotation** to correct it.
4. Repeat for every period you intend to analyze. Unannotated periods remain
   blank in labeled CSV. Use observed labels and unknown/transition labels when
   appropriate; do not force the recording into the planned activity. Intervals
   must not overlap for the same participant.
5. Use **Split**, **Merge**, **Delete**, **Undo** and **Redo** as needed. Split uses
   the timeline cursor; merging requires compatible intervals.
6. Click **Save**, wait for the saved-revision message, **then Export**. Export
   writes a derived labeled CSV to the dataset's exports folder without
   rewriting raw CSI. Autosave exists, but explicitly save before exporting so
   export revision numbers match the saved document.
7. Reopen the dataset once to verify labels/video load. Back up the complete
   project folder after each collection session.

## Analyze recordings

Open <http://localhost:3000/analysis>, select/reconnect the project folder,
choose a participant dataset and linked baseline, then click **Load analysis**.
Choose a shared receiver and inspect quality, useful carriers and temporal
windows. HR/RR candidates appear only when spectral and quality checks pass;
they are experimental signal-analysis outputs, not validated physiological or
clinical inference. See [CSI_ANALYSIS.md](CSI_ANALYSIS.md) and
[the plain-language guide](CSI_ANALYSIS_PLAIN_LANGUAGE_GUIDE.md).

## Real-data model and caregiver monitor

### Real versus synthetic comparison and reliability update

[The comparison report](reports/cosugian-comparison/COMPARISON_REPORT.md) includes
PNG amplitude traces for P001/P002, direct synthetic comparisons, timing/coverage
diagnostics and model results. [The real-data lab bundle](reports/cosugian-lab/MODEL_CARD.md)
matches the synthetic report structure. Raw originals remain unchanged.

Queue overflow and bursty delivery were found in the logs; high-frequency
amplitude variation does not itself create missing CSV packets. Receiver firmware
source is updated to 0.2.1-native with TCP_NODELAY and queue/ACK telemetry, but
still requires building, flashing and a three-receiver acceptance run. New capture
and monitor gates expose sparse timing, missing tails and unavailable estimates.
See [the collection guide](CSI_CAPTURE_RELIABILITY.md).

The real training launcher now checks collection continuity before replacing
weights. Current historical Cosugian recordings fail that stricter gate. Keep
them for analysis; collect a new valid baseline and participant recordings into
a new real project. Explicit historical reproduction uses `-AllowSparseHistorical`.

### Synthetic testing workspace

The separate [synthetic laboratory](synthetic-lab/README.md) contains **500 virtual
participants**, all supported activities, posture/movement labels and generated
HR/RR references, with **three standard-format receiver CSVs per recording**.
The full generated cohort is under `synthetic-lab/data/cohort-500-v1/` (3.83 GB).
Use `synthetic-lab/data/preview-project/` for Data Studio's folder chooser.

```powershell
.\Start-Synthetic-Lab.ps1          # generated CSV replay, no hardware required
.\Start-Synthetic-Lab.ps1 -Live    # three real receiver inputs, synthetic-trained test models
```

Open **http://localhost:3000/synthetic**. The synthetic profile uses port 8766,
prominent test labels and its own weights/reports. It does not replace real-data
results. Run `Start-Synthetic-Lab.ps1 -TrainOnly` to retrain the simulation, and
continue using `Train-WiCare.ps1` for newly collected real recordings.

### Measured-data research models

The Cosugian recordings now have a reproducible CNN/CNN-LSTM training pipeline.
Use [the ML usage guide](ml/README.md) for startup/retraining,
[methods and manual calculations](ml/METHODS.md) for formulas and raw-slot
selection, and [the generated model card](reports/ml/MODEL_CARD.md) for actual
held-participant results. Open `/monitor` for the real inference integration;
older operational demo screens are separate. The updated launcher starts the
model process when its local weights/environment exist and stops that owned
process on quit. These models remain experimental and do not establish clinical
monitoring performance. HR/RR regression uses 14 eligible measured-CSI/reference
pairs; all 20 measured readings are retained. No fall classifier is trained.

The compact caregiver display includes optional review sounds. Under **Results**,
use **Download figures + CSV** for the saved Matplotlib figures, embeddings,
predictions, confusion matrices and false-positive/false-negative metrics.
The same [evaluation ZIP](reports/ml/wicare-evaluation.zip) is saved locally.

The annotation editor's **Fill gaps** adds reviewable proposals. Current participant
annotations were updated with versioned backups, while raw CSI remains unchanged.
See [annotation completion and missing CSI](reports/ml/ANNOTATION_AND_GAPS.md).

## Troubleshooting

| Symptom | Action |
| --- | --- |
| `next` not recognized | Stop old servers and run `-SkipFirmware -RepairDependencies`; an existing dependency folder can still be incomplete. |
| No compatible SDK | Install ESP-IDF 6.1 with both targets, or provide `-IdfPath` and `-IdfToolsPath`. |
| No COM port | USB data cable, correct bridge driver, another USB port. CP210x alone is not the ESP32 chip identity. |
| Unsupported/mismatched chip | Stop; select the correct configuration/board. Never force a C5/C3/S3 image onto a different chip. |
| Upload stuck connecting | Close monitors, check port; hold BOOT while connecting if your board requires it, then release. |
| NVS initialization error | Preserve serial output. Firmware does not silently erase existing NVS; investigate the partition/schema before erasing data. |
| Reboot loop: `ESP_ERR_INVALID_ARG` at `esp_wifi_set_protocol` | Older native firmware used an unsupported 2.4 GHz `11g + 11n` bitmap. The corrected source uses supported `11b + 11g + 11n`. Rebuild and upload to each affected classic receiver, then verify an IP address in serial logs. |
| Monitor checksum mismatch | The monitor's local ELF differs from the image on the board; this does not itself prove a failed flash. Use the build directory matching the uploaded image for reliable stack decoding. |
| `NO_AP_FOUND` / disconnect reason 201 | Check exact SSID, 2.4 GHz and WPA2. Wi-Fi channel 149 is 5 GHz; cellular 5G is a separate setting. |
| Credentials/configuration changed | Reflash AP and affected receivers; the change is not applied over the air. |
| Connected but no/low CSI | Check AP UDP registration/stimulus or phone gateway ping replies, BSSID/source, measured rate, invalid frames and gaps. |
| Same C5 slot twice | Use distinct RX01/RX02/RX03 assignments; retire/reflash an old board before removing its mapping. |
| Service connected, no receivers | Same local network; firewall; AP client isolation/forwarding; receiver serial logs and discovery UDP 4210. |
| Port already in use | Stop the old server terminal or use its running app. No duplicate services. |
| Camera unavailable | Grant camera permission for localhost in Chrome/Edge, close other camera apps, Retry camera. |
| Recording disabled | Writable project folder, camera permission, complete fields, 1-3 enabled connected/receiving receivers. |
| Baseline rejected | Exact room configuration and receiver ID set must match; preserve physical geometry too. |
| Annotation cannot save/export | Reconnect the original project folder from Data Capture and allow writing. |

Firmware logs are at 115200 baud. Use the ESP-IDF extension's Monitor command
with the selected COM port; close monitoring before another upload. Logs show
role, chip/SDK version, device identity, channel/BSSID, stimulus counts and
transport connection. Queue overflow, oversized or malformed CSI counters
invalidate a research run unless explicitly explained and excluded. These
firmware diagnostics are also retained as events in acquisition recovery logs.
They do not manufacture CSI frames or mark an idle receiver as receiving.

## Manual desktop setup and checks

The launcher is the recommended single entry point. Manual desktop commands:

```powershell
npm ci
npm ci --prefix acquisition-service
npm run acquisition:build
# Separate terminal windows:
npm run acquisition:start
npm run dev
```

Firmware build configuration and byte contract:
[firmware/wicare-idf/README.md](firmware/wicare-idf/README.md).
The original PlatformIO classic receiver is retained at
[firmware/wicare-csi-node/](firmware/wicare-csi-node/README.md); it has a different
CSI profile and does not register for the new AP's scheduled UDP stimulus.
Use the new native receivers for the configurations above.

Focused software checks:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File test/launcher-hardware.test.ps1
powershell.exe -NoProfile -ExecutionPolicy Bypass -File test/launcher-guided.test.ps1
npm run acquisition:test
```

These checks use fixtures/mocked flash calls and loopback transport; they are
not physical C5 evidence. Other optional developer checks:

```powershell
npm test
npx playwright install chromium
npm run test:e2e
npm run lint
npm run build
```

## Storage and verification limits

The selected project folder is authoritative for finalized datasets. Browser
storage holds the directory handle, lightweight metadata and video cache.
Datasets contain metadata, recording, raw per-device CSI, versioned annotations,
exports, logs and a manifest. Acquisition also retains recovery journals.

Native receivers explicitly request **LLTF, 8-bit I/Q**. C5's packed 12-bit,
HE/VHT and 5 GHz modes are not enabled by this firmware. Full raw bytes,
validity, source MAC and receive sequence metadata are preserved through the
v2 transport; they are not silently trimmed, padded or relabeled as another
chip's format. The synthetic 490-byte decoder check remains a transport check,
not a claim that LLTF8 hardware produces that layout.

Existing classic proof applies to the older PlatformIO receiver, not the newly
prepared native roles. Every new role needs an actual build, successful upload
and physical validation recorded separately. Three-receiver timing/clock drift,
forwarding, packet completeness and signal stability remain physical gates.
The experimental model concatenates features from the three receivers; it does
not reconstruct a coherent multi-antenna channel. Its actual held-person results
and limits are reported in [the model card](reports/ml/MODEL_CARD.md).

Browser video may still be WebM rather than the standardized MP4 contract.
Full physical capture/Annotation round trip, C5 byte-contract proof and paired
physiological validation remain open. See
[HARDWARE_INTEGRATION.md](HARDWARE_INTEGRATION.md),
[PHASE1_ESP32_C5_VALIDATION.md](PHASE1_ESP32_C5_VALIDATION.md) and
[firmware verification status](firmware/wicare-idf/README.md#verification-status).

The separate <http://localhost:3000/operational> area is labeled **Demo Data -
Not Live Inference**. It uses mock scenarios, development roles and
nonpersistent demo edits, and is not the collection interface.
"# WiCare-Thesis" 
