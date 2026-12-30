# Zeal Bridge

**A Windows desktop workspace for Gaussian calculations** · Public test release 07 · [简体中文](README.md)

Follow an optimization step by step. Match the convergence table to its geometry, measure a bond angle across frames, and check the relevant lines in the original log.

**[Download for Windows x64 · 205.8 MiB](https://zealbridge.zeal0711.cn/download)** · [Try the web example](https://zealbridge.zeal0711.cn/guide) · [Release notes](https://github.com/zeal0711/zeal-bridge/releases/tag/v07) · [Feedback](https://zealbridge.zeal0711.cn/feedback)

![The structure viewer with a 93-atom iron porphyrin derivative from a demonstration GJF](images/structure.png)

## Try a three-step optimization

Open the [practice log](https://zealbridge.zeal0711.cn/guide/zb-water-demo.log) in Zeal Bridge. The [matching GJF](https://zealbridge.zeal0711.cn/guide/zb-water-demo.gjf) contains the starting coordinates. These files are hand-written examples for learning the interface.

1. In Diagnostics, compare steps 2 and 3. Both force criteria pass at step 2, but both displacements are still above their thresholds. All four pass at step 3.
2. In Structure, show atom numbers and use **Ctrl** to select H2, O1 and H3 in that order. Follow the angle through 110.0°, 104.6° and 104.5°.
3. Export the measurements to Excel from Analysis. The example contains no frequency calculation.

The project overview groups calculation attempts by molecule and multiplicity. For individual jobs, inspect the termination message, follow the optimization trajectory, and review electronic and thermochemical results where the log provides them. The optional AI assistant can help interpret results and prepare an input draft for review. Zeal Bridge does not submit calculations.

## Get the portable build

Read the component terms on the [official download page](https://zealbridge.zeal0711.cn/download), download `Zeal-Bridge-07-Windows-x64.zip`, and compare its SHA-256 with [the checksums](SHA256SUMS.txt). Extract the entire archive into a new folder, open `Zeal Bridge 07` and double-click `Start.exe`.

> **Release 07 is unsigned.** Windows SmartScreen may block startup. Keep your system protections in place. If blocked, send your Windows version and the warning text via the [feedback form](https://zealbridge.zeal0711.cn/feedback).

GitHub's **Source code** archives contain this repository's documentation, screenshots and examples. The Windows application and [third-party sources and notices](https://zealbridge.zeal0711.cn/download#fingerprint) are distributed through the official site.

Log analysis and structure viewing work locally without an AI service. Review sharing preferences before using an external provider. Keep unpublished data, full logs and credentials out of feedback. [Privacy notice](https://zealbridge.zeal0711.cn/privacy)
