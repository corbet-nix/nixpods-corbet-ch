# nixpods

`nixpods` declares Podman workloads as typed Nix options and translates them to Quadlet
unit files at build time. Containers, pods, networks and volumes are declared once; the
pure renderers in `lib/render.nix` turn each declaration into Quadlet INI text, and
`lib/build.nix` runs podman's own quadlet generator inside the Nix build sandbox with
`QUADLET_UNIT_DIRS` pointing at that text. The build fails if any expected `.service` file
is not produced. The generated units are installed through `systemd.packages`, with
`wantedBy` and `restartIfChanged` applied as `asDropin` overrides through
`systemd.services` / `systemd.user.services`.

The module surface is shared by two evaluation planes: NixOS (`nixosModules.nixpods`) and
system-manager on a foreign distribution (`systemManagerModules.nixpods`). The same
declaration renders on either plane; the two backend modules add only what is specific to
their plane.

Within the nix\* fleet, this repository owns the Podman/Quadlet concern. It takes
`system-manager` as a flake input, used only by `checks`; no sibling nix\* repository
currently lists `nixpods` as an input.

## How it works

1. `modules/containers.nix`, `pods.nix`, `networks.nix` and `volumes.nix` declare typed
   options. `modules/ripper.nix` is an appliance module that renders itself into
   `nixpods.containers.<name>`.
2. `lib/render.nix` converts a resolved option value into Quadlet `.container` / `.pod` /
   `.network` / `.volume` text. It is pure: no `config`, no module system, no derivations.
3. `modules/nixpods.nix` collects every enabled object, splits it by `rootless.uid`, and
   calls `lib/build.nix`'s `mkQuadletUnitPackage` for the rootful and rootless groups.
4. `mkQuadletUnitPackage` builds a `pkgs.runCommand` that invokes
   `podman-system-generator` or `podman-user-generator` and then checks that every expected
   `.service` file exists. Missing output fails the build.
5. Rootful units are installed through `systemd.packages`. The NixOS backend additionally
   installs rootless units and their overrides. The system-manager backend points generated
   `Exec*=` lines at the distribution's own podman and refuses rootless objects.

`lib/build.nix`'s header records that the function is a re-implementation of
`mirkolenz/quadlet-nix`'s `lib.nix::mkQuadletUnitPackage`.

## Flake outputs

The flake exposes two systems: `x86_64-linux` and `aarch64-linux`.

| Output | Contents |
|---|---|
| `nixosModules.nixpods`, `nixosModules.default` | `modules/nixos.nix`: the NixOS backend. |
| `systemManagerModules.nixpods`, `systemManagerModules.default` | `modules/system-manager.nix`: the system-manager backend. |
| `nixosModules.packages` | `modules/packages.nixos.nix`: installs `nixpods.packages` through `environment.systemPackages`. |
| `systemManagerModules.packages` | `modules/packages.arch.nix`: publishes `nixpods.packages` to `nixarch.packages.pacman` and `nixarch.packages.aur`. |
| `lib.render` | `lib/render.nix`: the pure renderers. |
| `lib.build` | `lib/build.nix`: `mkQuadletUnitPackage`. |
| `lib.options` | `lib/options.nix`: shared option fragments. |
| `checks.<system>.*` | `eval-tests`, `quadlet-generates-real-units`, `quadlet-honours-foreign-podman-path`, `system-manager-eval-tests`. |
| `packages.<system>.demo-malformed-container-fails-build` | A deliberately failing demo derivation, not a check. |
| `formatter.<system>` | `nixfmt-rfc-style`. |

## Usage

```nix
{
  inputs.nixpods.url = "github:example/nixpods"; # replace with this repository's URL
  inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";

  outputs = { self, nixpkgs, nixpods, ... }: {
    nixosConfigurations.host-a = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        nixpods.nixosModules.default
        {
          nixpods.containers.web = {
            image = {
              repository = "example.org/app";
              tag = "1.4.2";
              digest = "sha256:0000000000000000000000000000000000000000000000000000000000000000";
            };
            ports = [ "8080:80" ];
            volumes = [ "/srv/example/data:/data" ];
            health.cmd = "curl -f http://localhost/health";
          };
        }
      ];
    };
  };
}
```

