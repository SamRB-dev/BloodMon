# BloodMon

**A Linux system monitor and administration TUI written in [Blood](https://github.com/anomalyco/blood).**

BloodMon aims to bring system monitoring and common Linux administration tasks into one keyboard-driven terminal application. The long-term scope includes live and historical resource monitoring, service management across multiple init systems, process inspection, logs, storage, and network information.

> **Early development:** BloodMon is currently in the planning and feasibility stage. Features described in the project context are goals, not implemented functionality. APIs and compatibility will be verified against the installed Blood toolchain before implementation.

## Project direction

- **Interface:** Dense, btop-inspired TUI with a charcoal-purple palette and muted mint, magenta, amber, and cyan accents.
- **Usability:** Searchable command palette, autocomplete, contextual help, and actionable error messages. Basic use should not require memorising commands.
- **Linux targets:** systemd first, followed by OpenRC, runit, and s6, with backend capability detection.
- **Security:** Run as the normal user; use sudo only for operations that require elevated privileges.
- **Monitoring:** Live metrics plus configurable local history.
- **Configuration:** User configuration and a portable mode.

## Development status

The immediate milestone is a small TUI proof of concept: terminal layout, theme, keyboard navigation, and the command-palette foundation. System metrics and service operations will be added only after the required Blood APIs and platform behaviour have been verified.

## Project documentation

See [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) for the detailed product specification, architecture direction, security requirements, roadmap, development environment, and open technical questions.

## Contributing

BloodMon is intended to be fully open source. Contributions, issue reports, and design discussions are welcome. During this early stage, please open an issue before making large changes so the architecture can stay coherent.

## License

MIT. See [LICENSE](LICENSE).
