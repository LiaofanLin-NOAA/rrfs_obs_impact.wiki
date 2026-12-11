Use this tutorial to process MPAS-JEDI diagnostics from an RRFS retrospective
experiment on Gaea C6 or Ursa and display the results on GitHub Pages.

### On GitHub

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

### On Gaea C6 or Ursa

Clone your fork on the system where the JEDI diagnostics are stored.
For the demo repository:

```bash
git clone https://github.com/LiaofanLin-NOAA/rrfs_obs_impact_demo.git
cd rrfs_obs_impact_demo
```

(Optional) If you plan to use `--publish` with SSH, set the clone's remote once and
test authentication from that HPC system. Use your fork's SSH URL.