The same declarations can be used on the system-manager plane by importing
`nixpods.systemManagerModules.default` instead of the NixOS module. On that plane podman is
expected at `/usr/bin/podman`; `nixpods.podman.path` can override that.

A pod, a network and a volume declared alongside a container:

```nix
{
  nixpods.pods.webpod = { };
  nixpods.networks.backend = {
    driver = "bridge";
    subnet = "192.0.2.0/24";
  };
  nixpods.volumes.data = { };

  nixpods.containers.web = {
    image = {
      repository = "example.org/app";
      digest = "sha256:0000000000000000000000000000000000000000000000000000000000000000";
    };
    pod = "webpod";
    network = "backend.network";
    volumes = [ "data.volume:/data" ];
  };
}
```

## Options

### `nixpods.containers`

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixpods.containers` | `attrsOf submodule` | `{ }` | Containers by name. |
| `nixpods.containers.<name>.enable` | `bool` | `true` | Generate and install this container. |
| `nixpods.containers.<name>.image.repository` | `str` | required | Image repository. |
| `nixpods.containers.<name>.image.tag` | `nullOr str` | `null` | Human-readable tag; never authoritative on its own. |
| `nixpods.containers.<name>.image.digest` | `nullOr (strMatching "sha256:[0-9a-f]{64}")` | `null` | Digest that pins the pulled image. |
| `nixpods.containers.<name>.image.allowFloatingTag` | `bool` | `false` | Permit an image with no digest; adds a warning naming the container. |
| `nixpods.containers.<name>.rootless.uid` | `nullOr int` | `null` | uid of the systemd `--user` manager; `null` means rootful. |
| `nixpods.containers.<name>.command` | `nullOr str` | `null` | Arguments appended after the image (Quadlet `Exec=`). |
| `nixpods.containers.<name>.entrypoint` | `nullOr str` | `null` | Override the image entrypoint (Quadlet `Entrypoint=`). |
| `nixpods.containers.<name>.user` | `nullOr str` | `null` | In-container user, name or `uid[:gid]` (Quadlet `User=`). |
| `nixpods.containers.<name>.pod` | `nullOr str` | `null` | Name of a `nixpods.pods.<name>` to join; rendered as `<name>.pod`. |
| `nixpods.containers.<name>.network` | `nullOr str` | `null` | Raw Quadlet `Network=` value. |
| `nixpods.containers.<name>.environment` | `attrsOf str` | `{ }` | Environment variables inside the container. |
| `nixpods.containers.<name>.volumes` | `listOf str` | `[ ]` | Raw `SRC:DEST[:OPTIONS]` volume specs. |
| `nixpods.containers.<name>.devices` | `listOf str` | `[ ]` | Host devices as `HOST[:CONTAINER][:PERMISSIONS]` (Quadlet `AddDevice=`). |
| `nixpods.containers.<name>.ports` | `listOf str` | `[ ]` | Port publish specs (Quadlet `PublishPort=`). |
| `nixpods.containers.<name>.waitForNetworkOnline` | `bool` | `true` | Add Quadlet's network-online dependency; `false` renders `[Quadlet] DefaultDependencies=false`. |
| `nixpods.containers.<name>.health.cmd` | `nullOr str` | `null` | Health command (Quadlet `HealthCmd=`); `null` disables the healthcheck. |
| `nixpods.containers.<name>.health.interval` | `str` | `"30s"` | `HealthInterval=`; inert unless `cmd` is set. |
| `nixpods.containers.<name>.health.timeout` | `str` | `"5s"` | `HealthTimeout=`; inert unless `cmd` is set. |
| `nixpods.containers.<name>.health.retries` | `unsigned int` | `3` | `HealthRetries=`; inert unless `cmd` is set. |
| `nixpods.containers.<name>.health.startPeriod` | `str` | `"5s"` | `HealthStartPeriod=`; inert unless `cmd` is set. |
| `nixpods.containers.<name>.oneshot` | `bool` | `false` | Render `Type=oneshot`; the container runs in the foreground to completion. |
| `nixpods.containers.<name>.restart.policy` | `enum [ "no" "on-success" "on-failure" "on-abnormal" "on-abort" "on-watchdog" "always" ]` | `"on-failure"` | systemd `Restart=` policy. |
| `nixpods.containers.<name>.restart.restartSec` | `unsigned int` | `5` | `RestartSec=`. |
| `nixpods.containers.<name>.restart.startLimitBurst` | `unsigned int` | `3` | `StartLimitBurst=`. |
| `nixpods.containers.<name>.restart.startLimitIntervalSec` | `unsigned int` | `600` | `StartLimitIntervalSec=`. |
| `nixpods.containers.<name>.restartIfChanged` | `bool` | `true` | Whether activation may restart the unit when its definition changed. |
| `nixpods.containers.<name>.wantedBy` | `listOf str` | `[ "multi-user.target" ]` | systemd targets that pull the unit in. |
| `nixpods.containers.<name>.extraUnitConfig` | `attrsOf (either str (listOf str))` | `{ }` | Extra `[Unit]` keys. |
| `nixpods.containers.<name>.extraContainerConfig` | `attrsOf (either str (listOf str))` | `{ }` | Extra `[Container]` keys. |
| `nixpods.containers.<name>.extraServiceConfig` | `attrsOf (either str (listOf str))` | `{ }` | Extra `[Service]` keys. |

Assertions for containers: an enabled container must have `image.digest` set or
`image.allowFloatingTag = true`; a `oneshot` container must use one of the five restart
policies systemd accepts for `Type=oneshot`; a `pod` reference must name a declared
`nixpods.pods.<name>`. An enabled container with no digest and `allowFloatingTag = true`
produces a warning naming it. Across all kinds, duplicate container/pod names and duplicate
generated service names are assertions.

### `nixpods.pods`

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixpods.pods` | `attrsOf submodule` | `{ }` | Pods by name. |
| `nixpods.pods.<name>.enable` | `bool` | `true` | Generate and install this pod. |
| `nixpods.pods.<name>.rootless.uid` | `nullOr int` | `null` | uid of the systemd `--user` manager; `null` means rootful. |
| `nixpods.pods.<name>.network` | `nullOr str` | `null` | Raw Quadlet `Network=` value for the pod's shared namespace. |
| `nixpods.pods.<name>.ports` | `listOf str` | `[ ]` | Pod-level port publish specs (Quadlet `PublishPort=`). |
| `nixpods.pods.<name>.restart.policy` | `enum [ "no" "on-success" "on-failure" "on-abnormal" "on-abort" "on-watchdog" "always" ]` | `"on-failure"` | systemd `Restart=` policy. |
| `nixpods.pods.<name>.restart.restartSec` | `unsigned int` | `5` | `RestartSec=`; the pod renderer does not emit this key. |
| `nixpods.pods.<name>.restart.startLimitBurst` | `unsigned int` | `3` | `StartLimitBurst=`. |
| `nixpods.pods.<name>.restart.startLimitIntervalSec` | `unsigned int` | `600` | `StartLimitIntervalSec=`. |
| `nixpods.pods.<name>.restartIfChanged` | `bool` | `true` | Whether activation may restart the unit when its definition changed. |
| `nixpods.pods.<name>.wantedBy` | `listOf str` | `[ ]` | systemd targets that pull the unit in. |
| `nixpods.pods.<name>.extraUnitConfig` | `attrsOf (either str (listOf str))` | `{ }` | Extra `[Unit]` keys. |
| `nixpods.pods.<name>.extraPodConfig` | `attrsOf (either str (listOf str))` | `{ }` | Extra `[Pod]` keys. |
| `nixpods.pods.<name>.extraServiceConfig` | `attrsOf (either str (listOf str))` | `{ }` | Extra `[Service]` keys. |

