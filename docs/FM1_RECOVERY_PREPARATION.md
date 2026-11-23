# FM-1 Recovery Preparation — Diagnostics 01–35

**Project:** Vapor Loop  
**Repository:** [Execode765/vapor-loop](https://github.com/Execode765/vapor-loop)  
**Target hardware:** M-VAVE FM-1  
**Development unit:** DEV-01  
**Observed stock firmware:** V16  
**Status:** Diagnostic 35 ROM entry and normal-mode return verified; recovery loader and flash backup remain untested  
**Checkpoint:** Diagnostics 01–35 complete; Diagnostic 36 read-only feasibility review is next  
**Custom firmware flashed:** No  
**Original full-flash backup completed:** No

## 1. Purpose

Vapor Loop is an original musical-instrument firmware project intended for the M-VAVE FM-1 MIDI controller.

The project began with a browser-based prototype, allowing musical ideas, MIDI behavior, timing, and synthesis features to be developed and tested before modifying physical hardware.

After reaching browser prototype v0.12.4, the project owner decided to prioritize actual firmware development rather than continue expanding browser-only functionality.

Before attempting firmware installation, however, a recovery strategy was needed.

This document records the preparation, software testing, findings, limitations, and hardware-identification work completed before entering the FM-1 ROM bootloader.

The guiding development principle is:

**Build → Test → Understand → Document → Verify**

A passing simulation is evidence about the tested software behavior. It is not proof that physical hardware will behave identically.

## 2. Safety boundaries

The development unit, DEV-01, is one of several available FM-1 controllers and has been designated for experimental firmware development.

The following restrictions apply:

- Do not flash custom firmware before preserving and verifying the original device contents.
- Do not assume that an official V15 firmware package is compatible with a V16 device.
- Do not treat a successful simulated restoration as proof of physical recovery.
- Do not send recovery-mode MIDI SysEx without explicit authorization.
- Do not run hardware-affecting recovery commands automatically.
- Preserve device-specific settings and data where supported.
- Review the recovery operation, risks, and expected outcome before executing it.

No physical flash-writing operation has been performed during Diagnostics 01–34.

## 3. Hardware and firmware baseline

### Normal operating mode

The FM-1 presents a composite USB device with the following identifiers:

| Property | Observed value |
|---|---|
| USB vendor ID | `4C4A` |
| USB product ID | `C755` |
| MIDI interface | FM-1 Midi |
| Audio interface | FM-1 Audio |
| Composite interface | USB Composite Device |
| Windows device status | OK |

The device was previously identified by the official M-VAVE Workbench as `FM-1_016`, corresponding to firmware V16.

The Workbench also presented an official open-firmware V14 option with a firmware-difference warning. That firmware was not installed.

### Expected ROM recovery mode

The recovery utility targets a separate bootloader identity:

| Property | Expected value |
|---|---|
| USB vendor ID | `4C4A` |
| USB product ID | `8057` |
| Recovery disk identity | `WL82 UBOOT1.00` |
| Bootloader family | JieLi WL82 / AC791N |

These identifiers describe the expected recovery interface. DEV-01 has not yet been observed operating in this mode.

## 4. Recovery software selection

The principal recovery utility selected for evaluation was:

[MvaveFM1Unbricker — Quixotic7](https://github.com/Quixotic7/MvaveFM1Unbricker)

An alternative recovery project was also considered:

[FM1recovery — SikkenWorks](https://github.com/SikkenWorks/FM1recovery)

The Quixotic7 utility was selected for further preparation because its source includes backup, verification, simulated-device testing, and full-image recovery workflows.

The utility is third-party software. Its inclusion does not constitute a guarantee of safety, compatibility, or successful recovery.

### Important command distinctions

| Command | Purpose | Safety consideration |
|---|---|---|
| `find` | Locate recovery-mode devices | Discovery operation |
| `softkey` | Request ROM-mode entry through MIDI | Changes device operating state |
| `info` | Identify recovery hardware | May upload a temporary loader into RAM |
| `backup DIR` | Read and preserve flash | Requires recovery communication and loader activity |
| `restore` | Restore a supported firmware region | Writes flash; V15-oriented limitations |
| `full-restore` | Restore a larger firmware package or image | High-risk flash-writing operation |
| `repair-settings` | Repair supported settings data | Changes flash contents |

The `info` command must not be described as purely passive because it can load code into device RAM.

A `--dry-run` or `--plan-only` option must be evaluated according to its actual implementation rather than assumed to be hardware-independent.

## 5. Windows recovery environment

The preparation environment used:

- Windows PowerShell 5.1
- Python 3.12.10
- pip 25.0.1
- An isolated Python virtual environment
- A downloaded source archive instead of Git, because Git was not installed

Workspace:

```text
Documents/
└── VaporLoop-FM1-Recovery/
    ├── .venv/
    └── Source/
        └── MvaveFM1Unbricker-main/
```

The recovery utility's setup process completed successfully using its pinned dependency archive fallback.

### Source archive fingerprint

The downloaded recovery source archive was recorded with SHA-256:

```text
64E454387FD7D2BA1DF9897EBAA334238AF5B7A20F47E950D738EB6362E52A4B
```

This is a local integrity fingerprint, not independent proof of upstream authenticity.

### Pinned dependency revision

The `jl-uboot-tool` dependency was installed at:

```text
adb3f18889e88ac512ce0a3c4d8cc3d3cb30696a
```

The local revision marker matched the expected pinned revision.

### Loader fingerprint

The loader file:

```text
data/loaderblobs/usb/wl82loader.bin
```

was verified against the recovery script's expected SHA-256 fingerprint:

```text
d41da6126760c9d66660bcc0cac8d27d221806c5e369a8036921efe68dca5376
```

This establishes consistency with the selected utility's expected loader, not independent hardware compatibility.

### Python dependencies

The isolated environment included:

| Package | Version |
|---|---|
| colorama | 0.4.6 |
| crcmod | 1.7 |
| pycryptodomex | 3.24.2 |
| python-rtmidi | 1.5.8 |
| PyYAML | 6.0.3 |
| tqdm | 4.70.1 |

The environment reported:

```text
No broken requirements found.
```

This was a successful dependency-consistency check.

## 6. Diagnostics 01–24 — Preparation and source inspection

The preliminary diagnostic phase established:

- Normal FM-1 USB identification
- Expected ROM bootloader identification
- Recovery utility selection
- Recovery command behavior and risk classification
- Local source archive acquisition
- Python virtual-environment setup
- Pinned dependency installation
- Loader fingerprint verification
- Python dependency consistency
- Preliminary test isolation and entry-point review

The source contained guarded Python entry points:

```python
if __name__ == "__main__":
    sys.exit(main())
```

and:

```python
if __name__ == "__main__":
    unittest.main()
```

Test fixtures included temporary working directories, mocked MIDI interfaces, simulated flash memory, and simulated USB/SCSI communication.

These observations supported proceeding to controlled offline tests. They did not establish that every test was isolated from hardware.

## 7. Diagnostics 25–33 — Automated recovery testing

The test suite was exercised in selected groups while DEV-01 was disconnected.

### Test execution summary

| Diagnostic | Test group | Passed | Skipped | Errors |
|---|---|---:|---:|---:|
| 25 | Synthetic firmware round-trip | 1 | 0 | 0 |
| 26 | Mock and flash safeguards | 3 | 0 | 0 |
| 27 | Backup simulation | 3 | 0 | 0 |
| 28 | Restore simulation | 14 | 1 | 0 |
| 29 | Full-restore simulation | 11 | 2 | 0 |
| 30 | Softkey, finder, protocol | 15 | 0 | 2 |
| 33 | Firmware parsing, extraction, settings, macOS USB/protocol | 22 | 2 | 0 |
| **Total** | **Test executions** | **69** | **5** | **2** |

These totals represent test executions, not unique test cases. The synthetic firmware round-trip test was executed twice.

No assertion failures were reported in these runs. Diagnostic 30 returned exit code `1` because of two environment errors.

### Firmware package parsing

The tested code successfully exercised synthetic firmware encoding and decoding, classification, and rejection of certain corrupted or truncated package inputs.

Tests requiring external oracle data were skipped when that data was unavailable.

### Flash safeguards

Three tests passed covering:

- Block and sector erase behavior
- NOR flash programming semantics
- A tested protection boundary below address `0x4000`

The boundary test does not establish that every available recovery command protects that address range.

### Backup simulation

Three tests passed covering:

- Simulated backup reads
- Double-read comparison
- Aborting when inconsistent or unreliable reads occur

This provides evidence that the tested backup logic detects certain read-integrity failures.

It does not establish that DEV-01's flash can currently be read successfully.

### Restoration simulation

Fourteen tests passed and one was skipped.

The passing tests included scenarios involving:

- Simulated end-to-end restoration
- Identical-content detection
- Damaged firmware rejection
- Incorrect flash identification
- Incorrect chip keys
- Read and write failures
- Retry behavior
- User confirmation requirements
- Post-write verification

The authentic V15 firmware test was skipped because the required package was unavailable.

### Full-flash restoration simulation

Eleven tests passed and two were skipped.

The tested scenarios included:

- Long firmware packages
- Boot-head validation
- Writing sequence
- Final readback
- Image rejection
- Device-specific data preservation
- Write retry and failure behavior
- Confirmation and plan-only handling

Tests requiring authentic V15 and V16 packages were skipped.

**A successful simulated full restore is not evidence that a physically bricked V16 device can be recovered.**

### MIDI and protocol simulation

The softkey tests passed using simulated MIDI interfaces.

The protocol tests passed using mocked device communication.

This verifies selected software behavior without establishing that a physical FM-1 will accept the recovery-mode request or communicate with the loader.

## 8. Windows symbolic-link limitation

Diagnostic 30 produced two errors:

```text
test_linux_sysfs
test_two_devices_refused
```

Both failed during creation of symbolic links for a simulated Linux device filesystem.

The Python error was:

```text
OSError: [WinError 1314]
A required privilege is not held by the client
```

Diagnostic 31 independently reproduced the restriction through PowerShell:

```text
SYMLINK TEST: BLOCKED
Administrator privilege required for this operation.
```

This supports classifying the two errors as Windows test-environment limitations.

The affected test behavior remains unverified because execution stopped during fixture setup.

No Windows privilege escalation, Developer Mode change, or security-policy modification was performed to work around the issue.

Diagnostic 32 confirmed cleanup of the temporary symbolic-link test directory:

```text
CLEANUP: PASSED
```

## 9. Diagnostic 34 — Physical USB identity verification

DEV-01 was connected in normal operating mode.

The following read-only PowerShell query was executed:

```powershell
Get-PnpDevice -PresentOnly |
    Where-Object {
        $_.InstanceId -match "VID_4C4A&PID_C755"
    } |
    Select-Object Status, Class, FriendlyName, InstanceId |
    Format-Table -AutoSize
```

Windows returned three matching interfaces:

```text
OK  MEDIA  FM-1 Midi
OK  USB    USB Composite Device
OK  MEDIA  FM-1 Audio
```

The ROM bootloader query was:

```powershell
Get-PnpDevice -PresentOnly |
    Where-Object {
        $_.InstanceId -match "VID_4C4A&PID_8057"
    } |
    Select-Object Status, Class, FriendlyName, InstanceId |
    Format-Table -AutoSize
```

No matching device was returned.

### Interpretation

DEV-01 was successfully enumerated by Windows in its expected normal USB configuration.

The expected ROM bootloader interface was not present.

This is consistent with normal operation and does not indicate a recovery failure.

The diagnostic did not send MIDI messages, load firmware, or request a mode change.

## 9A. Diagnostic 35 — ROM-mode entry and return-to-normal verification (completed)

**State:** Steps 1–5 passed as read-only checks. The owner then confirmed physical isolation/readiness (Step 6), reviewed transition and stop procedures (Steps 7–9), explicitly authorized the two SysEx operations, and performed the controlled ROM-entry and return-to-normal experiment (Steps 10A–10D). **Diagnostic 35 is complete.**

### Step 1 — Normal-mode USB baseline (passed)

A Windows PowerShell 5.1 `Get-PnpDevice -PresentOnly` query filtered for `VID_4C4A&PID_(C755|8057)`. The owner supplied output showing the expected three `4C4A:C755` normal-mode interfaces, all with status `OK`:

- `FM-1 Midi` — MEDIA
- `USB Composite Device` — USB
- `FM-1 Audio` — MEDIA

No `4C4A:8057` interface was returned. This confirms normal-mode enumeration at the time of the check, **not** that MIDI communications, V16 contents, or ROM recovery are functional.

### Step 2 — Local recovery script location and fingerprint (passed)

The owner confirmed that the local file exists and obtained its SHA-256 using `Get-FileHash`:

```text
C:\Users\studi\Documents\VaporLoop-FM1-Recovery\Source\MvaveFM1Unbricker-main\fm1_unbrick.py
SHA-256: 263DF4278177A6707730227A9E88917F31F712A0A82EFA0CF7911293DE443EC7
```

This hash identifies the inspected local Python script. It does **not** independently prove that the file is authentic or byte-identical to an upstream revision.

### Step 3 — ROM-entry definitions compared (passed, scoped)

The owner's read-only `Get-Content` inspection showed these definitions in the local script:

```python
SOFT_KEY = bytes([0xF0, 0x22, 0x24, 0x35, 0x7D, 0xF7])
SOFT_KEY_SENDS = 3
SOFT_KEY_GAP = 0.02
SOFT_KEY_WAIT = 15.0
FM1_PORT_TAG = "fm-1"
```

The relevant function names `select_midi_port()` and `cmd_softkey()` were also present. The definitions agree with the examined upstream implementation, but the comparison was targeted, not a whole-file equivalence check. **At the time of this source-inspection step, the ROM key had not been sent.** It was sent subsequently during explicitly authorized Step 10B, documented below.

### Step 4 — Local safety controls reviewed (passed as source inspection)

Read-only inspection of the local function bodies established that the code:

- Refuses zero or multiple matching MIDI input or output ports.
- Performs an identity handshake using a separate SysEx query before the ROM-entry key.
- Normally refuses a missing identity reply, an unexpected identity format, or recognized update-mode identity.
- Requires the typed `UBOOT` confirmation unless the `--yes` bypass is supplied.
- Handles an expected MIDI disconnect during the key-send attempts and polls for the `WL82 UBOOT1.00` device afterward.
- Exposes `--i-know` and `--yes` overrides; **neither was used or authorized**.

These are checks of the local script's **implemented control flow**, not proof that the physical stock V16 device accepts the handshake or ROM key. The identity handshake itself **sends SysEx**, and therefore must not be performed without explicit approval.

### Step 5 — MIDI input/output enumeration (passed)

The owner ran a short, read-only Python command using the recovery virtual environment's `python-rtmidi` library to list port names. The captured output included the following exact entries:

| Direction | Matching port name | Matches default `fm-1` selector |
| --- | --- | --- |
| MIDI input | `FM-1 Midi 16` | Yes |
| MIDI output | `FM-1 Midi 16` | Yes |

The lists also contained Akai, Fluid Chords, SSL virtual MIDI ports, and the Microsoft GS Wavetable Synth output; **none of those names matched the recovery utility's default `fm-1` filter**. Exactly one matching input name and one matching output name were observed.

**Interpretation:** Port-name selection is unambiguous in the captured configuration. This does not by itself prove that the matching ports can be opened, that they belong to DEV-01 rather than another physical FM-1, or that the hardware will answer identity requests. The enumeration command did **not** open a MIDI port or send MIDI/SysEx.

### Step 6 — Physical readiness (passed; owner-confirmed)

The owner confirmed that DEV-01 was the only FM-1 physically connected to the ASUS laptop, was powered on and showing its normal screen, that software holding the MIDI port had been closed, and that the USB data cable was directly connected without a hub. These are owner-reported physical checks rather than independently instrumented measurements.

### Steps 7–9 — Transition, stop conditions, and authorization (reviewed)

The ROM-entry workflow, expected USB re-enumeration, the requirement to cancel any Windows format-disk prompt, and the planned power-cycle return were reviewed before device interaction.

The owner **explicitly authorized** a controlled SysEx firmware-identity query and ROM-entry request using the previously enumerated `FM-1 Midi 16` input/output, with interactive `UBOOT` confirmation. No approval was given for `--yes`, `--i-know`, RAM loader execution, flash backup, flash writes, or restoration.

### Step 10A — Live MIDI firmware identity (passed)

The owner executed the local recovery script's `softkey --port "FM-1 Midi 16"` command. Before issuing the ROM-entry key, the tool displayed:

```text
MIDI       python-rtmidi
FM-1 port  out 'FM-1 Midi 16', in 'FM-1 Midi 16'
Identity   FM-1_016 = M-VAVE stock firmware V16
Type UBOOT to continue (anything else cancels):
```

The identity query was successfully answered by DEV-01. The owner paused at the interactive confirmation prompt to report the result before continuing.

### Step 10B — ROM-entry SysEx and recovery-device discovery (passed)

Under the previously granted explicit authorization, the owner typed `UBOOT`. The utility reported:

```text
Key sent    F0 22 24 35 7D F7
Waiting up to 15 s for the WL82 UBOOT1.00 disk
Found       \\.\PhysicalDrive3  WL82 UBOOT1.00 USB Device (disk 3, USB)
```

The script returned to the PowerShell prompt. **PhysicalDrive3 was the observed enumeration in this experiment, not a persistent identifier or a safe hard-coded target for future operations.** The ROM-entry action was a device-state change but did not intentionally write flash.

### Step 10C — Independent Windows ROM-mode USB identity (passed)

A read-only `Get-PnpDevice -PresentOnly` check returned:

```text
OK  USB  USB Mass Storage Device  USB\VID_4C4A&PID_8057\5&274D72C6&0&6
```

This independently verified Windows enumeration with `VID_4C4A&PID_8057`, consistent with the utility's `WL82 UBOOT1.00` discovery. No loader was uploaded and no flash read/write commands were issued.

### Step 10D — Controlled power cycle and normal-mode return (passed)

With the recovery utility no longer running, the owner power-cycled DEV-01 and reported that its stock V16 screen returned and that it functioned normally without issues.

A final read-only Windows Plug and Play check independently showed the three normal-mode `VID_4C4A&PID_C755` interfaces reporting `OK`:

- `FM-1 Midi` — MEDIA
- `USB Composite Device` — USB
- `FM-1 Audio` — MEDIA

No `VID_4C4A&PID_8057` interface was returned.

### Diagnostic 35 conclusion and limits

**Verified:** DEV-01 responded to a live `FM-1_016` firmware-identity query; its stock V16 accepted the ROM-entry request; the expected `WL82 UBOOT1.00` USB recovery identity appeared; a controlled power cycle returned the device to normal operation; and normal Windows MIDI, audio, and composite interfaces re-enumerated successfully.

**Not established:** Loader compatibility, flash read access, a verified full 1 MiB V16 backup, preservation of unit-specific data, restoration of a failed firmware, or custom firmware compatibility.

**Safety boundary:** The authorization for Diagnostic 35 was limited to the SysEx identity query and ROM entry. It **does not** authorize later loader execution, `info`, `backup`, `restore`, `full-restore`, `repair-settings`, or any flash write. A new, explicit approval is required for each later hardware-affecting phase.


## 10. Current limitations and unresolved questions

The following items have not been verified:

1. Whether the temporary recovery loader communicates successfully with DEV-01 (ROM entry itself was verified in Diagnostic 35).
2. Whether the complete original 1 MiB flash can be read twice with matching results.
3. Whether a preserved image contains everything required for device-specific recovery.
4. Whether the recovery utility can restore a physical V16 FM-1 successfully.
5. Whether the original V16 firmware and device-specific data can be recovered after an unsuccessful custom firmware installation.
6. Whether the future Vapor Loop firmware build is compatible with the physical FM-1 hardware.

These are open engineering questions, not completed milestones.

## 11. Current checkpoint and resumption procedure

**Diagnostic 35 is complete.** The last verified DEV-01 state was normal stock V16 operation after the successful ROM-mode and return-to-normal experiment, with the expected three `4C4A:C755` interfaces reporting `OK` and no `4C4A:8057` interface present.

### Next diagnostic: 36 — Recovery loader and flash-backup feasibility review

Begin with **offline, read-only source and risk review**, not a new hardware command:

1. Inspect the local recovery utility and its pinned `jl-uboot-tool` dependency for `info` / `backup` behavior, including loader RAM upload, flash communication, device selection, error handling, and data-preservation boundaries.
2. Establish what a correct V16 full-image backup and independent integrity verification would require, including two matching reads and local SHA-256 fingerprints.
3. Identify possible failure states, including unsupported flash IDs, partial reads, disconnects, and inaccessible unit-specific data.
4. Define explicit stop conditions and a proposed sequence for later physical testing.
5. Require separate, explicit approval before any ROM-entry repetition, loader execution, flash reads, or flash-writing operation. **The Diagnostic 35 authorization does not carry forward.**

Do not automatically run:

```text
softkey
info
backup
restore
full-restore
repair-settings
```

A full flash backup is not the same as a proven recovery procedure. Successful ROM entry alone does not demonstrate physical V16 restoration.

## 12. Relationship to Vapor Loop firmware development

The browser prototype remains at v0.12.4.

The browser-only gain-staging work is frozen, and no additional browser development is required as a prerequisite to continuing hardware preparation.

The long-term objective remains to develop, test, and deploy an original Vapor Loop firmware implementation for the FM-1.

Hardware feasibility, memory constraints, synthesis performance, USB/MIDI behavior, and compatibility must be evaluated against the actual platform rather than inferred from browser behavior.

This recovery checkpoint establishes preparation evidence. It is not a firmware deployment milestone.

## 13. AI assistance and verification disclosure

This project is directed by Execode765 with assistance from OpenAI ChatGPT.

AI assistance contributed to recovery-tool research, source interpretation, PowerShell commands, test planning, diagnostic analysis, and documentation drafting.

The project owner executed the Windows diagnostics, supplied the observed outputs, and retained control over hardware operations and development decisions.

The recovery utility and its dependencies are independent third-party projects and must retain their own attribution and licensing.

The reported test outcomes are based on user-supplied terminal output. The results were not independently reproduced by ChatGPT on the user's physical hardware.

No claim of successful physical firmware recovery, completed flash backup, or working custom firmware installation is made.

---

## Final checkpoint

**Diagnostics completed:** 01–35 (Diagnostic 35 ROM entry and normal-mode return verified)  
**Automated test executions:** 69 passed, 5 skipped, 2 environment errors  
**Normal USB identity:** Verified  
**ROM recovery identity:** Verified in Diagnostic 35 (`4C4A:8057`, `WL82 UBOOT1.00`)  
**Original flash backup:** Not completed  
**Hardware firmware writes:** None performed during these diagnostics  
**Next step:** Diagnostic 36 — offline recovery-loader and flash-backup feasibility review; no hardware operations authorized

**Build → Test → Understand → Document → Verify**
