# Changelog

All notable changes to this project will be documented in this file.

This project adheres to [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and follows [Semantic Versioning](https://semver.org/).

## [0.1.3] - 2026-12-22

### Build system 🛠️

- Raise the minor version for a breaking change before 1.0 (#26)
- Update pin-project-lite to 0.2.19 (#35)

### CI/CD ⚙️

- Move shared workflows to v2.1 (#22)
- Open the release PR as the organisation's ci app (#24)
- Move to the shared workflows v3.2 (#28)
- Build, tag and release through the shared workflows v4.1.0 (#36)

### Fixed 🐛

- Update rust crate windows-sys to 0.101.0 (#30)
- Update rust crate rand to 0.10.5 (#31)
- Update non-major (#32)
- Update rust crate libc to 0.2.192 (#33)
- Update rust crate tokio to 1.55.0 (#34)

### Miscellaneous 🧹

- Update rust crate librelay to v0.1.2 (#21)
- Update svaroglab/.github action to v3 (#25)
- Update non-major (#23)
- Update rust crate clap to 4.6.9 (#27)
- Update rust crate clap to 4.6.10 (#29)

## [0.1.2] - 2026-11-11

### Build system 🛠️

- Track the lockfile and check it with cargo-deny (#18)

### Documentation 📚

- Position sockrelay as a named-pipe relay, with ssh-agent as an example

### Miscellaneous 🧹

- Update svaroglab/.github action to v2 (#19)

## [0.1.1] - 2026-11-05

### Fixed 🐛

- Update librelay to v0.1.1

### Tests ✅

- Cover relaying, accept retries and the server end to end

## [0.1.0] - 2026-10-31

### Added ✨

- Run under systemd only, on librelay

### Build system 🛠️

- Stop tracking the lockfile

### CI/CD ⚙️

- Check, test and release through the shared workflows (#2)

### Documentation 📚

- Keep the documentation in english only (#4)

### Miscellaneous 🧹

- Apply the repository skeleton
- Let renovate update dependencies through the shared preset

### Style 🎨

- Format with the skeleton's rustfmt configuration

### Tests ✅

- Keep child processes from holding a closed listener open (#3)