### `nixpods.networks`

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixpods.networks` | `attrsOf submodule` | `{ }` | Networks by name. |
| `nixpods.networks.<name>.enable` | `bool` | `true` | Generate and install this network. |
| `nixpods.networks.<name>.rootless.uid` | `nullOr int` | `null` | uid of the systemd `--user` manager; `null` means rootful. |
| `nixpods.networks.<name>.driver` | `nullOr (enum [ "bridge" "macvlan" "ipvlan" ])` | `null` | Quadlet `Driver=`; `null` leaves podman's default. |
| `nixpods.networks.<name>.internal` | `bool` | `false` | Restrict the network from reaching outside the host (Quadlet `Internal=`). |
| `nixpods.networks.<name>.subnet` | `nullOr str` | `null` | Quadlet `Subnet=`. |
| `nixpods.networks.<name>.gateway` | `nullOr str` | `null` | Quadlet `Gateway=`; meaningful alongside `subnet`. |
| `nixpods.networks.<name>.restartIfChanged` | `bool` | `true` | Whether activation may restart the unit when its definition changed. |
| `nixpods.networks.<name>.wantedBy` | `listOf str` | `[ ]` | systemd targets that pull the unit in. |
| `nixpods.networks.<name>.extraUnitConfig` | `attrsOf (either str (listOf str))` | `{ }` | Extra `[Unit]` keys. |
| `nixpods.networks.<name>.extraNetworkConfig` | `attrsOf (either str (listOf str))` | `{ }` | Extra `[Network]` keys. |

The network renderer always emits `NetworkDeleteOnStop=true`.

### `nixpods.volumes`

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixpods.volumes` | `attrsOf submodule` | `{ }` | Volumes by name. |
| `nixpods.volumes.<name>.enable` | `bool` | `true` | Generate and install this volume. |
| `nixpods.volumes.<name>.rootless.uid` | `nullOr int` | `null` | uid of the systemd `--user` manager; `null` means rootful. |
| `nixpods.volumes.<name>.restartIfChanged` | `bool` | `true` | Whether activation may restart the unit when its definition changed. |
| `nixpods.volumes.<name>.wantedBy` | `listOf str` | `[ ]` | systemd targets that pull the unit in. |
| `nixpods.volumes.<name>.extraUnitConfig` | `attrsOf (either str (listOf str))` | `{ }` | Extra `[Unit]` keys. |
| `nixpods.volumes.<name>.extraVolumeConfig` | `attrsOf (either str (listOf str))` | `{ }` | Extra `[Volume]` keys. |

