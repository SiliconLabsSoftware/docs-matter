# Set Up the Zephyr Workspace

The commands in this guide use a POSIX shell and assume the West workspace is `~/workspace`.

## Set Up Simplicity SDK for Zephyr

Follow the [Simplicity SDK for Zephyr Getting Started Guide](https://docs.silabs.com/zephyr/latest/zephyr-getting-started/getting-started-guide) to install the host tools, create the workspace, fetch the Silicon Labs binary blobs, and install the toolchain. For SiWx917, also flash the matching NWP firmware as described below.

Activate the workspace's Python virtual environment before running West commands:

```sh
cd ~/workspace
source .venv/bin/activate
```

## Install Build Prerequisites

The following dependencies are required to build and flash a Silicon Labs Zephyr Matter project. Make sure each tool is available in your `PATH`:

- [ccache](https://ccache.dev/)
- [CMake](https://cmake.org/)
- [Ninja](https://ninja-build.org/)
- [Simplicity Commander](https://www.silabs.com/software-and-tools/simplicity-studio/simplicity-commander)
- [Generate-Ninja](https://gn.googlesource.com/gn/)
  - Install version 2255 (git revision `97b68a0bb62b7528bc3491c7949d6804223c2b82`):
    - [windows-amd64](https://chrome-infra-packages.appspot.com/p/gn/gn/windows-amd64/+/M5OMdwdM_WZF_qMaGzvG8N4XGsyYE2iwrkfSndYS33EC)
    - [mac-arm64](https://chrome-infra-packages.appspot.com/p/gn/gn/mac-arm64/+/dT9rRoEhgNxHdbZdkWjBPA9Ly2zymLeVcj8WFYM-7VoC)
    - [mac-amd64](https://chrome-infra-packages.appspot.com/p/gn/gn/mac-amd64/+/Iq7Simx6mRrSf2Gd0mvhi4f9fcqrCEqerF5P-sg6NMsC)
    - [linux-amd64](https://chrome-infra-packages.appspot.com/p/gn/gn/linux-amd64/+/NE_8G-C-1QSR3Fzth11KzRynkGGK71LSQjiCBQaD6hoC)
    - [linux-arm64](https://chrome-infra-packages.appspot.com/p/gn/gn/linux-arm64/+/ShRYxFU6DWjF7ObSChtB73LSc9Fln0SDTuZFzHioFGwC)

`CMake`, `Ninja`, and `ccache` may also be installed through your system's package manager (for example, `winget` or `choco` on Windows, Homebrew on macOS, or `apt`/`dnf` on Linux). Install Simplicity Commander and GN using the links above.

## Add Matter to the Workspace

The Silicon Labs setup uses zephyr-silabs as the manifest repository. Verify its location:

```sh
cd ~/workspace
west config manifest.path
```

In `~/workspace/zephyr-silabs/west.yml`, add `self.import` under the existing `manifest:` key to import the `submanifests` directory:

```yaml
manifest:
  # ... existing manifest settings ...
  self:
    import: submanifests
```

Merge this setting into the existing manifest without replacing its projects or other settings. If your workspace uses a different manifest repository, add the setting to that repository’s manifest instead.

Create the following directory:

```sh
mkdir -p ~/workspace/zephyr-silabs/submanifests
```

Create `~/workspace/zephyr-silabs/submanifests/matter.yaml` with the following content:

```yaml
manifest:
  projects:
    - name: matter
      url: https://github.com/SiliconLabsSoftware/matter_sdk
      revision: release_2.10-1.6.1
      path: modules/lib/matter
      submodules:
        - path: third_party/editline/repo
        - path: third_party/jsoncpp/repo
        - path: third_party/nlassert/repo
        - path: third_party/nlio/repo
        - path: third_party/uriparser/repo
        - path: third_party/pigweed/repo
        - path: third_party/silabs/matter_support
```

Fetch Matter and its required submodules:

```sh
cd ~/workspace
west update
west list matter
```

Confirm that `west list matter` reports `modules/lib/matter`. If the project is not found, check the manifest import above. Matter's `zephyr/module.yml` registers it as the Zephyr module `connectedhomeip`.

## Create the Pigweed Environment File

The West workflow does not run the Matter bootstrap, which normally generates `build_overrides/pigweed_environment.gni`. If this file is missing, create an empty file as a workaround:

```sh
touch ~/workspace/modules/lib/matter/build_overrides/pigweed_environment.gni
```

### Flash the SiWx917 NWP Firmware

SiWx917 Matter applications require WiseConnect NWP connectivity firmware that matches the Zephyr and `hal_silabs` release in the workspace. Fetch the blobs if needed, then flash the NWP image with Simplicity Commander from the West workspace root:

```sh
cd ~/workspace
west blobs fetch hal_silabs
commander flash modules/hal/silabs/zephyr/blobs/wiseconnect/connectivity_firmware/standard/SiWG917-*.rps
```

If more than one `SiWG917-*.rps` file is present, flash the version listed in `modules/hal/silabs/zephyr/module.yml` under `# Network Co-Processor firmware for siwx91x`.

Repeat this step after you update Zephyr or the Silicon Labs binary blobs. Keep the NWP firmware, workspace modules, and Matter revision aligned to the same release.

The application UART console uses 115200 8N1. To print the NWP firmware version from the Zephyr shell, add `CONFIG_SIWX91X_VERSION_SHELL=y` to the application configuration in `examples/all-devices-app/zephyr/socs/siwg917m111mgtba.conf`. A SiWx917 debug build already enables this when the shell is on.

Continue with [All-Devices Application](03-all-devices-app.md).
