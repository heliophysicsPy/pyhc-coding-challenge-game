# SpacePy data for the Winter School

Stage the files in the working directory of the solution notebooks before playing. Downloads and database updates should take place outside the timed game.

| Tasks | What to stage |
| --- | --- |
| 25, 38, 47, 51 | Create `spacepy_mms_data/` and put the LASP [MMS1 MEC](https://lasp.colorado.edu/mms/sdc/public/files/api/v1/download/science?file=mms1_mec_srvy_l2_ephts04d_20201011_v2.2.1.cdf) and [MMS1 survey FGM](https://lasp.colorado.edu/mms/sdc/public/files/api/v1/download/science?file=mms1_fgm_srvy_l2_20201011_v5.263.0.cdf) files there. The solutions can also fetch missing files. Only 47 needs FGM. |
| 52, 55 | Save NOAA’s [ns71_150621_v1.10.ascii](https://www.ngdc.noaa.gov/stp/space-weather/satellite-data/satellite-systems/lanl_gps/version_v1.10/ns71/ns71_150621_v1.10.ascii) alongside the notebooks. |
| 61, 66 | Task 66 requires SpacePy 0.8.0 or later for `irbempy.trace_fieldline`. Preload SpacePy’s hourly OMNI database and leap-second table in the student environment. Check coverage for 2000-04-06 and 2015-06-21 through 2015-06-28. |
| 72 | Use SpacePy 0.8.0 with IGRF14 coefficients. Check that `spacepy.igrf.igrfcoeffs.datehigh` reaches 2030-01-01. The final 90-day sample is 2029-10-10. An older local coefficient file can override the bundled data. |
| 73 | Extract [pybats_demo_data.tgz](https://zenodo.org/records/7693203) so `swmf_ssi_north/` and `swmf_ssi_south/` sit alongside the notebooks. Each needs its GM and IE subdirectories. |

The [SpacePy tutorials](https://github.com/heliophysicsPy/summer-school-24/tree/818a4afd4a145b06aa15adc14b690f9417ccb1da/spacepy-tutorial) explain the MMS quaternion convention, GPS epoch, vertical Störmer coefficient and SWMF frame matching. Use the NOAA archive above in place of the old GPS download path. Task 41 also requires access to SSCWeb through HAPI.