### `nixpods.podman`

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixpods.podman.package` | `package` | `pkgs.podman` (the NixOS backend defaults it to `config.virtualisation.podman.package`) | Podman package whose quadlet binary generates the units. |
| `nixpods.podman.path` | `nullOr str` | `null` (the system-manager backend defaults it to `/usr/bin/podman`) | Absolute binary path written into the generated `Exec*=` lines; `null` uses `package`'s store path. |
| `nixpods.podman.requireMatchingMajor` | `bool` | `true` | Refuse a system-manager deploy when the generating and running podman differ in major version. |

On the system-manager plane, two pre-activation assertions are registered when anything is
declared: one checks that `nixpods.podman.path` is executable, and one compares its major
version with `nixpods.podman.package`. With `requireMatchingMajor = false` the version
report is still printed but the deploy is not refused.

### `nixpods.ripper`

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixpods.ripper.enable` | `bool` | `false` | Enable the on-demand optical-disc ripper appliance. |
| `nixpods.ripper.name` | `str` | `"ripper"` | The `nixpods.containers.<name>` the appliance renders into. |
| `nixpods.ripper.image.repository` | `str` | `"docker.io/rix1337/docker-ripper"` | Image repository. |
| `nixpods.ripper.image.tag` | `nullOr str` | `"manual-latest"` | Human-readable tag. |
| `nixpods.ripper.image.digest` | `nullOr (strMatching "sha256:[0-9a-f]{64}")` | `null` | Digest that pins the image. |
| `nixpods.ripper.image.allowFloatingTag` | `bool` | `false` | Permit an image with no digest; adds a warning. |
| `nixpods.ripper.device` | `str` | `"/dev/sr0"` | Host optical drive device node passed into the container. |
| `nixpods.ripper.outputDir` | `path` | required | Host directory written as the container's `/out`. |
| `nixpods.ripper.stateDir` | `path` | `"/var/lib/ripper"` | Host directory written as the container's `/config`. |
| `nixpods.ripper.puid` | `int` | `1000` | UID the container writes files as (`PUID`). |
| `nixpods.ripper.pgid` | `int` | `1000` | GID the container writes files as (`PGID`). |
| `nixpods.ripper.timeZone` | `nullOr str` | `null` | `TZ` inside the container; `null` passes no `TZ`. |
| `nixpods.ripper.privileged` | `bool` | `true` | Add `--privileged` to `PodmanArgs=`. |
| `nixpods.ripper.extraPodmanArgs` | `listOf str` | `[ ]` | Extra raw podman flags appended to `PodmanArgs=`. |

