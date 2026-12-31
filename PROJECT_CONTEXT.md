# BloodMon — Project Context and Technical Specification

**Document status:** Project brief / living specification  
**Specification baseline:** v1.0  
**Project name:** BloodMon  
**Primary language:** Blood  
**Target platform:** Linux  
**Repository:** https://github.com/SamRB-dev/BloodMon

---

## 1. Project summary

BloodMon is an advanced, keyboard-driven Linux system monitoring and administration application with a terminal user interface (TUI).

Its purpose is to bring useful system visibility and common administration tasks into one coherent terminal application. The intended feature set includes:

- Live system monitoring.
- Historical resource statistics.
- Linux service management.
- Process inspection and management.
- System and service logs.
- Storage and network information.
- A discoverable command palette.
- Contextual help and understandable error messages.

BloodMon should feel like a native terminal application, not a web dashboard compressed into a terminal window.

The project is being built in Blood. Its development should be grounded in what the language and available libraries actually support. Do not assume APIs from Rust, Ratatui, or another ecosystem exist in Blood.

## 2. Product vision and design principles

### 2.1 Product vision

Build a useful Linux control centre that a new Linux user can navigate without first learning a collection of command-line utilities, while still offering meaningful advanced controls to experienced administrators.

### 2.2 Core principles

1. **Discoverability:** Users should find actions through visible navigation, search, autocomplete, and descriptions rather than memorising commands.
2. **Explainability:** Important actions explain what they do and what consequences they may have.
3. **Safety:** Potentially disruptive operations must not execute silently. Use confirmation and appropriate privilege boundaries.
4. **Consistency:** Similar actions should behave consistently across modules and supported init systems.
5. **Progressive disclosure:** Show common information first; expose advanced details when requested.
6. **Actionable errors:** Error messages explain the failure, identify likely causes, and offer safe next steps.
7. **Capability awareness:** The UI reflects what the current operating system and init backend actually support.
8. **Keyboard-first usability:** The application is fully useful without a mouse.
9. **Modularity:** Separate UI, application state, system data collection, service backends, privilege handling, and persistence.
10. **Honest portability:** Unsupported features are identified rather than simulated or silently omitted.

### 2.3 Intended users

- Linux users who want an approachable system control centre.
- Developers who want quick visibility into system health and processes.
- Linux administrators who need service and log inspection.
- Users who prefer terminal workflows but do not want to memorise every system command.

The default experience should be approachable. Advanced operations remain available without dominating the main interface.

---

## 3. Visual design

### 3.1 Reference and direction

The user selected a btop-style terminal monitor screenshot as the visual reference. The desired aesthetic is dense, organised, and readable, with a dark charcoal-purple background and muted coloured panel accents.

This is **not** a bright green-on-black hacker aesthetic. The earlier cyberpunk direction was refined toward the supplied btop reference.

### 3.2 Initial colour tokens

These are approximate starting values, not verified pixel samples from the reference image. They should be centralised as theme tokens and adjusted after implementation.

| Token | Approximate value | Intended use |
|---|---|---|
| Background | `#242333` | Main terminal background |
| Surface / panel | `#343348` | Panel backgrounds |
| Mint green | `#83D9B0` | Healthy / active states |
| Dusty magenta | `#D78DB7` | Secondary graph and panel accent |
| Amber | `#F4A747` | Warnings |
| Soft cyan | `#83BDE8` | Informational highlights |
| Soft red | `#E87582` | Errors / critical states |
| Main text | `#E5E3ED` | Primary text |

### 3.3 Layout principles

- Box-drawn panel borders.
- Compact, information-dense panels.
- Small graphs and status indicators.
- Monospaced typography.
- Colour-coded states, with text labels as well so colour is not the only signal.
- Responsive layout based on terminal dimensions.
- Minimal visual clutter.
- Keyboard hints visible in context.
- Graceful behaviour in small terminal windows.

Do not hardcode colours throughout the application. Use a central theme representation.

---

## 4. Application modules

The planned application has seven primary modules.

