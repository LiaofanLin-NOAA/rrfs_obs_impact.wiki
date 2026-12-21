Use this tutorial to process MPAS-JEDI diagnostics from an RRFS retrospective
experiment on Gaea C6 or Ursa and display the results on GitHub Pages.

## 1. One-time setup

### 1.1. On GitHub

1. Fork [rrfs_obs_impact](https://github.com/LiaofanLin-NOAA/rrfs_obs_impact)
   into your GitHub account.
2. In your fork, open **Settings → Pages**. Under **Build and deployment**,
   choose **Deploy from a branch**, select **`main`** and **`/docs`**, then
   click **Save**. This is a one-time setup for the repository. The first
   deployment may take a few minutes.
3. In both `docs/index.html` and `docs/obs_impact_time_series.html`, set
   `DEFAULT_ROOT` to the raw URL of the `data/` directory in your fork.
   Keep the trailing slash. The demo repository uses:

   ```javascript
   const DEFAULT_ROOT = 'https://raw.githubusercontent.com/LiaofanLin-NOAA/rrfs_obs_impact_demo/main/data/';
   ```

   Replace `LiaofanLin-NOAA/rrfs_obs_impact_demo` with your fork's owner and
   repository name. Commit both edits to `main`.
4. Once Pages deploys, open **Settings → Pages → Visit site**.
   [Open the RRFS Observation Impact demo](https://liaofanlin-noaa.github.io/rrfs_obs_impact_demo/)

### 1.2. On Gaea C6 or Ursa

Clone your fork on the system where the JEDI diagnostics are stored.
For the demo repository:

```bash
git clone https://github.com/YourAccount/rrfs_obs_impact.git
cd rrfs_obs_impact
```

(Optional) If you plan to use `--publish` with SSH, set the clone's remote once and
test authentication from that HPC system. Use your fork's SSH URL.

## 2. Set up each retrospective experiment

### 2.1. Check the RRFS experiment

1. In the RRFS workflow's `exp` directory, check `RETRO_PERIOD` in
   `exp.setup`. For example:

   ```bash
   export RETRO_PERIOD="2024050200-2024052800"
   ```

   Choose the portion of that period you want to process in the monitor.
2. Load the `pyDAmonitor` Python environment used for [`checkDA`](https://github.com/RRFSx/qrocoto/wiki/qrocoto#45-checkda). Run `checkDA ./`
   for your experiment and copy the **Assimilated observations** list exactly
   as reported. The Gaea demo uses
   `t187,q187,ps187,uv287,t120,q120,uv220,t133,q133,uv233`.
3. Locate the experiment's COM directory and verify the path to the
   `jdiag_*.nc` files for a cycle you plan to process.


### 2.2. Edit `config.yaml`

Update the fields below and keep the other settings from the repository
template. This example processes one day of the Gaea retrospective.

```yaml
mode: retro

retro:
  start_time: "2024050200"
  end_time: "2024050223"

experiment:
  name: gaea_retro_demo
  data_types: "t187,q187,ps187,uv287,t120,q120,uv220,t133,q133,uv233"
  data_path: /path/to/your/retro/com/rrfs/version/
  cycle_path_pattern: "{data_path}/rrfs.{ymd}/{hour}/jedivar/det/"
```

- `mode`: Set to `retro` for retrospective experiments.
- `start_time` and `end_time`: Enter quoted `YYYYMMDDHH` values in UTC. The script checks the start cycle and the end cycle, plus every hour in between.
- `name`: Choose a unique name for each experiment. By default, hourly text summaries are saved to `data/<experiment.name>/`.
- `data_types`: Copy the **Assimilated observations** list from `checkDA` exactly as reported.
- `data_path`: Set to the experiment’s COM directory.
- `cycle_path_pattern`: (Optional) Adjust only if the default pattern points to a different directory from the one containing the cycle’s `jdiag_*.nc` files.

### 2.3. Run the monitor

Use the command for the HPC system hosting your diagnostics.

**Generate summaries locally**

```bash
# Gaea C6
MACHINE=gaeac6 bash run.sh config.yaml

# Ursa
MACHINE=ursa bash run.sh config.yaml
```

To display the local summaries on GitHub Pages, commit and push the files under `data/<experiment.name>/`, or rerun the same command with `--publish`.


**Generate and publish summaries to GitHub**

```bash
# Gaea C6
MACHINE=gaeac6 bash run.sh config.yaml --publish

# Ursa
MACHINE=ursa bash run.sh config.yaml --publish
```

`--publish` requires the local `main` branch and working push access to
`origin`. It commits new hourly summaries and pushes to GitHub. If you ran
locally first, a second run with `--publish` can publish the existing
summaries.

## 3. Register the experiment and view the results

### 3.1. Add the experiment to the dashboard

Edit `docs/experiments.txt` in your fork and commit the change to `main`.
The first field must match `experiment.name` and the folder under `data/`.
The second field is the label shown in the dashboard.

```text
# folder | display label | optional URL of data folder
gaea_retro_demo|RRFS demo (Gaea)
ursa_retro_demo|RRFS demo (Ursa)
```

Two fields are enough when `DEFAULT_ROOT` points to the repository that
contains your summaries. Use the optional third field to give an experiment
a different raw data folder URL.


### 3.2. Open the GitHub Pages dashboard

1. On **Observation Impact**, select the experiment, enter the start and end
   dates and hours in UTC, and click **Display**. Check **Available / requested
   cycles**, then compare **Total impact / cycle**, **Observation count / cycle**,
   and **Impact / observation**.
2. On **OMB/OMA Time Series**, select the experiment and enter the same UTC
   window. Click **Display**. Choose one observation type from the
   **Data type** dropdown or click **Display all data types**. The plots show
   hourly observation counts and the minimum, mean, and maximum OMB/OMA
   departures when those statistics are available.

To retire an experiment from your dashboard, remove its entry from
`docs/experiments.txt`. You can also remove its published summary folder
from your fork if you no longer need those reports.







