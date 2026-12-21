## 1. Background

This tutorial requires the basic setup described in [Tutorial 01: Set Up for an RRFS Retro](https://github.com/LiaofanLin-NOAA/rrfs_obs_impact/wiki/Tutorial-01:-Set-Up-for-an-RRFS-Retro).

The observation impact comparison tool supports two main use cases:

- **Two different real-time experiments or retros** over the same or different time windows. Examples include comparisons between a deterministic run and an ensemble member, two control runs with different configurations, a control run and a data-denial or data-addition experiment, or two different ensemble members.
- **The same real-time experiment or retro** over two different time windows.

## 2. General Guidance

This section uses two different RRFS retros over the same time window as an example.

On the **Obs. Impact Comparison** page, select the two experiments under **Experiment A** and **Experiment B**. Specify the start and end dates and hours in UTC for Experiment A, then click **Use A dates for B** to apply the same time window to Experiment B. Click **Display** to generate the comparison figures, as shown in Figure 1.  

Some observation types may be available in only one of the two experiments. To focus on observation types common to both experiments, enter the names of the observation types to be excluded in the **Exclude observation types** field, separated by commas (e.g., `adpsfc_ps181,adpsfc_ps187`).  The comparison figures will update automatically without requiring another click on **Display**, as shown in Figure 2.

<p align="center">
  <img src="images/tutorial02/fig01.png" width="90%">
</p>

<p align="center">
*Figure 1. Observation impact comparison between two RRFS retros over the same time window.*
</p>


<p align="center">
  <img src="images/tutorial02/fig02.png" width="90%">
</p>

<p align="center">
*Figure 2. Observation impact comparison between the same two RRFS retros after excluding selected observation types.*
</p>