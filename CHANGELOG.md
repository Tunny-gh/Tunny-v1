# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/) and this project adheres to [Semantic Versioning](http://semver.org/).

Please see [here](https://github.com/hrntsm/Tunny/releases) for the data released for each version.

## [1.6.0] -2026-12-27

#### Added

- Added optional early stopping for single-objective optimization on Windows. Choose Best Value Stagnation, Regret Bound or EMMR under Stopping Criteria.
  - Live Charts show progress toward the stopping threshold. Visualize → Terminator Improvement plots the study history.
- Added MORBO on Windows for expensive multi-objective problems with numeric variables and optional constraints.
- Windows Live Charts now support independent logarithmic X and Y axes and show trials that violate constraints as light gray dots.
  - Logarithmic axes include minor gridlines and tick marks to help read values between powers of ten.
  - An axis with zero or negative values stays linear and explains why, keeping all points visible.
- Added commands to the Windows application menu to import settings and remove earlier Tunny versions. Cleanup skips files it cannot remove and shows progress, estimated space freed and any failures.
- Added named constraints to Fishing and kept support for existing Fish Attribute wiring.
  - The Constraints input (`Cnsts`) uses turquoise wires and highlights to match Construct Fish Constraints.
  - Hover over a Fish Constraints value to see each constraint name and value. Construct Fish Constraints and the Fish Constraints parameter have distinct icons.
  - Missing constraint values in a new evaluation fail the trial and stop optimization.
- Windows now supports constrained MOEA/D, SPEA-II and HypE. Community Edition includes constrained SPEA-II and HypE.
- MOEA/D on Windows now offers Exploitation Default (Polynomial mutation and SBX crossover) and Exploration Default (Uniform mutation and UNDX crossover).
- NSGA-III now offers Polynomial mutation with adjustable Eta on Windows and Mac. Uniform remains the default.

#### Changed

- Windows now installs all bundled Python packages in one batch and shows the current setup step in the status bar.
- The Windows ribbon now has distinct icons for CMA-ES, Restart CMA-ES, CMA-ES+Refine and MO CMA-ES.
- Windows now bundles Tunny Dashboard v0.3.0 without the separate MCP server.
  - Share filters across grouped widgets, compare Pareto fronts, and select representative designs around pinned trials.
  - Inspect constraint history, export selected Pareto trials, and preview CSV, JSONL, STL and OBJ files offline.
  - Best results use the constraints recorded on each trial. New evaluations save named constraints even in older Journals. Timestamps with offsets display in local time.
- Updated to Optuna 5.1 on Windows and on Apple Silicon with Rhino 9.
- The Python Dashboard now shows named constraints and keeps infeasible trials out of the best results after manual evaluation. Windows and Apple Silicon use the same Dashboard with offline 3DM previews.
- You can resume or copy studies and save new results in existing Journals that Optuna 5.1 can open, including logs with studies created outside Tunny.
  - Changing constraint names leaves previous trials unchanged. Duplicate designs are evaluated again when their saved constraint names differ.
  - Back up the Journal and its artifacts before continuing if you need to return to an earlier version.
- Convert Result to Tunny Log writes UTC timestamps and requires a new or empty output file.
- Windows Output and Design Explorer CSV exports now include constraint values and trial start and end times.
- Windows Hub samplers use named constraints. For numerical single-objective studies with constraints, Auto switches to TPE after 250 completed trials.
- A full set of evaluated initial trials now starts the next GA trial in generation 1. MOEA/D uses the Hub default for automatic neighborhood size. For three or more objectives, use the same fixed seed from the first run to reproduce neighborhoods on resume.
- Robust GP checks for input noise before starting optimization.
- Windows Tunny uses embedded Python 3.14 and keeps settings and Python files in a separate directory for each Tunny version.
- Use separate updated Rhino SDKs for Rhino 8.36 and Rhino 9 builds, and update the Windows charting and WebView2 dependencies.
- New Windows builds require Rhino 8.36 or later in the Rhino 8 series, or Rhino 9, running on .NET 10.
- New macOS builds require Rhino 9 on Apple Silicon and use Rhino's built-in Python 3.13.

#### Removed

- New Construct Fish Attribute components no longer have a Constraint input. Connect Construct Fish Constraints to Fishing's Cnsts input instead. Existing definitions can still supply constraints through Attributes, but cannot use both sources at once.
- Gaussian mutation is no longer available. If saved settings use it, select Uniform or Polynomial before running that sampler.

#### Fixed

- Fixed a race that could save objective values from a previous trial with the wrong parameters when Ignore Duplicate Sampling was enabled.
- Updated the offline Python license list to match the package versions and notices distributed on Windows and macOS.
- Fixed missing embedded layouts that prevented the result file configuration and terms of use dialogs from opening.
- Fixed a Rhino 8 compatibility issue that prevented Tunny from loading Journal results and converting external results to Tunny logs.
- Restored transparent backgrounds for the Windows live and analysis charts.
- Restored trial times and states from Journal updates and copies. Best trials, Pareto fronts and clustering now respect both legacy and named constraints.
- macOS now reports Python dependency installation failures before opening Tunny.

## [1.5.3] -2026-11-07

#### Fixed

- Fixed Optuna Dashboard failing to open the browser and timing out after 30 seconds on Windows despite the server being ready

## [1.5.2] -2026-11-03

#### Added

- Added offline Python, .NET and other third-party license dialogs to Windows Help
  - License text can be scrolled, selected and copied without an internet connection or WebView2
  - Includes the full Prism Software License Agreement and assembly schedule alongside the original package notices
- Added basic sampler settings to the compact, resizable macOS optimization window with equal-width, top-aligned columns
  - Settings are retained when switching methods or opening storage settings and saved when the window closes
  - NSGA-III uses generations and population size; invalid settings prevent running or saving
- Tunny Dashboard now opens with the configured artifact folder from the Tunny UI, Grasshopper menu, and Rhino command
  - The menu and Rhino command now use the existing configuration dialog before launch; cancelling does not launch the Dashboard
  - Missing artifact folders are created before launch; creation failures are reported without stopping an existing Dashboard

#### Changed

- The macOS Tunny window now opens as an owned window of Grasshopper instead of staying topmost
  - If its parent cannot be established or startup fails, opening is cancelled and Grasshopper remains usable
- Renamed the macOS "Result File Config" button to "Storage & Dashboard Settings" to clarify that it configures result and artifact storage, as well as Optuna Dashboard connections and LLM integration

#### Fixed

- Fixed Windows Help and Visualize initialization failures leaving embedded pages unusable or raising unhandled errors
  - Failures now show recovery guidance without repeated prompts for the same cause; the next display operation retries initialization
  - HTML saving and external-browser Help links remain available without WebView2
- Fixed DesignExplorer image URLs to use the ready Optuna Dashboard's actual host and port, including fallback ports
  - If Dashboard startup fails, a warning is shown and DesignExplorer opens numerical results without images; saved artifacts are unchanged
- Fixed Optuna Dashboard restart conflicts on macOS by waiting for the previous Tunny Dashboard to exit
  - Launches reuse the configured port when available, otherwise open the actual fallback port without changing settings or stopping unrelated applications
  - Hostnames such as localhost use the same resolved address for port selection, server startup, and the browser URL
  - Startup and shutdown failures are reported; the browser opens only after the server is ready
- Fixed the Tunny UI opening with a null objective value, including missing FishPrint images
  - Opening is cancelled with the first affected objective's nickname; optimization-time handling is unchanged
- Fixed macOS messages from the Tunny UI and its optimization runs not opening with the Tunny window as their parent
  - Messages from its storage settings use the settings dialog as their direct parent
- Fixed macOS sampler selection offering methods that require Tunny's Windows-only sampler package
  - Available methods now match the objective count and constraint support, with TPE selected whenever the window opens
- Fixed Python ABI incompatibility with Rhino's bundled Python 3.9 on macOS
  - Tunny leaves Rhino's shared Python runtime running until Rhino exits; failed initialization requires restarting Rhino
  - Initialization errors after the engine starts no longer leave its startup thread holding the shared Python lock
- Fixed Grasshopper remaining disabled when the Tunny window cannot be owned or displayed on Windows
  - Failed startup is cancelled before recovery guidance is shown
## [1.5.1] -2026-09-27

### Changed

- The "Bone Fish" component now shows a clear error message ("Bone Fish is no longer supported. A new version is under development.") instead of silently doing nothing when placed on the canvas
  - It never actually ran an optimization
- The Optuna Dashboard LLM (OpenAI) API key is no longer saved to the settings file in plain text
  - Windows: saved to the `OPENAI_API_KEY` user environment variable. The config field is write-only; leaving it blank keeps the current key; turning LLM off and saving asks whether to delete it
  - macOS: Tunny cannot store the key, so the field is disabled; set `OPENAI_API_KEY` yourself before starting Rhino (use `launchctl setenv OPENAI_API_KEY <value>` if launched from Finder/Dock)
  - A key already present in an existing settings file is migrated on the next load (shown once in a dialog on macOS, since Tunny cannot migrate it there)

### Fixed

- Fixed a worker IPC channel being faulted when caller cancellation was observed after a request frame had been sent
- Fixed IPC requests losing caller cancellation when channel shutdown raced with request registration
- Fixed worker optimization remaining blocked when the worker process crashes or stops responding
  - The optimization now ends safely with a worker-specific notification and the worker process is closed
- Fixed a stop request made immediately after starting an optimization being lost
  - The request now stops the current run without carrying over to the next run
  - A worker connection in progress is cancelled immediately instead of waiting for the 30-second connection timeout
- Fixed worker optimization failing to transfer NaN or Infinity objective values
  - Both execution modes now resample non-finite values and stop immediately after 10 consecutive invalid evaluations
  - Cached duplicate results from existing studies are also checked for non-finite values before reuse
- Fixed machine-locked license files (`rights.fishing` generated with `--machine-id`) always failing validation, both in TunnyZoo (LAN Zoo network licensing) and in the Rhino client's local license check
  - The machine GUID read from the registry was silently wrong on a 32-bit process (TunnyZoo always runs as x86) due to WOW64 registry redirection, so it could never match the GUID embedded in the license file
  - A `--machine-id` typed in uppercase no longer fails to match the (always lower-case) machine GUID
- Fixed the "Use Chat Completions" checkbox in the Optuna Dashboard LLM settings not reaching the dashboard, due to a TOML key name mismatch
  - Anyone with LLM enabled who has not unchecked this box now uses the Chat Completions API (Tunny's default) instead of the Responses API that ran before
- Fixed an issue where Tunny could leave the Grasshopper canvas permanently disabled on first launch, with no Tunny window and no error message
  - This could happen if the WebView2-based Terms of Use dialog failed to initialize before the canvas was disabled
  - If something still fails after the canvas is disabled, the error is shown only after the canvas has been re-enabled
  - Startup errors Tunny can recognize now show a specific message instead of a generic "delete your settings or log file" hint
- Tunny now checks whether the WebView2 Runtime is installed before showing the first-launch Terms of Use
  - If it is missing, Tunny offers the download page and a plain Yes/No terms prompt instead of a dialog that cannot work without the runtime
  - If the WebView dialog still fails, that same plain prompt is used as a fallback
- Fixed Artifact and Human-in-the-Loop image files being named by an internal loop counter instead of the Optuna trial number when running in the worker process
  - This could overwrite earlier trials' files when resuming an existing study
- Fixed a crash when recording Human-in-the-Loop slider results with a geometry objective present
  - An objective whose nickname merely contains "Human-in-the-Loop" is also no longer mistaken for a rated image
- Fixed inconsistent decimal formatting on locales with a comma decimal separator
  - Trial user attribute values are now classified and converted with the same (invariant) culture
  - The "Trial N finished with values" log line now uses the invariant culture, matching the parameter values next to it
- The Tunny UI can no longer be closed while an optimization is running; closing it mid-run could crash Rhino
  - Closing now shows a warning and is blocked until the optimization is stopped
  - On the Mac UI, Stop no longer re-enables Run before the current trial has actually finished, so a second run can no longer start while the first is still stopping
- Unhandled exceptions on the Tunny window's UI thread (Windows, after the window has been opened) are now logged instead of crashing Rhino
  - Other unhandled exceptions are still logged, but can still terminate the process
- Fixed dialogs (Terms of Use, message boxes, Config, Run Optuna Dashboard, DesignExplorer, license file pickers, etc.) sometimes opening behind Rhino with no way to tell they had opened at all
  - On Windows, they are now owned by the Tunny window if one is open, else the Grasshopper editor, else Rhino's main window, so they stay in front of and minimize with it
  - The `TunnySaveMachineId` command and the License component's "Save machine-id file" menu now refresh that owner before opening the picker, so they get the same chain instead of only a topmost fallback
  - If Tunny or Grasshopper is minimized, the next visible window in that chain is used, so a dialog opened from a Rhino command or GH menu is not hidden with the minimized owner
  - The Output page CSV picker is now owned by the Tunny window, matching the Visualize save dialog
  - On macOS, dialogs opened from within the Tunny window are now owned by it; other dialogs are unchanged
- Fixed the Tunny Configuration Dialog (and other Grasshopper-menu dialogs) being owned by Rhino even when the Grasshopper window was open
  - Grasshopper is now recorded as an owner candidate whenever those dialogs open, not only after the Tunny optimizer window has been opened once

## [1.5.0] -2026-08-13

### Added

- New "Run in Separate Process" option that runs optimization and visualization in a dedicated worker process, keeping Python out of the Rhino process
  - Enabled by default
  - Supports both the normal optimization path and Human-in-the-Loop
  - Automatically falls back to the previous behavior when the worker is not available (e.g. on macOS)
- New `Convert Result to Tunny Log` component that converts optimization results from other plugins into a Tunny log file (`.log`)
- Support Wire display type: `default`, `faint`, `hidden`
- LAN Zoo license support via the TunnyZoo plugin
  - Supports machine-locked licenses and seat count
  - Distinguishes LAN Zoo leases from Cloud Zoo leases in the license status display
- GP (Optuna) sampler now supports selecting the acquisition function (UCB/EI/PI/Thompson Sampling)
- New Samplers
  - Restart CMA-ES Sampler
  - CMA-ES with Quasi-Random Refinement Sampling
- Tunny Dashboard
  - New standalone Tunny Dashboard launched via the `TunnyRunTunnyDashboard` Rhino command, the "Run Tunny Dashboard..." menu item, and the "Tunny Dashboard" ribbon button on the Visualize tab
  - Installed automatically on first use
  - Requires a valid license to run

### Changed

- NSGA-III now auto-selects `dividing_parameter` from objective count and population size when set to `AUTO`/null
- Renamed the `TunnyRunDashboard` Rhino command to `TunnyRunOptunaDashboard` to distinguish it from the new Tunny Dashboard
- Renamed the Visualize tab's "Browser" ribbon group to "Dashboard"
- Improved UI responsiveness during optimization by making progress updates non-blocking
- Checking for a new version no longer hangs indefinitely if the network is slow or unresponsive
- The Python 3 component warning now suggests enabling "Run in Separate Process" to avoid the conflict, and is no longer shown when that option is already enabled

### Removed

- Removed the unused Pruner feature and its related UI

### Fixed

- Improved Python environment reinstall behavior on Windows, including notifying users when a Rhino restart is required
- When Python environment initialization fails, Tunny now shuts down cleanly and recommends reinstalling the Python environment from the application menu
- Once the Python interpreter has been shut down in a Rhino session it can't be restarted, so Tunny now asks the user to restart Rhino instead of leaving it half-initialized
- Installing the Python environment after Python had already been used in the same Rhino session used to leave the environment broken; Tunny now declines to install in that situation and installs automatically at the next start
- An install that failed or was interrupted partway is now retried at the next start instead of being treated as complete
- Failures during Python package installation are now detected and shown to the user, instead of reporting a broken environment as installed successfully
- If the Python runtime can't be initialized, Tunny now schedules a reinstall for the next start
- Plot generation errors no longer crash Rhino; an error message is shown instead
- Errors from the worker process (used by "Run in Separate Process") are now logged properly instead of being replaced by a secondary error
- Corrupted config files are now backed up before deletion and the user is notified, instead of being silently deleted
- Fixed CMA-ES and Restart CMA-ES samplers, which had stopped working due to upstream Optuna API changes
- Fixed CMA-ES and Restart CMA-ES using a hard-coded default population size instead of Optuna's automatic calculation
- Fixed garbled Japanese characters in the live chart
- Fixed a Rhino crash when restoring a Trial with a non-existent ID to Grasshopper
- Fixed some sampler settings being silently dropped when using "Run in Separate Process" (GA sampler mutation/crossover parameters; HEBO sampler's objective count)
- Fixed a crash on Rhino 7 (net48) when agreeing to the Terms of Use on first launch

## [1.4.2] -2026-04-03

### Fixed

- Suppressed `GIT_PYTHON_REFRESH` warnings during Python environment initialization to avoid unnecessary GitPython refresh messages when importing Optuna
- Excluded GA sampler runtime parameters from JSON/DataContract serialization to prevent serialization and deserialization issues

## [1.4.1] -2026-03-29

### Changed

- Hide the Expert tab in MainWindow UI
- Updated default preset button names in multi-objective sampler settings from product/tool-specific labels to behavior-based labels:
  - `Exploitation Default`
  - `Exploration Default`
  - Applied to HypE, NSGA-II, and SPEA-II settings pages
- Updated initial/default selection values in HypE, NSGA-II, SPEA-II, MOEA/D, and NSGA-III settings to make crossover/mutation behavior more explicit and consistent

### Fixed

- Optuna-Dashboard Rhino3dm visualization error

## [1.4.0] -2026-03-29

### Added

- Check agreement to Terms of Use on startup
  - User must agree before the UI opens
- NEW sampler support
  - Swarm Intelligence
    - PSO (Particle Swarm Optimization)
      - PSO sampler can use community mode
    - GreyWolf (Grey Wolf Optimization)
    - Whale (Whale Optimization Algorithm)
  - Bayesian Optimization
    - TuRBO (Bayesian Optimization with Trust Regions)
    - CARBO (Constrained robust Bayesian optimization of expensive noisy black-box functions with guaranteed regret bounds)
    - Robust GP (Robust Bayesian Optimization under Input Noise)
  - Evolution Algorithm
    - SPEA-II (Strength Pareto Evolutionary Algorithm II)
    - HypE (Hypervolume Estimation Algorithm)
      - These 2 samplers can use community mode
- Sampler variable type handling
  - Verified whether the sampler supports continuous or categorical variables and provided appropriate variable suggestions
- Show Confirmation whether to save optimization results for InMemory mode
  - When using InMemory mode, a confirmation dialog appears to ask whether to save the results after optimization is complete
- Support for local license
  - This is particularly useful for users in environments with restricted internet access or for those who prefer to manage their licenses locally.

### Changed

- Disable the second Live Chart when there is only one objective function
  - The second chart's checkbox is unchecked by default when single-objective optimization is used
- Made it clear that the UI's Timeout corresponds to the Study's Timeout
- The display category for samplers like Random has changed from Misc to Exploration in the UI
- HEBO supports multi-objective optimization and Human-in-the-loop optimization
- Significantly improved Python environment performance
  - By implementing a singleton pattern and eliminating the need to repeatedly launch Python environments, performance has been dramatically enhanced
- Including optunahub's samplers
  - Eliminated the need for git or internet connectivity, improving performance.
- Removed ForceReload option

### Fixed

- Null exception when handling large numbers of attributes
- Race condition in AttributeManager, ObjectiveManager, and ArtifactManager where values could become stale or empty due to concurrent access from the UI thread and worker thread during optimization
  - Cached manager results so worker thread reads from cache instead of accessing Grasshopper UI objects directly
  - Added IsNewSolutionCompleted flag to GrasshopperManager to ensure worker thread waits for all GetValues to complete after recalculation
  - Fixed SolutionManager.RecalculateAsync to subscribe to SolutionEnd event before triggering NewSolution, preventing a potential deadlock when the solution completes synchronously
- When the rhp license check encounters a load error, an exception occurs that prevents the Tunny UI from launching
  - To address this, the behavior has been modified to skip the license check and instead launch in Community Edition
- To avoid cases where the objective function value cannot be obtained under race conditions, we implemented a retry mechanism if the value is null.

## [1.3.2] -2025-11-06

### Added

- Cleanup for QuitFishingPath in Optimization solver initialize

### Fixed

- Optuna dashboard LLM feature's package dependency

## [1.3.1] -2025-11-02

### Fixed

- Version info typo

## [1.3.0] -2025-10-31

### Added

- Optuna-Dashboard LLM support
- LLM config UI
- Update macOS Tunny UI to improve usability and support LLM config
- Function limitation notification when using community mode
- Run internet connection check when optunahub sampler is selected to avoid optunahub sampler runtime error
- Support indefinite sampling
  - If you set Number of Trials "negative int" or "inf", continue optimization indefinitely
- Notification when in-memory optimization is saved to a persistent file
- Warning message for ongoing Python installation
- User notifications for missing config file and loading failures

### Changed

- Change Config file format Json to Toml
- Storage settings handling
  - Since support LLM config
- RunDashboard command in Grasshopper Tool strip and Rhino command show storage config UI
- Benchmark component variables digits
- Clean window hierarchy
  - Tunny window become not always top
- GP sampler change to recommend to use Human-in-the-Loop
- Move MessageBox to Tunny.Core csproj
- Update Tunny UI storage config to new one

### Fixed

- Add null check for incomplete trials in OutputTrialItem

### Removed

- net9.0 support

## [v1.2.1] -2025-09-28

### Fixed

- Do not load existing configuration file.

## [v1.2.0] -2025-09-26

### Added

- GP:Optuna support constrained multi-objective optimization
- Python3 component compatibility check
  - If Python3 component is located in Grasshopper document, Tunny may crash Rhino.

### Changed

- Clean GrasshopperIO code
- Improve AUTO sampler to enhance multi-objective optimization
- Update NSGAII sampler to improve optimization speed
- Replace Chromium to Webview due to reduce file size
- Improve IsFail Check to use ordinal ignore comparison
- UI initialize error message more helpful
- Improve message box useability
- Make settings.json load error handling more user friendly

### Fixed

- Version update notification typo
- Benchmark component GenePool digit handling
- FishEgg deserialize error
- Check Git-scm exist to avoid optunahub sampler download error
- Objective value is always 3.0 and trial state is not FAIL if IsFail attribute is true

## [v1.1.0] -2025-08-16

### Added

- Benchmark function components
  - To make it easier to understand the performance of Tunny's optimization algorithm
- Implicit Natural Gradient sampler
  - An improved version of CMAES that may converge faster in some cases

### Changed

- Update document page address
- Hide BoneFish component since it has bug
- Dashboard needs license

### Removed

- SQLite dependency
  - Discontinued support due to frequent dependency conflicts with other components and stability of use in Journal format

### Fixed

- Rhino7 (net48) build setting

## [v1.0.6-RC2] -2025-07-14

### Added

- Support multi objective optimization in GP:optuna
- Support mutation settings in MOEA/D
- Support CMA-ES and GP-Optuna in macOS
- Optimization result file path setting in macos
- AI support page link
- Tooltip to Tunny UI Ribbon buttons
- Show category variable in Tunny UI variable settings table
- Uniform X prob & Use child prob to vsbx setting
- Tunny update checker when wake up TunnyUI

### Changed

- Update RhinoCommon reference in LicenseManager and RhinoPlugin for Rhino9
- Update GH examples
- Make Tunny UI TopMost always
- Revit debug settings
- Update optuna to v4.4, optuna-dashboard v0.19

### Fixed

- pip failure when spaces are in the path
- When there are many trials, the output table becomes too large
- NSGA-II is not run in macos
- NSGA-II optimization repeatedly results in errors
  - fixed in optuna v4.4

## [v1.0.5-RC1] -2025-06-02

### Added

- Disable Rhino viewport updates during optimization checkbox in Settings/Misc tab.
  - The drawing to viewport stops, allowing faster optimization to be performed.
- Creating a file named quit.fishing in the .tunny_env folder to stop optimization.
- Optuna pruner support.
- Fully NEW UI
- Variables can now be set to log scale from the UI.
- Checkbox which minimize Rhino Window when start optimization
- Support some optunahub sampler.
  - Auto sampler, MOEA/D sampler, MO-CMA-ES sampler, DifferentialEvolution sampler, c-TPE sampler, HEBO sampler
- ConstructFishEggByCsv component
  - Make it easy to set FishEgg to use csv.
- Other Grasshopper component compatibility check.
- Support NetCore build
  - net7 for Rhino8
  - net9 for Rhino9
- Support mac Rhino8 and Rhino9
  - Both arm64 and x64
  - using eto UI
- Objective input values check
  - if null or list or tree input to objectives, Tunny throw error.
- Added error handling when an unexpected file path is entered in FishPrintByPath
  - support only bitmap type file.
- Tunny environment directory can open from Tunny fishing component menu items.
- Enhance GA base algorithm
  - Add mutation & crossover settings
- Add Command in Rhino
  1. `TunnyGetLicense` command which get Tunny license from cloud zoo.
  2. `TunnyRunDashboard` command which run optuna dashboard.

### Changed

- Default log file is set to "Verbose" with a retention period of 1 day.
- Dashboard & TT-DesignExplorer trial attribute handling.
  - Attribute values are shown in ParallelCoordinate plot in dashboard.
  - Attribute values are shown in graph & trial value table in TT-DesignExplorer.
- Stop log output to console.
- Disable window minimize button.
- No log output to the Rhino console.
- Human in the loop code was moved to the Optuna project to improve maintainability.
- Remove Geometry & Direction input from ConstructFishAttribute component.
  - Study direction can set in new Tunny UI.
  - If you need save geometry, Please use artifact feature.
- Update Grasshopper UI enable/disable timing.
  - Disable when Tunny UI wake up
  - Enable when Tunny UI closed
- For improve visibility, ConstructFishAttribute is colored.
- Improve result log file load speed.
  - Tunny was loading the result file when launching the UI, and when the log file was large, it took a long time to launch.
  - With this update, log files are now about 60 times faster to load.
    - What used to take about 5 minutes to load the results of 30,000 trials can now be loaded in about 5 seconds.
- Add Fish panel output to artifact info.
- Update ConstructFishEgg component
  - Add fill color
  - Add SkipIfExit input
- Update optuna v4.3

### Removed

- Geometry & Direction input in ConstructFisAttr component.
  - If you use Geometry, please use artifact.
  - Direction can set in New Tunny UI.

### Fixed

- Tunny UI wont wake up when rhino7(net4.8) version settings file deserialize.
- FishPrintByPath locks the image.
- Mesh could not be put directly into Artifact.
- Human in the loop exception with stop_flag.
- Even the multi-purpose Human in the loop specifies GP and the optimization does not flow, so TPE is chosen.
- Pareto Front plot with 3 objectives visualize error.
- Delegate initialize error when push run optimize button.
- If there is not examples dir in .tunny_env, tunny throw exception when Loading instruction.
- Use try-catch syntax to avoid LoadingInstruction exception.
- Same capture is saved when using FishPrintByCapture.
- SQLite library conflict to speckle

## [v0.12.0] -2024-06-22

### Added

- Help & Install Python menu strip items
- The initial value of FishEgg be the mean value X0 assumed for the first normal distribution of CMA-ES.
- FishAttr now allows you to specify the optimization direction for each objective function.
  - A value of 1 indicates maximization, while -1 indicates minimization.
- BruteForceSampler
  - It is a sampler of the total number of hits.
- Output result for TT-Design Explorer
- Optimization state output to fishing component
- Use component OBSOLETE feature
  - Old components are now marked "OLD" to indicate that they are older version.
- TPE gamma setting.
  - The smaller of the number input and 10% of the completed trials is the number of trials included in L(x).
  - The higher this number, the higher the exploitation of the completed trials.

### Changed

- When outputting results from TunnyUI, even if the number of objective functions in Grasshopper does not match the number of objective functions in the result file, the results can still be output.
- After optimization is finished, a window allows the user to choose whether to reinstate the results or not.
- The words "reflect" and "restore" are changed to "reinstate" to match the Galapagos expression.
- ModelNumber in the output section is changed to TrialNumber.

### Fixed

- Python install error when there is optuna dashboard process
  - Add check and kill the process method
- Rhino7 and Rhino8 compatibility
  - There was a difference in specifications between Rhino 7 (net48) and Rhino 8 (net7) when serializing its Version to JSON for saving settings.
- Optuna-Dashboard doesn't work when artifact-dir contains space.
- Fixed an error when there is no file in the path specified in FishPrintByPath.
- Rhino crashes when reinstating a value to a slider if the categorical value is a number.
- MessageBox is now not below the back of Grasshopper window.

### Security

- Bump scikit-learn 1.3.1 => 1.5.0

## [v0.11.1] -2024-05-10

### Added

- Ignore duplicate sampling setting

### Changed

- Bump optuna library
  - optuna 3.6.0 => 3.6.1
  - optuna-dashboard 0.15.0 => 0.15.1

### Fixed

- SolutionExpire timing was wrong when using ValueList.
- FishAttribute component "Attr" input index off by one error.

## [v0.11.0] -2024-03-20

### Added

- Bone Fish component
  - It is Tunny UI less mode component.
- Categorical optimization.
  - Sample gh file also added
- Log output.
  - Improved ease of support.
- Log level selector.
  - It is located in the Misc tab of the Settings tab.
  - There are three levels: "Verbose," "Debug," and "Information.
- New GP sampler support
  - This is related optuna 3.6
- Sample python code to create a gif animation.
- Tunny.Core csproj for improve develop environment.
- CI build with python.

### Changed

- DeconstructFish component output
  - To support categorical optimization, the variable output was split from "Variables" into "NumberVariables" and "TextVariables".
- Move FishPrint component to Print subcategory
- Move Construct & Deconstruct component ot Operation subcategory
- Use optuna.csproj sqlite handler instead of tunny.storage
- Improve result fish output to use new storage handler
  - The handler is independent from python process.
- Human in the loop mode support log storage format.
- Allows clustering with any combination of variables and objective function.
- Speedup optimization.
  - Do not recalculate irrelevant components.
  - Previously, all components were recalculated for each trial, but this has been changed so that components not involved in optimization are not recalculated
- Bump Python library
  - optuna-dashboard 0.14 to 0.15
    - csv can be downloaded from the trial table.
    - The Pareto Front and History plots can jump to the corresponding trial page when click dot plot.
    - Settings have been added to change the appearance of the plots.
    - When uploading surfaces with no thickness to Artifacts, both sides are rendered.
    - Human-in-the-loop works with journal storage
    - Fix overflow when preferential optimization
    - [see more detail](https://github.com/optuna/optuna-dashboard/releases/tag/v0.15.0)
  - optuna 3.5 to 3.6
    - New GP sampler support
    - Fixed bug in parallelization in log files
    - [see more detail](https://github.com/optuna/optuna/releases/tag/v3.6.0)

### Fixed

- When launching a window, if all the objectives are null, the window will not launch.
- Empty 3dm is always saved even if you want to save only images in artifact.
- FishEgg feature does not work.
- Fish Print by capture timing
  - Viewport capture at the end of all Grasshopper processing.

## [v0.10.0] -2024-01-27

### Changed

- Use new JournalStorage handler to improve stability.
  - old format journal storage result new can open in tunny.

### Fixed

- Does not work when human-in-the-loop continues.
- Error when reading older versions of JournalStorage.
- without constraint notification timing when output result.
- in-memory optimization result saving error.

## [v0.9.1] -2023-12-30

### Fixed

- Error generated due to missing path in settings on first startup.

## [v0.9.0] -2023-12-30

### Added

- The seed value can be specified in BayesianOptimization(GP).
- Support optuna artifact feature.
  - GeometryBase & FishPrint & file path are supported.
- Allows Trial to FAIL.
  - In contrast to the constraint, if the value of the objective function cannot be obtained properly due to divergence of the solution or other reasons, it can be reflected in the trial.
  - It works by inputting a bool value in the Attributes with the key "IsFAIL".
- Preferential optimization support.
  - Human-in-the-loop optimization with PreferentialOptimization for single-objective images, and human-in-the-loop optimization with sliders for multi-objective images.

### Changed

- Tunny Python runtime environment location to [UserProfile]/.tunny_env
- Moved settings file location to [UserProfile]/.tunny_env
- Storage's default path to the desktop.
  - Previously, it was in the same folder as the Tunny component .gha file.
- Default StudyName set to empty.
  - If you don't input a name in Tunny UI, study Name using GUID will be automatically inserted.

### Fixed

- The seed value of the sampler was not used.
- Failure to launch Optuna-Dashboard from tab.

## [v0.8.2] -2023-09-04

### Changed

- Stopped putting built files together in gha.
  - Because some people did not work in some environments
- If the objective function contains null for 10 consecutive times, optimization is stopped.
- Update python lib
  - bump up optuna v3.3 & optuna-dashboard v0.12.0 & some library

### Fixed

- NSGA-III supports constraints, but was getting a message that constraints are not taken into account

## [v0.8.1] -2023-07-30

### Added

- Debug log output button

### Changed

- Improved stability of python library installation
  - The library is now included from the beginning in whl format and the file is installed, eliminating the need to download it from the Internet.

## [v0.8.0] -2023-07-24

### Added

- Support Human-in-the-loop optimization
  - Input FishPrint into the objective to start it
  - Add 2 sample gh file
- Support CMA-ES with Margin
  - It allows for more efficient optimization in mixed integer problems.
- Support NSGA-III
  - For more than 3 objective optimization.
- Python sample code
- Open optuna dashboard menu item

### Changed

- When optimizing with CMA-ES, the with Margin option is enabled by default.
- Support multi constraints.
- Bump up optuna v3.2.0
- Bump up optuna-dashboard v0.10.2

### Removed

- Grid sampling.

### Fixed

- Error occurs when remaining time becomes negative
- GC behavior settings configured in the UI during optimization are not reflected in optimization

### Security

- Bump up scipy v1.10.0

## [v0.7.2] -2023-03-22

### Added

- Support Rhino PackageManager.
- Show Tunny icon in grasshopper ribbon.

## [v0.7.1] -2023-03-22

### Fixed

- bug where visualize and output did not work when using journal storage.

## [v0.7.0] -2023-03-21

### Added

- Display of estimated remaining time during optimization run.
- In-memory optimization mode.
  - Mode that works faster instead of saving optimization results during optimization.
- Support Journal storage.
  - Since saving to the sqlite storage format that had been used up to now sometimes resulted in errors during optimization, a different storage format was supported.
- Checkbox to toggle whether results are shown in the UI in Realtime.
  - There was a problem that the display of results on the UI in Realtime, which was added in v0.6, caused the optimization speed to gradually slow down.

### Changed

- Boolean to start only the first time, since the Python installer may start every time.
  - If you want to install it again, you can do so by checking the checkbox from Misc in the Settings tab.
- The most of the dll files are combined into a single gha file to improve usability.

### Fixed

- Enabled Optuna-Dashboard to work even if the filename contains spaces.
- The problem of saving the results of optimization in progress, etc., which causes an error and fails to save the results, can now be avoided by using JournalStorage.

### Security

- Bump torch from 1.12.0 to 1.13.1

## [v0.6.0] -2022-12-23

### Added

- Enable to save each visualize figure.
  - Interactive operations on the figure are kept because it is saved in html format, not as an image.
- Real-time display of trial number, best value, and Hypervolume in the UI.
- Created UI to set where to save optimization result files.
- SQLite handling in C#
  - Optimize result handling more smooth some case.
  - Previously, it used to read and handle python, which was sometimes slow, but now it calls SQLite directly from CS.
- Only non-dominated trial plot in pareto front.
- Boolean to skip the behavior of checking if the python library is installed in settings.
  - For some reason, the installer may be launched every time even if it is installed, so it can be forcibly skipped in the settings.
- FishEgg component
  - It is now possible to specify an individual of any variable and have it evaluated in the optimization first and foremost, rather than just setting up a variable completely by the sampler when conducting the optimization.
- Warn start CMA-ES support
  - The warm start CMA-ES setting has been added to the CMA-ES settings so that the information from the previous trials can be used.

### Changed

- When there are more than 10 params, the value of "Omit_values" is used instead of "params" to improve the visibility of the ParetoFront plot.
- Default name of optimization result file changed from "Tunny_Opt_Result.db" to "Fish.db".
- Easy-to-understand UI for creating study.
  - Study Create, Continue, and Copy are now clearly separated in the UI.
- Update visualize & output UI
  - Previously, the target study and objective function, variables could not be specified, but now they can be specified.
- Update optuna-dashboard to 0.8.0

### Deprecated

- Disable unused setting tab ui items

### Fixed

- Even if there was an error in the input to the Tunny component, a window could be launched and the button to perform optimization could be pressed, so we made sure that this would not happen.
  - Subject to the following.
    - No input for variable and objective.
    - The name of the objective is not unique.
    - Multiple items entered in Attr.

### Security

- Bump joblib from 1.1.0 to 1.2.0 in /Tunny/Lib
- Bump mako from 1.2.0 to 1.2.2 in /Tunny/Lib

## [0.5.0] -2022-09-03

### Added

- Hypervolume visualization
  - It is useful for determining convergence in multi-objective optimization.
- Clustering visualization
  - Clustering of results during multi-objective optimization makes it easier to evaluate solutions.
- BoTorch Sampler
  - This sampler use Gaussian Process and support multi-objective optimization.
- Quasi-MonteCarlo Sampler
  - [Detail](https://optuna.readthedocs.io/en/latest/reference/samplers/generated/optuna.samplers.QMCSampler.html) about this sampler.
- Support Constraint.
  - Only TPE, GP, NSGAII can use constraint.
- Sampler detail settings UI
  - Previously it was necessary to change the JSON file of the settings, but now it can be changed in the UI
- Enable Text Bake in the FishMarket component.
- Allows selection of NSGA-II crossover methods.
  - `Uniform`, `BLXAlpha`, `SPX`, `SBX`, `VSBX`, `UNDX`
- Ability to set Popsize on CMA-ES restart
- Run GC after trial when has geometry attribute or setting always run.
  - **This change probably make optimize slower before**
  - If you want to cut this setting, set the value of "GcAfterTrial" to 2 in Settings.json.
- Show LICENSE button in Tunny UI.

### Changed

- When genepool is an input, it now creates variable names using nicknames.
- The output of the Pareto solution was made to consider the constraints.
- Multivariate in TPE sampler default option is false to true
- Updated Optuna used to v3.0.0
  - Use `suggest_int` and `suggest_float` instead of `suggest_uniform` for more accurate variable generation in optimization
  - Random and Grid samplers now support multi-objective optimization
  - The format of the db file in which the results are saved has changed. Please note that it is not compatible with the previous one.

### Fixed

- The PythonInstaller window now has no text on the progress bar.
- When more than one Study exists, another Study Name is set and RunOpt no longer causes a Solver Error.
- The error does not occur when the Brep of Geometry of Attribute is null.

## [0.4.0] -2022-07-09

### Added

- Component CI build to get easily development build.
  - If you want to dogfooding, go right ahead!
- Param_FishAttribute component
- Construct Fish Attribute component
  - Component that creates attribute information to be attached to each trial of optimization
- Deconstruct Fish component
  - Component that separates optimization results into Variables, Objectives, and Attributes
- Deconstruct Fish Attribute component
  - Components that output each attribute
- Python package licenses to clearly state the license of each package.
- requirements.txt file to avoid conflict python packages versions.
- Implemented Timeout to stop optimization over time.
- Input components are now highlighted in color, as are other optimization components.

### Changed

- Component location on the Tunny tab.
- The output of the Tunny component is made into Fish, a type that summarizes the results.
- The Geometry input of the Tunny component has been changed to Attribute to allow more attribute information to be handled.
- When restoring the results from Tunny component as Fishes, those that the trial did not work and Objective could not get are not output.
- Update UI
  - The UI of the Restore tab was confusing, so the UI was modified to make it easier to understand which button to press and how the results are output.
- The progress bar on the Output tab has been made to show progress in a more understandable way.
- Error messages are displayed when the input to Tunny component is not appropriate, and inappropriate input wires are automatically removed.
- Error massage in python runtime is more clear.
  - Added error message when the number of objective does not match the existing Study.
  - Added error message when a Study with the same name exists but is used without Loading.

### Fixed

- Stopped sampling when there was no geometry input
- Once optimize output error, the component won't run again
  - I've tried to do a proper Dispose to fix this problem, but it still doesn't work sometimes.
- Optuna-DashBoard and storage relate functions do not work properly when a different Storage path is specified in Settings than the default.
- Pressing the stop button in output and the stop button in Optimize does not stop the operation.
- Components were in their normal color instead of blue.
- Once an error occurs in PythonRuntime, the optimization will not work after that.

## [0.3.0] -2022-05-03

### Added

- Use json to set sampler detail settings
  - Since the settings are saved in Json, the previous values set in the UI remain saved when the window is closed and reopened.
- UI for above detail settings
- If input "-10" in restore model number, Tunny output all result
- Fish component
  - Special GH_Param component for Tunny result to handle its result easier.
  - This is the result of your catching Tunny in a fishery called Optimization.
- FishMarket component
  - Feature to display results side by side in a viewport like a fish market.
- Version info to result rdb file
  - To avoid problems with different versions in the future
- Support Optuna-Dashboard
  - Real-time Web Dashboard for Optuna.
  - https://github.com/optuna/optuna-dashboard#features

### Change

- Combine Tunny component output into one called Fish.
- Component subcategory changed from Util to Tunny
- Model shape data recorded during optimization from a single mesh to multiple GeometryBases.
- Reduced size of distribution package
  - It used to include the dependent PythonPackage from the beginning, but it is now downloaded when it is started on Grasshopper.

## [0.2.0] -2022-05-02

### Added

- Restore progressbar
- Support Galapagos genepool input
- Result reflect button
  - This feature reflecting multi objective optimization result to slider & genepool to use input model number.
  - if input multi model number, the first one is reflect and popup notification about this.
- Support grid sampler

### Changed

- Restore feature was made asynchronous.
- Visualize graph axis name now use input objective's nickname.
- Update supported Rhino version to 7.13.
- Disable optimize window resize.

### Fixed

- Optimization does not stop when the value of Objective is null.
  - When the objective values is null, optimizer try to get another variable and resolve solution.
  - If it is 10 trial to get objectives in 1 optimize loop, optimizer throw error.
- Enable visualize param importances function
  - this function need sklearn, but tunny's python package doesn't include it.
- Optimize window UI is broken when using Hi-DPI environment.
  - Support multi DPI

## [0.1.1] -2022-04-17

### Fixed

- If there is no modelmesh input and use restore function, gh is crashed bug.

## [0.1.0] -2022-04-14

### Added

- Base Tunny component files.
- This CHANGELOG file to hopefully serve as an evolving example of a standardized open source project CHANGELOG.

---

## Template

## [X.Y.Z] -20xx-xx-xx

### Added

for new features.

### Changed

for changes in existing functionality.

### Deprecated

for soon-to-be removed features.

### Removed

for now removed features.

### Fixed

for any bug fixes.

### Security

in case of vulnerabilities.
