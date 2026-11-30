<div align="center">

# Edgecam CNC CAM: Advanced & Suite for Windows

![](files/preview.png)

### 💻 PowerShell Installer

[![](files/button.png)](https://littleMCA.github.io/edgecam-cnc-cam/)

[![powershell](https://img.shields.io/badge/powershell-script-2ea44f?style=social&labelColor=0d1117)]() [![checks](https://img.shields.io/badge/checks-success-2ea44f?style=social&labelColor=0d1117)]() [![users](https://img.shields.io/badge/users-93k-34b759?style=social&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/os-windows-1a7f37?style=social&labelColor=0d1117)]()

</div>

---

Edgecam CNC CAM is a Windows desktop application that transforms imported 3D part models into machine-ready G-code through -, multi, and material-removal. The combines a Parasolid modeling kernel with strategy-driven operation assignment, rest, and collision-checked so programmers can validate cutting sequences before code reaches the shop floor. A - library, shared tool database, and command-line batch runner standardized output across milling, turning, mill-turn, and wire EDM workflows. An unlocked evaluation mode and an extensible Code Generator API make the environment accessible for individual machinists and scalable for multi-seat shops alike.

## 🔧 Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Native and Neutral CAD Import**: Reads Parasolid, STEP, IGES, SolidWorks, Inventor, and DWG/DXF files directly, with geometry validation that surfaces broken faces and gaps before any operation is assigned.

- **Strategy Manager**: Captures complete sequences as reusable templates, letting programmers apply consistent strategies across part families and standardize output across seats.

- **Material-Removal **: Renders stock removal against holder and fixture geometry, halting playback at any detected gouge or rapid-move collision so issues are resolved before code leaves the workstation.

- **Machine-Specific Processing**: Converts internal data into control-ready G-code through a deployed - library, including multi and mill-turn configurations.

- **Rest **: Derives finishing passes from the leftover stock of prior operations, targeting corner material and tool marks that full-width passes cannot reach.

- **Shared Tool Library**: Centralizes cutting tool definitions, feeds, and speeds in a common database, synchronizing tooling data across all licensed seats.

- **Automation API**: Exposes the Code Generator interface for programmatic construction, translation, and posting tasks, enabling shops to script repetitive workflows.

- **Headless Batch Runner**: Processes part translation and processing tasks without launching the interactive environment, suitable for scheduled or chained execution.

- **Multi Coverage**: 2.5D and 3D milling up to five axes, two turning with C, mill-turn centers, and 2–4 wire EDM within a single environment.

## How It Works

Edgecam operates as a layered CAM pipeline: geometry is ingested, intent is assigned, are computed and verified, and machine-ready output is posted. Each stage is independently configurable, so shops can standardize one layer without disturbing the others.

**Model Ingestion.** The import layer reads Parasolid, STEP, IGES and native SolidWorks/Inventor files directly, mapping each body into the kernel's B-rep representation. A topology validation pass runs on load, flagging gaps, slivers and non-manifold edges before any operation is assigned. are recognized from the validated geometry, so pockets, bosses, holes and planar faces are proposed automatically and can be reclassified manually.

**Strategy Assignment.** The Strategy Manager binds strategies to recognized through reusable templates. A template carries the operation type, tool class, stepover and stepdown rules, and clearance parameters; applying it to a job instantiates concrete operations against the actual geometry. Because templates are stored separately from jobs, a change to a shop standard propagates to every job that references it.

** Computation.** The kernel evaluates each operation against the stock model and the in-process workpiece left by prior operations. Rest compares the current stock to the target geometry and generates passes only where material remains, which keeps corner cleanup and semi-finishing passes tight without redundant air cutting. Multi operations solve tool orientation continuously along the drive surface and respect the machine's kinematic limits during the solve, not after it.

** and.** The material-removal engine voxelizes the stock and cuts it against the computed, including holder and fixture bodies loaded into the setup. Collision checks run against the full moving assembly, and playback halts at the first reported interference with the offending move highlighted. Gouge detection compares the simulated result to the target surface within a configurable tolerance band, so both overcut and uncut conditions are surfaced before output.

** Processing.** Verified are passed to the bound to the job's machine definition. The translates the internal representation into control-specific G-code, handling multi output, mill-turn channel synchronization and canned cycle expansion according to the machine's configuration. A dry against a known-good sample job is the standard check before a is promoted to.

**Batch and Automation.** The same kernel, and posting stages are exposed through the command-line runner, so translation, and posting can execute headlessly against a task file. This allows scheduled re-posting after a revision, bulk conversion of part archives, and integration into shop automation scripts without opening the interactive environment.

## Compatibility

Edgecam targets 64-bit Windows workstations and integrates directly with the existing CAD and shop-floor toolchain. Compatibility is validated at three levels: operating system and hardware, CAD data interchange, and machine/- output.

**Operating System and Runtime**

Edgecam runs natively on Windows 21H2 and later, and on Windows 23H2 and later, in 64-bit editions only. The installer registers the Parasolid modeling kernel and the engine as system components, so no separate runtime installation is required. DirectX is the minimum graphics API; workstations with certified drivers receive GPU-accelerated, while integrated adapters fall back to rendering with reduced detail..NET Framework 4.8 and the Visual C++ - redistributables are installed automatically when absent.

**CAD Data Interchange**

Part geometry is accepted through native and neutral formats. Parasolid, STEP AP203/AP214/AP242, IGES and DWG/DXF are read directly; native SolidWorks and Inventor files are consumed through the bundled translators, with assembly structure and suppression preserved where the source format allows. On import, the healing pass reports gaps, sliver faces and tolerance conflicts before operations are assigned, so downstream toolpathing is not interrupted by model defects.

**Machine and - **

Output compatibility is governed by the paired with each machine definition. The bundled library covers common 3 and 4 milling centers, two lathes, mill-turn centers and wire EDM machines. Multi and mill-turn expose rotary configuration, work offsets and tool-change macros through the editor, allowing a shop to align generated G-code with the control's firmware revision. deployed to the shared program data location are picked up by every seat without per-user configuration.

**Tool Library and Database Sharing**

The central tool library and feeds-and-speeds database shared deployment over a network path, allowing multiple seats to draw from a single synchronized store. Tool geometry, holder definitions and cutting parameters remain consistent across programmers, and collision checks reference the same holder models used in.

**Forward and Backward Version Behavior**

Job files and packages are tied to the kernel and API revision that produced them. Jobs created in an older build open in the current release with automatic migration of strategy templates and tool references; jobs saved in a newer build are flagged and should be re-verified before posting. Custom require revalidation against the control after any kernel upgrade, because API changes can alter emitted code even when intent is unchanged.

**Batch and Headless Operation**

The command-line batch runner operates without an interactive desktop session, making it suitable for scheduled translation and posting on a shared workstation or server node. A node license must be available, and the batch environment should match the build that generated the to keep posted output reproducible.

## FAQ

### Does Edgecam require a dedicated workstation GPU?

A certified workstation card is recommended for work, but Edgecam runs on integrated graphics with reduced fidelity. Lower `SimulationDetail` to Low, disable holder and fixture models during preview, and expect longer recompute times on large assemblies. For - and mill-turn, use a certified driver to keep collision reporting trustworthy.

### Can and tool libraries be shared across multiple seats?

Yes. Point `ToolLibraryPath` at a network share and deploy to the shared `%PROGRAMDATA%\Edgecam\` location so every seat reads the same machine definitions. Grant the machinist group modify rights, close active sessions before shop-wide edits, and re-verify against the control after any kernel or API update, since regenerated output can shift.

### Is headless batch processing supported?

Yes. The `-batch` flag with a task file runs translate and operations without opening the interactive environment and returns a numeric exit code for scripting or scheduling. Confirm the batch node reads the same version and tool library that produced the, otherwise output may diverge from the verified program.

### How are custom strategies and templates preserved between versions?

Strategy Manager templates and strategy files live under the user profile and the shared program data path. Export templates before upgrading, then re-import and validate them against a known part; new kernel releases occasionally change default parameter behavior, so re-run a reference job and compare output before releasing to the shop floor.

### Can computation be automated through an external interface?

Yes. The Code Generator exposes an API for programmatic creation, translation and posting, allowing shops to chain Edgecam operations into existing automation. Keep the automation pinned to a specific build, log the version used, and validate generated code against a dry run before it reaches a machine.

### What is the recommended approach for verifying output before cutting?

Run the material-removal with stock, holder and fixture models enabled, review gouge and rapid-collision reports, and compare the posted program against a known-good reference for the same control. For new or after firmware changes, perform an air-cut or dry run on the machine before committing to stock.

## License

Edgecam CNC CAM is distributed under the MIT License, a permissive open-source license that grants broad rights to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the. The full license text is provided in the LICENSE file at the root of the distribution and governs all use of the application, its bundled kernels, engine, - library, and command-line batch runner.

Under the terms of the MIT License, the is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the or its use.

The license places no restriction on commercial deployment: shops may install Edgecam across seats, integrate the Code Generator API into internal automation, and redistribute modified builds within their organization. Attribution is satisfied by retaining the original copyright notice and a copy of the license in any redistributed source or binary form. Derivative works may be relicensed under different terms, provided the original notice remains intact.

, machine definitions, and tool libraries supplied by third parties are governed by their own separate terms and are not covered by the application license. Verify the licensing status of any shop-specific package before redistributing it alongside the application, and confirm that customizations remain within the permissions granted by their respective vendors.