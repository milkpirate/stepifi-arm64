# stepifi-arm64

arm64 builds of [voron69-bit/Stepifi](https://github.com/voron69-bit/Stepifi), a self-hosted STL
to STEP converter, published to this repository's `ghcr.io` namespace.

Upstream's image on Docker Hub (`voron69bit/stepifi`) is `linux/amd64` only. This repository holds
**no application code**: [`build.yml`](.github/workflows/build.yml) checks upstream out at a tag
and builds its own `Dockerfile` for `linux/arm64`, natively on a hosted arm64 runner.

- Weekly (Monday 04:41 UTC) for the latest upstream `vX.Y.Z` tag; nothing happens if that tag is
  already published. By hand: Actions, "Build arm64", `ref` for a given tag, `force` to rebuild.
- Result: `ghcr.io/<owner>/<repo>/stepifi:<tag>`, the same tag as upstream.

## One-time set-up

1. Create the repository on GitHub (public, so arm64 runners are free) and push.
2. After the first run, make the package public (Packages, the package, settings, visibility),
   or the cluster needs a pull secret for `ghcr.io`.

## Not verified

The Dockerfile installs FreeCAD 0.21.2 from conda-forge with micromamba. conda-forge publishes
FreeCAD for `linux-aarch64`, but I could not check that version 0.21.2 has an aarch64 build; the
first run shows it. If it fails there, the build fails at the `micromamba install` step.