| Module | Responsibility | Initial priority |
|---|---|---|
| Dashboard | System overview and health | P0 |
| Services | Service administration | P0 |
| Processes | Process inspection and control | P1 |
| Monitoring | Live and historical metrics | P1 |
| Logs | System and service logs | P1 |
| Storage | Filesystems and disk usage | P2 |
| Network | Interfaces and network statistics | P2 |

### 4.1 Dashboard

The dashboard should provide a live overview of the machine:

- Total CPU utilisation.
- Per-core CPU utilisation where available.
- RAM and swap usage.
- Disk utilisation and read/write activity where available.
- Network upload/download throughput.
- CPU temperature and hardware sensors where available.
- System uptime.
- Load averages.
- Running, stopped, and failed service counts where the backend can provide them.

The dashboard should support configurable refresh intervals. It must not block the UI while collecting data.

### 4.2 Service manager

The service manager is the flagship feature.

Planned operations:

- List services.
- Search and filter services.
- Inspect service details.
- Start, stop, and restart services.
- Reload service configuration where supported.
- Enable and disable automatic startup where supported.
- Mask and unmask services where supported.
- Inspect dependencies where supported.
- View service logs.
- Inspect service configuration and properties where supported.

Service information must distinguish:

- **Runtime state:** active, inactive, failed, activating, deactivating, or unknown, depending on backend.
- **Startup state:** enabled, disabled, static, masked, or backend-specific/unknown.
- **Backend:** systemd, OpenRC, runit, or s6.

Do not assume these state names or operations map perfectly across init systems. Use a common internal model with backend-specific capabilities and preserve useful native details where necessary.

If an operation is not supported by the active backend, show it as unavailable and explain why.

### 4.3 Process manager

Planned features:

- List running processes.
- Sort by CPU or memory.
- Search and filter.
- Inspect PID, owner, executable/command, and resource usage where available.
- Process tree where feasible.
- Send termination signals.
- Offer graceful termination before forceful termination.
- Require confirmation for disruptive actions.

Do not promise a generic “restart process” operation. Restart is generally a service/application lifecycle concept; for arbitrary processes, show appropriate inspection and termination actions.

### 4.4 Monitoring and history

Live metrics:

- CPU utilisation.
- Memory and swap usage.
- Disk I/O.
- Network throughput.
- Temperature sensors where available.

Historical metrics:

- CPU usage over time.
- RAM usage over time.
- Network throughput history.
- Disk activity history.
- Resource usage peaks.
- BloodMon-observed uptime/session history where appropriate.

Initial persistence proposal: a simple local append-only or otherwise straightforward history format with timestamps, sampling metadata, and configurable retention. Avoid introducing a database until the requirements justify it.

The collection interval, storage growth, retention, and behaviour after missed samples must be considered. Historical values should be labelled as sampled/observed data, not presented as perfect system accounting.

### 4.5 Logs and events

Planned features:

- System logs.
- Service-specific logs.
- Kernel logs where accessible.
- Failed-service diagnostics.
- Filtering by source, time, or severity where supported.
- Follow/tail mode where supported.

Log access varies by distribution, init system, and permissions. The UI should explain unavailable sources.

### 4.6 Storage

Planned features:

- Mounted filesystem overview.
- Capacity, used space, and free space.
- Mount points.
- Filesystem type where available.
- Disk usage warnings.
- Read-only inspection initially.

Mount/unmount and filesystem modification are not part of the initial release unless separately designed and safety-reviewed.

### 4.7 Network

Planned features:

- Network interface listing.
- Interface state.
- IP addresses.
- Network throughput.
- Basic connection statistics where available.

Network configuration changes are not part of the initial release. Start with monitoring and inspection.

---

## 5. Multi-init-system architecture

### 5.1 Supported targets

The intended targets are:

1. systemd
2. OpenRC
3. runit
4. s6

Implementation should be staged. Design a common service interface early, implement and validate systemd first, then add OpenRC, runit, and s6 adapters.

### 5.2 Adapter model

The UI and application core should call a common service-management interface. Backend-specific adapters translate those operations into native tools and data models.

Conceptually:

