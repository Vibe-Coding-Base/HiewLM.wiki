# hiewLM

**HIEW's essentials, on Linux and macOS.** A keyboard-driven binary viewer and
malware triage tool, in the spirit of HIEW - cross-platform, a single binary,
and safe to point at malware: the target file is data, never code.

hiewLM answers the question a malware analyst starts with - *is this file worth
my next hour, and why?* - and carries HIEW's way of working to the platforms
HIEW does not run on.

![Triage screen](https://raw.githubusercontent.com/Vibe-Coding-Base/HiewLM/main/assets/screenshots/triage.png)

## Pages

- **[Usage](Usage)** - every key, every command, the workflows they add up to.
- **[Developer guide](Development)** - architecture, how to add a format, a rule
  or a view, and the decisions behind the code.

## What it does

- **Triage in one keystroke** - hashes, packer/builder identification, structural
  anomalies, capabilities from imports, indicators, an entropy map: one screen.
- **Documents and images** - OLE2/OOXML/RTF/PDF/ZIP structure and findings, plus
  JPEG/PNG/TIFF metadata (EXIF/XMP, GPS) with identity fields flagged.
- **Plugins menu and a metadata scrub** - `P` gathers the tools for the open
  file; for a document or image it writes a copy with identity metadata removed.
- **Safe by construction** - a `no_exec` CI test fails the build if any path can
  load or run target content; `unsafe` is denied workspace-wide.
- **Detection rules are data** - APIs, packers, indicators and document
  signatures live in text files you can extend without a compiler.

![Folder triage queue](https://raw.githubusercontent.com/Vibe-Coding-Base/HiewLM/main/assets/screenshots/folder-triage.png)

The source, releases and issue tracker live in the
[repository](https://github.com/Vibe-Coding-Base/HiewLM).
