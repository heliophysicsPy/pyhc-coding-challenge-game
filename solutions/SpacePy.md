# SpacePy data for the Winter School

Stage the files in the working directory of the solution notebooks before playing. Downloads and database updates should take place outside the timed game.

| Tasks | What to stage |
| --- | --- |
| 25, 38, 47, 51 | Create `spacepy_mms_data/` and put the LASP [MMS1 MEC](https://lasp.colorado.edu/mms/sdc/public/files/api/v1/download/science?file=mms1_mec_srvy_l2_ephts04d_20201011_v2.2.1.cdf) and [MMS1 survey FGM](https://lasp.colorado.edu/mms/sdc/public/files/api/v1/download/science?file=mms1_fgm_srvy_l2_20201011_v5.263.0.cdf) files there. The solutions can also fetch missing files. Only 47 needs FGM. |
| 52, 55 | Save NOAA’s [ns71_150621_v1.10.ascii](https://www.ngdc.noaa.gov/stp/space-weather/satellite-data/satellite-systems/lanl_gps/version_v1.10/ns71/ns71_150621_v1.10.ascii) alongside the notebooks. |
| 61, 66 | Preload SpacePy’s hourly OMNI database and leap-second table in the student environment. Check coverage for 2000-04-06 and 2015-06-21 through 2015-06-28. |
| 72 | Use SpacePy 0.8.0 with IGRF14 coefficients. Check that `spacepy.igrf.igrfcoeffs.datehigh` reaches 2030-01-01. An older local coefficient file can override the bundled data. |
| 73 | Extract [pybats_demo_data.tgz](https://zenodo.org/records/7693203) so `swmf_ssi_north/` and `swmf_ssi_south/` sit alongside the notebooks. Each needs its GM and IE subdirectories. |

The [SpacePy tutorials](https://github.com/heliophysicsPy/summer-school-24/tree/818a4afd4a145b06aa15adc14b690f9417ccb1da/spacepy-tutorial) explain the MMS quaternion convention, GPS epoch, vertical Störmer coefficient and SWMF frame matching. Use the NOAA archive above in place of the old GPS download path. Task 41 also requires access to SSCWeb through HAPI.

## Alternative for Task 66 under review

This option tests field-line tracing and projection at the same epoch as the scored task. Keep just one version of 66 in the draw.

**Prompt**
At 03:00 UTC on 2000-04-06, trace four T96 magnetic field lines starting on the GSE X axis at −6, −4, 4 and 6 Earth radii. Plot their projections onto the GSE X–Z plane. For each line, report the minimum field strength and the largest absolute GSE Y coordinate. Do the lines stay in the plane?

**Hint**
SpacePy 0.8.0 provides `irbempy.trace_fieldline`. The returned locations are in GEO. Give each point the same time before converting to GSE.

**Reference solution**

```python
import numpy as np
import matplotlib.pyplot as plt
from spacepy import coordinates as sc, irbempy, time as spt

epoch = "2000-04-06T03:00:00"
xs = [-6, -4, 4, 6]
ticks = spt.Ticktock([epoch] * len(xs), "ISO")
seeds = sc.Coords([[x, 0, 0] for x in xs], "GSE", "car", ticks=ticks)
traces = irbempy.trace_fieldline(ticks, seeds, extMag="T96")
fig, ax = plt.subplots(figsize=(9, 5))
for x, trace in zip(xs, traces):
    path = trace["loci"]
    path.ticks = spt.Ticktock([epoch] * len(path.data), "ISO")
    gse = path.convert("GSE", "car").data
    ax.plot(gse[:, 0], gse[:, 2], label=f"x = {x}")
    print(x, "minimum B (nT)", float(trace["Bmin"]),
          "maximum |Y| (Re)", np.abs(gse[:, 1]).max())
ax.add_patch(plt.Circle((0, 0), 1, color="grey"))
ax.set(aspect="equal", xlabel="GSE X [Re]", ylabel="GSE Z [Re]", title="T96 projected onto GSE X–Z")
ax.legend()
```

All four lines leave the plane. The largest absolute Y values range from about 0.67 to 0.97 Earth radii, so the projected curves hide some of the variation.