When enabled, the appliance creates `systemd.tmpfiles.rules` for `stateDir` and
`outputDir`, then renders into `nixpods.containers.<name>` with `oneshot = true`,
`wantedBy = [ ]`, `restartIfChanged = false`, `restart.policy = "no"`, the configured
device, the `/out` and `/config` mounts, `PUID`/`PGID` (and `TZ` when set) environment
variables, `GroupAdd=cdrom`, and `PodmanArgs=--privileged` when `privileged` is true.

### `nixpods.packages`

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixpods.packages.baseline` | `listOf str` | `[ "podman-compose" ]` | Baseline package names before backend mapping. |
| `nixpods.packages.archPackages` | `listOf str` | computed: `lib.unique baseline` | Pacman package names consumed by the Arch backend. |
| `nixpods.packages.aurPackages` | `listOf str` | computed: `[ ]` | AUR package names consumed by the Arch backend. |
| `nixpods.packages.nixosPackages` | `listOf str` | computed: `lib.unique baseline` | Nixpkgs attribute names installed by the NixOS backend. |

The NixOS backend installs the resolvable `nixosPackages` into `environment.systemPackages`
and fails evaluation, naming them, if any entry does not resolve in nixpkgs.

### Internal computed options

These are `readOnly` and `internal`; they are consumed by the plane backends and are not
intended as user input.

| Option | Type | Value |
|---|---|---|
| `nixpods.containers.<name>.ref` | `str` | `<name>.container` |
| `nixpods.containers.<name>.serviceName` | `str` | `<name>` |
| `nixpods.containers.<name>.text` | `str` | Rendered `.container` text. |
| `nixpods.pods.<name>.ref` | `str` | `<name>.pod` |
| `nixpods.pods.<name>.serviceName` | `str` | `<name>-pod` |
| `nixpods.pods.<name>.text` | `str` | Rendered `.pod` text. |
| `nixpods.networks.<name>.ref` | `str` | `<name>.network` |
| `nixpods.networks.<name>.serviceName` | `str` | `<name>-network` |
| `nixpods.networks.<name>.text` | `str` | Rendered `.network` text. |
| `nixpods.volumes.<name>.ref` | `str` | `<name>.volume` |
| `nixpods.volumes.<name>.serviceName` | `str` | `<name>-volume` |
| `nixpods.volumes.<name>.text` | `str` | Rendered `.volume` text. |
| `nixpods.build.systemUnits` | `nullOr package` | Rootful generated units, or `null` when none are declared. |
| `nixpods.build.userUnits` | `nullOr package` | Rootless generated units, or `null` when none are declared. |
| `nixpods.build.userOverrides` | `attrsOf raw` | `systemd.user.services` drop-ins for rootless units. |
| `nixpods.build.rootlessUids` | `attrsOf int` | `serviceName` to uid for rootless objects. |

## Rendered Quadlet keys

`lib/render.nix` maps the typed options to Quadlet keys as follows.

| Option | Rendered key |
|---|---|
| `image.repository`, `image.tag`, `image.digest` | `Image=` as `repository[:tag][@digest]` |
| `command` | `Exec=` |
| `entrypoint` | `Entrypoint=` |
| `user` | `User=` |
| `pod` | `Pod=<name>.pod` |
| `network` | `Network=` |
| `environment` | one `Environment=` line per entry |
| `volumes` | one `Volume=` line per entry |
| `devices` | one `AddDevice=` line per entry |
| `ports` | one `PublishPort=` line per entry |
| `health.cmd` | `HealthCmd=` |
| `health.interval`, `timeout`, `retries`, `startPeriod` | `HealthInterval=`, `HealthTimeout=`, `HealthRetries=`, `HealthStartPeriod=`, emitted only when `cmd` is set |
| `waitForNetworkOnline = false` | `[Quadlet] DefaultDependencies=false` |
| `oneshot = true` | `[Service] Type=oneshot` |
| `restart.policy` | `Restart=` |
| `restart.restartSec` | `RestartSec=` (containers only) |
| `restart.startLimitBurst`, `startLimitIntervalSec` | `StartLimitBurst=`, `StartLimitIntervalSec=` |
| `wantedBy`, `restartIfChanged` | drop-in on `systemd.services.<name>` / `systemd.user.services.<name>` with `overrideStrategy = "asDropin"`; not rendered into Quadlet text |

Pods render `[Unit] Description=`, `StartLimitBurst=`, `StartLimitIntervalSec=`,
`[Pod] Network=`, `PublishPort=`, and `[Service] Restart=`. Networks render `[Unit]
Description=`, `[Network] Driver=`, `Internal=` (only when true), `Subnet=`, `Gateway=`,
and `NetworkDeleteOnStop=true`. Volumes render `[Unit] Description=` and whatever
`extraVolumeConfig` contains. The rendered Quadlet text contains no `[Install]` section.

## Checks and tests

| Check | Kind | What it verifies |
|---|---|---|
| `checks.<system>.eval-tests` | Evaluation and pure render tests | Composes NixOS configurations through `lib.nixosSystem` and calls `lib/render.nix` directly. Covers image pinning and its opt-out, digest format, pod references, duplicate names, rootless linger warnings, `oneshot` restart rules, the ripper appliance, `asDropin`/`wantedBy` wiring, the packages module, and renderer output. A failing result throws at evaluation. |
| `checks.<system>.quadlet-generates-real-units` | Real build | Runs the generator on a container and a pod, then greps the generated units for a real `ExecStart=...podman run`, `Type=notify`, `NotifyAccess=all`, `Pod=` resolved to `BindsTo=`, the healthcheck flag, and the pod's reverse `Wants=`. |
| `checks.<system>.quadlet-honours-foreign-podman-path` | Real build | Builds with `podmanPath = "/usr/bin/podman"` and checks that `ExecStart=`/`ExecStop=` name that path, that `Type=oneshot` reaches the unit, that the device is passed through, and that `-d`/`--sdnotify=conmon` are absent. |
| `checks.<system>.system-manager-eval-tests` | Evaluation and real build | Composes a real system-manager configuration through `makeSystemConfig`, checks the generated `systemd.packages`/`systemd.services` entries, the pre-activation assertions, version-skew behaviour, the rootless refusal, and the ripper; then builds the generated unit and reads it back. |

`packages.<system>.demo-malformed-container-fails-build` is not a check. It feeds a
container with an unrecognized key through the same `mkQuadletUnitPackage` mechanism and is
expected to fail when built.

The checks are run by:

```sh
nix flake check
```

This evaluates and builds the checks for the current system. `--all-systems` extends the
evaluation and build to both declared systems. The deliberately failing demo is built
separately:

```sh
nix build .#demo-malformed-container-fails-build
```

That command is expected to fail.

CI uses the ccid runner. `.ci/ccid.toml` defines the selectors `native`, `eval`, `list` and
`all-systems`. `.ci/run-cached.sh` accepts `native,eval,list`, `native,list` or
`all-systems`. The `verify` job runs `native,list` on push and pull request; the `heavy`
job runs `all-systems` on manual dispatch. The script runs `nix flake metadata
--no-update-lock-file` and then the selected checks through `ccid cached`.

## Integration with sibling repositories

| Direction | Repository | Detail |
|---|---|---|
| Flake input | `nixpkgs` (`nixos-unstable`) | Provides packages, `lib`, and the NixOS evaluation used by checks. |
| Flake input | `system-manager` | Used only by `checks/system-manager-eval-tests.nix`; `systemManagerModules.nixpods` itself takes no input from it. Its `nixpkgs` input follows this flake's `nixpkgs`. |
| No input | sibling nix\* repositories | No sibling repository currently lists `nixpods` as a flake input. |
| Option-level dependency | `nixarch` | `modules/packages.arch.nix` writes `nixarch.packages.pacman` and `nixarch.packages.aur`; it is only usable alongside an `nixarch` module, but it is not a flake input of this repository. |

## Repository layout

| Path | Purpose |
|---|---|
| `flake.nix` | Flake outputs: modules, pure `lib`, checks, the demo package, and the formatter. |
| `modules/containers.nix` | `nixpods.containers.<name>` options, assertions and warnings. |
| `modules/pods.nix` | `nixpods.pods.<name>` options. |
| `modules/networks.nix` | `nixpods.networks.<name>` options. |
| `modules/volumes.nix` | `nixpods.volumes.<name>` options. |
| `modules/nixpods.nix` | Plane-neutral wiring: collects objects, builds units, installs through `systemd.packages`, defines `nixpods.podman` and `nixpods.build`. |
| `modules/nixos.nix` | NixOS backend: `virtualisation.podman`, rootless units, linger warning. |
| `modules/system-manager.nix` | system-manager backend: distribution podman path, pre-activation assertions, rootless refusal. |
| `modules/ripper.nix` | `nixpods.ripper` appliance. |
| `modules/packages.nix` | `nixpods.packages` baseline and backend-mapped outputs. |
| `modules/packages.arch.nix` | Arch/system-manager backend for `nixpods.packages`. |
| `modules/packages.nixos.nix` | NixOS backend for `nixpods.packages`. |
| `lib/render.nix` | Pure typed-option to Quadlet-INI translation. |
| `lib/build.nix` | `mkQuadletUnitPackage`: runs the generator and checks its output. |
| `lib/options.nix` | Shared option fragments: image pinning, rootless, restart, escape hatches, `wantedBy`, `restartIfChanged`. |
| `checks/default.nix` | Evaluation, render, package and real-build checks for the NixOS plane. |
| `checks/system-manager-eval-tests.nix` | system-manager evaluation checks and a real build of the generated unit. |
| `checks/demo-malformed-fails-build.nix` | The deliberately failing demo package. |
| `docs/gotchas.md` | Recorded findings about the generator and systemd behaviour. |
| `.ci/` | ccid check selection and runner script. |
| `.forgejo/workflows/` | Forgejo workflow adapters for the `verify` and `heavy` jobs. |

## Licence

Outbound licence is `MIT OR Apache-2.0`. See `LICENSE-MIT` and `LICENSE-APACHE`; every source file carries `SPDX-License-Identifier: MIT OR Apache-2.0`.
