# Installation and runtime prerequisites

## Required software

The README identifies SAGA GIS 9.12.4 and its `saga_cmd` CLI as the reference runtime. Bash is required by the current CLI-inspection pattern. A DEM is only needed for future terrain/hydrology examples, not for the CLI availability check.

Install SAGA GIS from the official [SAGA GIS project](https://saga-gis.sourceforge.io/) or a trusted OS distribution package. Select and record the exact release and OS/architecture; do not mix command-line binaries, module libraries, or data directories from different versions.

Verify:

```bash
saga_cmd --version
saga_cmd
```

The CLI-inspection pattern captures help output:

```bash
bash examples/01-cmd-basics/inspect-cli.sh build/saga-cli-help.txt
```

It does not execute terrain or grid algorithms. Inspect the output and remove only the generated `build/saga-cli-help.txt` artifact when finished.

**Status: SAGA 9.12.4 vendor/distribution install guidance and CLI check documented; no SAGA algorithm runtime is validated.**