```text
TUI
 |
Application core
 |
Service manager interface
 |       |       |       |
systemd OpenRC  runit    s6
adapter adapter adapter adapter
```

Potential native tools include `systemctl`, `rc-service`, `rc-update`, runit utilities such as `sv`, and s6 utilities. Exact commands and semantics must be verified against each backend and target distribution before implementation.

### 5.3 Capability detection

At startup:

1. Detect the init system using reliable indicators.
2. Check that the necessary utilities are installed and usable.
3. Identify the backend's supported operations.
4. Initialise the matching adapter.
5. Show the detected backend and capability status in the UI.

Allow manual backend override for diagnostics and unusual environments, but do not let an override silently cause commands to run against an incompatible init system.

### 5.4 Normalised and native information

Use a normalised state model for common UI behaviour, but preserve backend-specific information where it is useful. Do not force inaccurate equivalence between systemd, OpenRC, runit, and s6.

---

## 6. Command palette and interaction model

The command palette is a core usability feature, not a late enhancement.

### 6.1 Opening and navigation

Proposed shortcuts:

- `Ctrl+K`: open command palette.
- `F1`: alternative way to open the palette or help, depending on context.
- `Esc`: close palette or return to the previous view.
- Up/down: navigate suggestions.
- `Enter`: select/execute the highlighted action.
- Tab: autocomplete or move between relevant fields where appropriate.

Exact key handling must be validated against the TUI library and terminal environment.

### 6.2 Search and natural-language-like matching

The palette should support:

- Partial matching.
- Fuzzy matching.
- Aliases and common synonyms.
- Search by action, module, service name, and process name.
- Context-aware ranking.
- Recently used commands.
- Favourites/pinned actions.

Examples:

| User input | Expected interpretation |
|---|---|
| `restart docker` | Find the Docker service and offer restart |
| `stop bluetooth` | Find the Bluetooth service and offer stop |
| `memory` | Open memory monitoring |
| `cpu` | Open CPU monitoring |
| `failed` | Show failed services |
| `logs nginx` | Open Nginx logs if available |
| `kill firefox` | Find Firefox processes and offer termination |
| `network` | Open network monitoring |

Matching should guide users to an action. It must not silently execute a potentially disruptive action merely because a phrase was typed.

### 6.3 Autocomplete

Autocomplete should work with entity names as well as command names.

Examples:

- `restart ` suggests available services.
- `logs ` suggests services and log sources.
- `inspect ` suggests services and processes.
- `kill ` suggests running processes, with clear process identity information.
- `monitor ` suggests CPU, memory, disk, and network views.
- `open ` suggests application modules.

Suggestions should show useful metadata such as service state, PID, or module description when available.

### 6.4 Context-aware commands

When the user is in the Services module, prioritise service actions. When in Processes, prioritise process actions. Context should improve ranking without hiding the ability to search all commands.

### 6.5 Command categories

- Navigation.
- System.
- Services.
- Processes.
- Monitoring.
- Logs.
- Storage.
- Network.
- Settings.

### 6.6 Three interaction modes

1. **Keyboard navigation:** direct shortcuts and movement through the interface.
2. **Command palette:** searchable, discoverable actions with autocomplete.
3. **Advanced command mode:** optional explicit command syntax for users who prefer it.

The advanced command mode must not be required for ordinary use.

---

## 7. Usability and help requirements

### 7.1 Progressive disclosure

Present information in three levels:

- **Simple:** common metrics, clear labels, basic actions, short descriptions.
- **Detailed:** service dependencies, process details, resource statistics, configuration information.
- **Advanced:** raw service properties, backend-specific operations, detailed logs, advanced configuration.

Advanced functionality should remain accessible without overwhelming first-time users.

### 7.2 Contextual explanations

Important operations must explain their consequences.

Example: disabling a service at startup should explain that this changes automatic startup configuration and does not necessarily stop the service immediately.

### 7.3 Built-in help

- Context-sensitive help.
- Visible keyboard shortcut hints.
- Command descriptions in the palette.
- First-run introduction.
- Error explanations with safe suggested next steps.

