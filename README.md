# apt-repo

APT repository hosted on GitHub Pages. Packages are built from various repos and published here for easy installation via `apt`.

## Adding the repository to a host

Run the following on the target machine to trust the signing key, add the repo, and install a package:

```bash
# Import the signing key
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://charlieh0tel.github.io/apt-repo/public.key | sudo gpg --dearmor -o /etc/apt/keyrings/charlieh0tel.gpg

# Add the repository
echo "deb [signed-by=/etc/apt/keyrings/charlieh0tel.gpg] https://charlieh0tel.github.io/apt-repo bookworm main" | sudo tee /etc/apt/sources.list.d/charlieh0tel.list

# Update and install
sudo apt-get update
sudo apt-get install rotaryclub   # or any other package
```

## Available packages

<!-- packages-start -->
| Source | Package | Description |
|--------|---------|-------------|
| [charlieh0tel/agent-tools](https://github.com/charlieh0tel/agent-tools) | **agent-tools** | Find running coding agents and their working directories |
| [charlieh0tel/asl-dmr-bridge](https://github.com/charlieh0tel/asl-dmr-bridge) | **asl-dmr-bridge** | ASL DMR Bridge |
| [charlieh0tel/centerclick-chrony](https://github.com/charlieh0tel/centerclick-chrony) | **ntp250-config** | CenterClick NTP250 configuration for Debian with chrony |
| [charlieh0tel/chronymon](https://github.com/charlieh0tel/chronymon) | **chronymon** | chronyd statistics recorder and web view |
| [charlieh0tel/cnsclockii](https://github.com/charlieh0tel/cnsclockii) | **cnsclockii** | CNS Clock II GPS receiver: check, set and hold it |
| [charlieh0tel/jackerymon](https://github.com/charlieh0tel/jackerymon) | **jackerymon** | Jackery Explorer power station monitor over BLE |
| [charlieh0tel/lantiq-exporter](https://github.com/charlieh0tel/lantiq-exporter) | **lantiq-exporter** | Prometheus exporter for a Lantiq/Falcon GPON ONT |
| [charlieh0tel/linux_stuff](https://github.com/charlieh0tel/linux_stuff) | **apt-daily-throttle** | Run apt daily jobs at low priority and a quarter of a CPU |
| [charlieh0tel/mc683xx-bdm](https://github.com/charlieh0tel/mc683xx-bdm) | **mc683xx-bdm** | Host command line, udev rule and firmware for the mc683xx CPU32 BDM pod |
| [charlieh0tel/peak-dca75](https://github.com/charlieh0tel/peak-dca75) | **peak-dca75** | Peak Atlas DCA Pro (DCA75) semiconductor analyzer: tests and curves |
| [charlieh0tel/renogymon](https://github.com/charlieh0tel/renogymon) | **renogymon-aprs** | Report Renogy BMS telemetry to APRS via direwolf |
|  | **renogymon-archiver** | Export Renogy BMS metrics from VictoriaMetrics to Parquet |
|  | **renogymon-archiver-puller** | Pull Renogy Parquet archives from the RPi4 over Tailscale |
|  | **renogymon-collector** | Collect Renogy BMS metrics to VictoriaMetrics, with a terminal UI |
| [charlieh0tel/rotaryclub](https://github.com/charlieh0tel/rotaryclub) | **rotaryclub** | Pseudo-Doppler radio direction finding |
| [charlieh0tel/smartclock](https://github.com/charlieh0tel/smartclock) | **smartclock-utils** | One-shot queries, diagnostics, and transcript capture for SmartClock receivers |
|  | **smartclockmon** | Logging daemon for a SmartClock receiver |
| [charlieh0tel/temper](https://github.com/charlieh0tel/temper) | **temper** | TEMPerGold/TEMPerHUM/TEMPer2 USB sticks: CLI |
| [charlieh0tel/tsproxy](https://github.com/charlieh0tel/tsproxy) | **tsproxy** | Expose a TCP service to a tailnet |
| [charlieh0tel/usbrelay-rs](https://github.com/charlieh0tel/usbrelay-rs) | **usbrelay-rs** | USB relay utilities |
| [charlieh0tel/weather-rs](https://github.com/charlieh0tel/weather-rs) | **weather-rs** | Weather reports (METARs, NWS forecasts and alerts) with text-to-speech |
| [charlieh0tel/wg-netns](https://github.com/charlieh0tel/wg-netns) | **wg-netns** | WireGuard in network namespaces |
| [PAARA-org/w6otx](https://github.com/PAARA-org/w6otx) | **w6otx** | W6OTX repeater power control |
<!-- packages-end -->

## Maintaining this repository

### Triggering a rebuild

The repository rebuilds automatically every day at 06:00 UTC, so new package releases will appear within a day with no additional setup. A rebuild can also be triggered manually:

The workflow runs in two jobs. `build` fetches the latest release of every
repository in `packages.tsv`, assembles the repository with `reprepro` and
signs it; `publish` takes what `build` produced and pushes it to `gh-pages`.
`build` runs `./check-config.sh` first and `./check-site.sh` on what it built
last, so a run that fails either publishes nothing and the previous
repository stays live.
They are separate so that the third-party action that publishes never runs in
a job where the signing key exists.

**Via the GitHub UI:** Go to [Actions → Update APT Repository](https://github.com/charlieh0tel/apt-repo/actions/workflows/update-repo.yml), click **Run workflow**, and confirm.

**Via the CLI:**
```bash
./kick-build.sh
```

This dispatches the workflow and watches the run until it finishes, exiting
non-zero if it fails.  Pass `--no-watch` to return as soon as it is dispatched.
It is a wrapper around:

```bash
gh workflow run update-repo.yml --repo charlieh0tel/apt-repo
```

### Checking a change

Every pull request runs `shellcheck`, `actionlint`, `./check-config.sh`
(`packages.tsv`, `conf/distributions` and `public.key` agree with each other
and with the scripts) and `./dry-run.sh`.  The dry run builds the whole
repository signed with a throwaway key, then points `apt-get update` at the
result; it publishes nothing and never sees the signing key.  It fails if a
package in `packages.tsv` is in no index, so release a package before listing
it.  All of them run locally too.

### Adding a source repo

To add a new source repository whose `.deb` releases will be included in this APT repo:

1. Add a line per package to `packages.tsv` (tab-separated: `owner/repo`, package name, description).  A repo that builds several packages gets one line for each:

   ```
   owner/new-repo	package-name	Short description
   ```

2. Run `./update-packages.sh` to regenerate the packages table in this README.

3. Optionally, configure the source repo to trigger an immediate rebuild whenever it publishes a release, rather than waiting for the daily cron.

   Add this job to the workflow that publishes the release, naming whichever job builds the package in `needs:`:

   ```yaml
   trigger-apt-repo:
     needs: build-deb
     # Only for tags, when the workflow also runs on branches or PRs.
     if: startsWith(github.ref, 'refs/tags/v')
     runs-on: ubuntu-22.04
     steps:
       - name: Trigger APT repo rebuild
         env:
           GH_TOKEN: ${{ secrets.APT_REPO_TOKEN }}
         run: gh workflow run update-repo.yml -R charlieh0tel/apt-repo
   ```

   `needs:` matters: without it the dispatch can fire for a release that failed to build, and the rebuild finds nothing to fetch.

   `gh workflow run`, not `repository_dispatch`: the token then needs `Actions:
   write` on this repository rather than `Contents: write`, which could push a
   commit to the workflow that holds the signing key. This workflow no longer
   accepts `repository_dispatch` at all.

   A job rather than a step, because a repo whose package is built by a reusable workflow has no step of its own to put this after. Where the release is published by a step in this same workflow, the same `Trigger APT repo rebuild` step can simply follow it.

   **Setup:**

   1. Create a fine-grained [Personal Access Token](https://github.com/settings/personal-access-tokens) restricted to the `charlieh0tel/apt-repo` repository, with `Actions: Read and write` and nothing else. (`Metadata: Read-only` is added for you and cannot be removed.) Not `Contents: Read and write`: that would let the token push a commit to `update-repo.yml`, the workflow that imports the GPG key.
   2. Add the token as a secret named `APT_REPO_TOKEN` in the source repository's settings (`Settings → Secrets and variables → Actions`).

   To apply the token to the source repos in `packages.tsv` at once, run
   `set-apt-repo-token.sh`. It takes no arguments and reads the token from the
   terminal, so the token stays out of your shell history and out of `ps`.

   The token can start workflows in this repository, and a secret is readable
   by anyone who can run a workflow in the repo holding it, so it goes only in
   repos whose push access we control.  A repo we do not control is listed in the
   script's `SKIP` table with the reason, rather than quietly left out.  Such a
   repo needs no dispatch job: the daily cron above fetches the latest release
   of every repo listed here, so its packages still land, with up to a day of
   lag.  To pick one up sooner, run the update workflow by hand:

   ```
   gh workflow run update-repo.yml -R charlieh0tel/apt-repo
   ```

## License

MIT
