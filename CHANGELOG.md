# Changelog

All notable changes to this project will be documented in this file.

## [0.3.9] - 2026-12-19

### 💼 Other

- *(cpython)* Bump to v3.14.11

## [0.3.8] - 2026-11-25

### 💼 Other

- *(cpython)* Bump to v3.14.10

## [0.3.7] - 2026-10-03

### 💼 Other

- *(cpython)* Bump to v3.14.8

## [0.3.6] - 2026-08-06

### 💼 Other

- *(cpython)* Bump to v3.14.7

### 📚 Documentation

- Add project status and development notice to README

## [0.3.5] - 2026-06-10

### 💼 Other

- *(cpython)* Bump to v3.14.6

## [0.3.4] - 2026-05-15

### 💼 Other

- *(cpython)* Bump to v3.14.5

## [0.3.3] - 2026-04-08

### 💼 Other

- *(patches)* Remove armv8l-support.patch
- *(build.toml)* Set apply_patches = false

## [0.3.2] - 2026-04-08

### 💼 Other

- *(cpython)* Bump to v3.14.4

## [0.3.1] - 2026-02-04

### 💼 Other

- *(cpython)* Bump to v3.14.3

## [0.3.0] - 2026-01-19

### 🚀 Features

- *(module/env)* Set XDG_BIN_HOME
- *(module/env)* Set PYTHONHOME
- *(module/env)* Source .shrc if it exists
- *(module/customize)* [**breaking**] Implement proper update workflow
- *(module/customize)* Install pip by default
- *(build)* Add `rm_if` option to debloat patterns
- *(module/customize)* Validate HOME from env.sh
- *(module/customize)* Improve user-friendly messages

### 🐛 Bug Fixes

- *(module)* Ignore pip warnings about running as root
- *(module/customize)* Abort on env.sh source error
- *(module/customize)* Cleanup on extraction error
- Bundle CA certificates for HTTPS support
- *(build)* Handle missing NDK gracefully
- *(module/env)* Reset command hash after PATH modification

### 💼 Other

- Remove unnecessary libraries from distribution
- Delete 32-bit-support.patch

### 🚜 Refactor

- *(module)* [**breaking**] Automate system/bin updates on boot
- *(module/env)* Detect installation phase automatically
- *(module/customize)* Use PYTHONHOME instead of prefix

### 📚 Documentation

- *(readme)* Add comprehensive documentation

### 🎨 Styling

- Remove backticks for better readability

### ⚙️ Miscellaneous Tasks

- *(gitignore)* Ignore build config variants

## [0.2.2] - 2025-12-06

### 🐛 Bug Fixes

- *(module/update)* Correct zipUrl

### 💼 Other

- *(cpython)* Bump to v3.14.2

## [0.2.1] - 2025-12-03

### 🐛 Bug Fixes

- *(scripts/release)* Add optional 'v' prefix to version regex

### 💼 Other

- *(cpython)* Bump to v3.14.1

## [0.2.0] - 2025-10-12

### 🚀 Features

- *(module)* Add in-app update support
- *(scripts)* Add release automation script

### 🐛 Bug Fixes

- *(py2droid-update-bin)* Handle non-existent PATH entries

### 💼 Other

- *(cpython)* Add `--with-lto` flag
- *(module)* Debloat `include` directory
- *(cpython)* Drop 32-bit host builds
- *(cpython)* Bump to v3.14.0

### 🚜 Refactor

- *(scripts)* Rework build script
- *(config)* Align build.toml with the new build script
- *(module)* Rework installation logic
- *(py2droid-update-bin)* Improve code clarity

### 📚 Documentation

- *(readme)* Clean up and update README.md

### ⚙️ Miscellaneous Tasks

- Add cliff.toml
- Move CHANGELOG.md to the project root
- *(release)* Use git-cliff-action for release body generation
- *(patches)* Update for CPython v3.14.0

## [0.1.2] - 2025-08-16

### 💼 Other

- *(python)* Bump to 3.13.7
- *(module)* Bump to v0.1.2

### 📚 Documentation

- *(readme)* Update python version badge to 3.13.7

## [0.1.1] - 2025-08-09

### 💼 Other

- *(python)* Bump to 3.13.6
- *(module)* Bump to v0.1.1

### 📚 Documentation

- *(readme)* Update python version badge to 3.13.6

## [0.1.0] - 2025-06-14

### 🚀 Features

- *(scripts)* Implement build.py
- *(build)* Add initial build.toml
- *(module)* Initialize basic module structure
- *(patches)* Add 32-bit-support.patch
- *(patches)* Add armv8l-support.patch
- *(module)* Implement core functionality
- *(module)* Add py2droid-update-bin executable
- *(workflow)* Add workflow for automated build and release

### 💼 Other

- *(python)* Bump to 3.13.5 and update README

### 📚 Documentation

- *(readme)* Create initial README

### ⚙️ Miscellaneous Tasks

- Add .gitignore