### 7.4 Error-message quality

Avoid unhelpful messages such as only `Permission denied`.

Prefer messages that identify:

- The operation that failed.
- The target service/process/resource.
- The underlying error or exit status where useful.
- Whether the issue is permissions, missing utilities, unsupported backend capability, or another failure.
- A safe next step, such as retrying through sudo authentication.

Do not claim an operation succeeded until the command/tool reports success and the resulting state has been checked where practical.

### 7.5 First-run experience

On first launch:

1. Detect distribution and init system where possible.
2. Check required utilities.
3. Identify supported capabilities.
4. Check sudo availability without unnecessarily requesting credentials.
5. Give a short navigation introduction.
6. Open the dashboard.

Avoid a lengthy setup wizard.

---

## 8. Privilege and security model

### 8.1 Selected approach

BloodMon runs as the normal user. Use `sudo` only for operations that genuinely require elevated privileges.

### 8.2 Security requirements

- Do not run the entire application as root by default.
- Prefer unprivileged read-only monitoring.
- Do not store sudo passwords.
- Do not implement custom password capture.
- Use argument-based process execution, not shell-string concatenation.
- Validate and constrain target identifiers such as service names.
- Preserve command exit codes and error output.
- Confirm disruptive actions.
- Do not execute arbitrary commands through the service-management interface.
- Keep privilege escalation paths narrow and auditable.

### 8.3 Interactive sudo

If sudo requires a password, the application should use a safe terminal interaction path. It may need to suspend or temporarily hand control back to the terminal, then restore the TUI after authentication. The exact design must be tested with the chosen TUI library and terminal.

Do not attempt to read or store the user's password inside the application.

### 8.4 Confirmation policy

| Action | Expected protection |
|---|---|
| Read system information | No confirmation |
| Inspect service | No confirmation |
| Start/restart service | Confirmation |
| Stop service | Confirmation |
| Disable service | Strong confirmation |
| Mask service | Strong confirmation |
| Terminate process | Confirmation |
| Force-kill process | Strong confirmation |

Confirmation wording should identify the exact target and likely consequence.

---

## 9. Configuration and data storage

### 9.1 Selected approach

Support both:

- User configuration under `~/.config/bloodmon/`.
- Portable configuration in a dedicated directory beside the executable or portable deployment.

Do not mix runtime data with the executable itself. Portable mode should use a clearly defined writable data directory.

### 9.2 Proposed configuration precedence

1. Explicit command-line configuration path.
2. Portable configuration, when portable mode is selected/detected.
3. User configuration under `~/.config/bloodmon/`.
4. Built-in defaults.

The precise precedence and portable-mode detection should be documented and tested before implementation.

### 9.3 Example layout

```text
~/.config/bloodmon/
├── config
├── themes/
│   └── default
└── history/
    └── metrics
```

This is a conceptual layout. File formats and extensions remain to be chosen.

### 9.4 Planned settings

- Refresh interval.
- Enabled dashboard panels.
- Default module.
- Theme.
- History retention.
- Init backend override.
- Keyboard shortcuts.
- Palette preferences.

---

## 10. Proposed internal architecture

Keep the implementation modular, but do not create empty modules or files before they are needed.

Conceptual boundaries:

- **Application core:** application state, events, navigation, lifecycle.
- **UI:** dashboard, service view, process view, monitoring view, logs, theme, command palette.
- **System collectors:** CPU, memory, storage, network, sensors.
- **Service layer:** common interface and init-system adapters.
- **Security:** narrowly scoped privileged operations.
- **History:** sampling, aggregation, persistence, retention.
- **Configuration:** loading, validation, defaults, portable mode.

Potential project structure after the project grows:

```text
bloodmon/
├── main.blood
├── package.blood
├── app/
├── ui/
├── system/
├── services/
├── security/
├── history/
├── config/
├── tests/
└── docs/
```

This is a target organisational concept, not an instruction to create all these directories immediately.

---

## 11. Development roadmap

### Phase 0 — Ecosystem and feasibility investigation

- Inspect the installed Blood version and official local skill/documentation.
- Search for relevant Blood packages before writing reusable components.
- Investigate TUI/terminal support.
- Verify terminal input, rendering, resize handling, colours, and restoration.
- Investigate safe process execution and output capture.
- Identify filesystem and system-information APIs.
- Record limitations and decisions.

### Phase 1 — TUI foundation

- Create the BloodMon project.
- Establish the main event loop.
- Create the first dashboard layout.
- Implement keyboard navigation.
- Apply the selected theme.
- Implement command palette foundation and contextual help.

### Phase 2 — System monitoring

- CPU and memory collectors.
- Disk and network metrics.
- Live updates without blocking rendering.
- Historical sampling and retention.

### Phase 3 — Service manager

- systemd detection.
- Service listing and inspection.
- Start, stop, restart, enable, and disable.
- Sudo integration.
- Error reporting and confirmation flows.

### Phase 4 — Other init systems

- OpenRC adapter.
- runit adapter.
- s6 adapter.
- Capability detection and compatibility testing.

### Phase 5 — Advanced administration

- Process manager.
- Logs and event viewer.
- Storage inspection.
- Network inspection.
- Configuration and themes.

### Phase 6 — Release preparation

- Security review.
- Error-handling review.
- Performance testing.
- Compatibility testing.
- Packaging and installation.
- Documentation and screenshots.

---

## 12. Definition of done for the intended 1.0

- [ ] Runs as an ordinary Linux user.
- [ ] Detects supported init systems.
- [ ] Shows accurate system metrics.
- [ ] Provides live and historical monitoring.
- [ ] Lists and inspects services.
- [ ] Supports available service operations.
- [ ] Handles sudo authentication without capturing or storing passwords.
- [ ] Provides process inspection and management.
- [ ] Displays system and service logs where supported.
- [ ] Supports user and portable configuration.
- [ ] Handles unsupported backend capabilities gracefully.
- [ ] Has a consistent keyboard-driven TUI.
- [ ] Has a searchable command palette with autocomplete.
- [ ] Provides contextual help and actionable error messages.
- [ ] Documents supported distributions, backends, and known limitations.

---

## 13. Current development environment and starting point

The following is the known development context at the time this document was created. Re-check it when development begins; do not assume it has not changed.

### Host and development environment

- Host OS: Windows 11.
- WSL2: Ubuntu 26.04.1 LTS.
- Architecture: x86_64.
- glibc: 2.43.
- Development workflow: WSL terminal and VS Code opened with `code .`.
- Clang 21 was installed in WSL.

### Blood installation

- Blood version installed: `0.0.28`.
- Compiler hash recorded during installation: `#de7e0ab5`.
- Store hash recorded during installation: `#b6a0044a`.
- Installed under `~/.blood/`.
- PATH was configured in the shell session using `export PATH="$HOME/.blood/bin:$PATH"`. Persistence in `~/.bashrc` was suggested but should be verified.

### Existing learning project

A small project named `blood-test` was created to validate the compiler and learn basic Blood syntax.

It successfully passed:

- `blood check`
- `blood run`
- `blood test`

The project had two passing tests, covering a greeting and basic task creation. This was an exploratory project, not the BloodMon application.

### Important WSL consideration

Service management depends on the WSL system configuration. Before implementing service operations, verify whether systemd is enabled and usable in the current WSL instance. WSL is a development environment, not proof that all target Linux distributions behave the same way.

---

## 14. Blood language and workflow constraints

Blood is still pre-1.0 in the installed environment. Verify syntax and package APIs against the installed version and official Blood documentation/skill before relying on them.

Known working commands from the initial setup:

```bash
blood check
blood test
blood run
```

Other CLI commands to investigate as needed include `blood lint`, `blood build`, `blood map`, and `blood pkg`.

Important known Blood conventions from the installed skill:

- Exported declarations and fields use `pub`.
- Read-borrow parameters are the default.
- Use `move` when ownership must be transferred.
- `mut` expresses mutable borrowing.
- Functions declare effects using `needs { ... }` and `fails { ... }`.
- `?` propagates errors.
- Blood syntax must not be guessed from Rust syntax.
- Check for existing standard-library or package functionality before implementing reusable helpers.
- Run tests during the inner development loop, and use the project's check/lint/test gates before considering work complete.

A compiler error is useful evidence. Prefer fixing code based on actual compiler diagnostics rather than guessing.

---

## 15. Collaboration and repository workflow

The project owner created the private Git repository:

**https://github.com/SamRB-dev/BloodMon**

The repository should become the source of truth for:

- This project brief.
- Technical decisions.
- Implementation.
- Tests.
- Known limitations.
- Future milestones.

Suggested repository documents as the project matures:

- `README.md`: installation, usage, screenshots, supported platforms.
- `PROJECT_CONTEXT.md`: this document.
- `ROADMAP.md`: milestones and progress.
- `ARCHITECTURE.md`: implementation architecture and design decisions.
- `CONTRIBUTING.md`: development workflow and conventions, if needed.
- `CHANGELOG.md`: user-visible changes, when releases begin.

Do not create all documents prematurely. This context document is the initial project brief.

### Recommended Git practice

- Keep the repository private while the project is experimental.
- Commit small, coherent changes.
- Use descriptive commit messages.
- Do not commit credentials, private keys, sudo passwords, personal logs, or sensitive machine data.
- Keep generated build artifacts out of version control unless Blood's tooling requires otherwise.
- Record meaningful architectural decisions when they are made.

### Working style

The project owner prefers a hands-on, iterative process:

1. Agree on a feature or small milestone.
2. Inspect relevant Blood APIs and existing project code.
3. Implement a small, testable increment.
4. Run Blood checks/tests locally.
5. Share compiler output or runtime behaviour.
6. Diagnose and refine together.
7. Update project documentation when a decision or capability changes.

Do not turn every implementation step into a language lecture. Explain concepts when they are relevant or requested. The primary goal is to build a useful, fun project.

---

## 16. Open technical questions

These are intentionally unresolved. Investigate them before committing to implementation choices.

1. Which Blood package currently provides the best TUI functionality, if one exists?
2. Does the available TUI support event-driven keyboard input, terminal resizing, colour, and alternate-screen restoration?
3. What is the idiomatic Blood approach for launching external processes and capturing stdout/stderr/exit status?
4. Which system metrics can be collected through Blood's standard library, and which require reading Linux pseudo-filesystems or invoking utilities?
5. What concurrency or asynchronous facilities are available and suitable for non-blocking sampling?
6. What persistent storage format is simplest and robust enough for metric history?
7. How should interactive sudo authentication coexist with the TUI event loop?
8. What exact capability model best represents differences between systemd, OpenRC, runit, and s6?
9. How should BloodMon behave on WSL, containers, and systems without a usable init manager?
10. What minimum terminal size should be supported, and how should panels adapt below it?

Do not resolve these questions by assumption. Record findings and the reasoning behind decisions.

---

## 17. Immediate next steps

1. Create/verify the private Git repository.
2. Keep this file as `PROJECT_CONTEXT.md` in its root.
3. Initialise the actual BloodMon project in the repository.
4. Inspect the installed Blood documentation and package catalogue for TUI and process APIs.
5. Write a short feasibility note with the discovered APIs and limitations.
6. Build a minimal TUI proof of concept before implementing system-management functionality.

**First implementation target:** a working BloodMon terminal screen with the chosen palette, a panel layout, keyboard navigation, and a discoverable command palette. Use mock/static system values initially if necessary; do not fake real monitoring data in a release build.

---

## 18. Change control

This document is a living specification. Update it when:

- A product requirement changes.
- A technical assumption is disproved.
- A backend capability is verified.
- An architectural decision is made.
- A milestone is completed.
- A known limitation is discovered.

Distinguish between:

- **Agreed requirement:** explicitly selected product behaviour.
- **Proposal:** a recommended design not yet implemented or validated.
- **Verified implementation:** behaviour confirmed by code and tests.
- **Open question:** requires investigation.

Do not describe a proposed feature as implemented merely because it appears in this document.
