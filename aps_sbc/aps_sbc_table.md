# XDS processing of the APS SBC data sets of the beamline example data

This and future versions of the article are in XDSwiki (https://wiki.uni-konstanz.de/xds/index.php/APS_SBC_example_data).

This page is about six data sets of the [beamline example data](https://wiki.uni-konstanz.de/xds/index.php/Beamline_example_data) that were collected at the beamlines 19-ID (1u9c, 1vrg) and 19-BM (1vpa, 2fm1, 2fno, 3gse) of the Structural Biology Center (SBC) at the APS. The [table of all sweeps](#all-sweeps) is at the end; an entry in it is a link to its input file.

## The problem

The detectors ("APS1" in the frame headers) are CCDs with 3 x 3 modules and fibre-optic tapers. The deposited frames are raw, i.e. not corrected for spatial distortion: the image of each module is warped and misplaced by up to about 10 % of the detector width. The calibration itself is not in the deposits. Without a correction, XDS cannot process these frames properly.

## The approach

XDS reads the distortion of a detector from two tables, `X-GEO_CORR=` and `Y-GEO_CORR=`. Their values are in units of 1/100 pixel: corrected position = observed position + value. XDS reads them only with `DETECTOR=PILATUS` or `EIGER`; therefore the input files have `DETECTOR=PILATUS`. The calibration can be recovered from the Denzo .x files that some deposits contain: they list the indices and the predicted positions of all reflections.

- **19-BM (1vpa, 2fm1, 2fno, 3gse).** The tables [GX.19BM.cbf](https://wiki.uni-konstanz.de/pub/beamline-example-data/GX.19BM.cbf) and [GY.19BM.cbf](https://wiki.uni-konstanz.de/pub/beamline-example-data/GY.19BM.cbf) were derived from the .x files in the deposit of 2fno (`T2664_PeakH_1_*.x`). They fit all four data sets, although 3gse was measured in 2008 and the others in 2004. The frames of 3gse are not binned; for them the tables were enlarged to 3072 x 3072 pixels ([GX.19BM_3072.cbf](https://wiki.uni-konstanz.de/pub/beamline-example-data/GX.19BM_3072.cbf), [GY.19BM_3072.cbf](https://wiki.uni-konstanz.de/pub/beamline-example-data/GY.19BM_3072.cbf)).
- **19-ID, 1vrg.** The tables [GX.19ID_1vrg.cbf](https://wiki.uni-konstanz.de/pub/beamline-example-data/GX.19ID_1vrg.cbf) and [GY.19ID_1vrg.cbf](https://wiki.uni-konstanz.de/pub/beamline-example-data/GY.19ID_1vrg.cbf) were derived from the .x files in the deposit of 1vrg (`6684_1_E1_*.x` and `6684_1_E3_*.x`; the latter reach the corners of the detector).
- **19-ID, 1u9c.** The deposit has no .x files. The data were measured eight months after 1vrg, with the same detector, but two of its nine modules (top middle and right middle) no longer have the same calibration. The tables [GX.19ID_1u9c.cbf](https://wiki.uni-konstanz.de/pub/beamline-example-data/GX.19ID_1u9c.cbf) and [GY.19ID_1u9c.cbf](https://wiki.uni-konstanz.de/pub/beamline-example-data/GY.19ID_1u9c.cbf) are those of 1vrg for seven modules; the other two were fitted to the spots of 1u9c.

The Python script [bootstrap_geocorr.py](https://wiki.uni-konstanz.de/pub/beamline-example-data/bootstrap_geocorr.py) makes such tables from the XDS.INP of a sweep and its frames, in one of two ways:

- **With .x files** of the same detector: `python3 bootstrap_geocorr.py XDS.INP --denzo 6684_1_E1_*.x 6684_1_E3_*.x`. The .x files may belong to another sweep, but they should reach the corners of the detector: the script tells how far they reach, and gives the outer limit for `TRUSTED_REGION=`. The true distance of the detector can differ by several mm from the one in the header of the frames (19-BM: 6 to 12 mm); the script takes it from the .x files if they belong to the same sweep.
- **Without .x files:** `python3 bootstrap_geocorr.py XDS.INP`. The script measures the outlines of the modules, indexes the spots of the central module, and matches observed and predicted spots in all modules. The table is then refined with the `DX-CORRECTIONS.cbf` and `DY-CORRECTIONS.cbf` of CORRECT, as long as ISa and CC1/2 do not get worse. The script prints the percentage of matched spots for each module. With the same settings, its tables are as good as those from the .x files for 3gse and 2fm1_1. For 1vrg_4 and 1u9c_1 they are as good up to about 95 mm from the direct beam, but worse towards the corners, where few spots can be matched: Rmeas of 1u9c_1 at 1.40-1.35 Å is 156 % instead of 62 %. For the split crystal 1vpa the script warns that its table is not reliable, and the table is indeed wrong.

If there are .x files, they should be preferred.

## Processing a sweep again

1. Make a directory with the name of the entry, e.g. `1vpa_1`, and save its input file (link in the table) in it as `XDS.INP`. The header of the file has the download location of the data and the values of the table.
2. Unpack the frames and make a link `frames` to their directory, or change `NAME_TEMPLATE_OF_DATA_FRAMES=`.
3. Save the two tables (their names are in the header of the input file) in the same directory. For 2fno and 3gse, also make XPARM.XDS as described there.
4. Run `xds_par`.

If there are several sweeps of one crystal, `REFERENCE_DATA_SET=` names the `XDS_ASCII.HKL` of another sweep, for consistent indexing. XDS only warns if that file does not exist yet; repeat CORRECT when it does. To merge the sweeps, run `xscale_par` with the input file of the entry "(merged)", saved as `XSCALE.INP`.

## Results

| data | XDS resolution (Å) | notes |
|---|---|---|
| 1u9c (2 of 3 sweeps merged) | 1.23 | |
| 1vrg (2 of 4 sweeps merged) | 1.97 | |
| 2fm1 (6 sweeps merged) | 2.15 † | |
| 1vpa | 2.25 † | ISa 18.1; split crystal |
| 3gse | 1.82 † | ISa 21.2; ice rings excluded |
| 2fno | 1.87 † | ISa 12.4 (peak); 3 more sweeps, ISa 15.1-18.4; several lattices, see below |

† CC1/2 is significant in all shells up to the edge of the detector.

### Comparison with the PDB entries

Both data sets were cut at the same resolution. The values in brackets are for the highest shell.

| data | resolution (Å) | source | Rmeas (%) | I/σ(I) | CC1/2 (%) | Rwork / Rfree |
|---|---|---|---|---|---|---|
| 1u9c | 1.35 (1.40-1.35) | PDB | Rmerge 23.6 (36.8) | 53.7 (4.1) | - | 0.202 / 0.235 |
| 1u9c | 1.35 (1.40-1.35) | reprocessed | 6.8 (62.0) | 17.0 (1.8) | 99.8 (74.6) | 0.203 / 0.238 |
| 1vrg | 2.30 (2.38-2.30) | PDB | 13.7 (66.7) | 11.0 (1.7) | 99.0 (67.9) | 0.165 / 0.195 |
| 1vrg | 2.30 (2.38-2.30) | reprocessed | 13.4 (64.9) | 10.6 (1.7) | 99.5 (72.1) | 0.161 / 0.193 |
| 1vpa | 2.67 (2.77-2.67) | PDB | 12.5 (61.1) | 11.3 (2.3) | 99.1 (69.5) | 0.195 / 0.252 |
| 1vpa | 2.67 (2.77-2.67) | reprocessed | 17.9 (81.5) | 9.0 (2.3) | 98.7 (69.6) | 0.199 / 0.256 |
| 2fm1 | 2.25 (2.30-2.25) | PDB | 11.8 (66.5) | 13.7 (1.7) | 99.6 (77.2) | 0.153 / 0.205 |
| 2fm1 | 2.25 (2.30-2.25) | reprocessed | 10.9 (48.4) | 14.8 (3.3) | 99.7 (87.5) | 0.148 / 0.192 |
| 2fno | 2.00 (2.07-2.00) | PDB | 9.4 (25.0) | 14.0 (4.5) | 99.4 (95.9) | 0.196 / 0.245 |
| 2fno | 2.00 (2.07-2.00) | reprocessed (2fno_1) | 8.6 (23.7) | 11.8 (4.7) | 99.6 (96.4) | 0.197 / 0.244 |
| 3gse | 2.28 (2.34-2.28) | PDB | Rmerge 3.5 (11.9) | 21.7 (12.0) | - | 0.183 / 0.249 |
| 3gse | 2.28 (2.34-2.28) | reprocessed | 4.3 (11.1) | 21.4 (12.2) | 99.8 (99.3) | 0.183 / 0.256 |

- **Merging statistics.** For 1vrg, 1vpa, 2fm1 and 2fno, the PDB values were calculated from the unmerged intensities in the PDB entry. 1u9c and 3gse have none; their values are those of the PDB header, with Rmerge instead of Rmeas, and a highest shell of 2.34-2.30 Å for 3gse. I/σ(I) depends on the error model of the program.
- **Rwork and Rfree.** The model of the PDB entry was refined in the same way against both data sets (REFMAC5, 10 cycles of rigid-body and 10 of restrained refinement), with the free set of the depositors. The values are therefore not those of the publications (Rwork / Rfree 0.172 / 0.197 for 1u9c, 0.154 / 0.210 for 1vrg, 0.199 / 0.248 for 1vpa, 0.142 / 0.216 for 2fm1, 0.181 / 0.219 for 2fno, 0.193 / 0.252 for 3gse).
- **With all reprocessed data**, the same refinement gives 0.207 / 0.242 for 1u9c (1.17 Å), 0.181 / 0.213 for 1vrg (1.92 Å), 0.226 / 0.268 for 1vpa (2.26 Å), 0.151 / 0.197 for 2fm1 (2.15 Å), 0.205 / 0.249 for 2fno (1.87 Å) and 0.193 / 0.252 for 3gse (1.83 Å).
- **Summary.** Reprocessing improves 2fm1 and, slightly, 1vrg. 2fno is as good as the PDB entry; 1u9c, 1vpa and 3gse are slightly worse in Rfree. 3gse is less complete (89 % instead of 98 %), because the ice rings were excluded.
- **Correlation** of the reprocessed intensities with the squared structure factors of the PDB entry: 0.998 (1u9c), 0.996 (1vrg), 0.994 (1vpa), 0.995 (2fm1), 0.994 (2fno_1) and 0.993 (3gse).

### Notes

- **Resolution.** The limits use only the significance of CC1/2 (0.1 % level, marked `*` by XDS): the data were cut at the first shell that is not significant, and a limit halfway into that shell was kept if all shells remained significant. These are not optimised cutoffs. The outer shells of 1u9c and 1vrg are far from complete, because only the corners of the detector reach them.
- **Frame headers.** The distance in the header is too large by 2-3 % for 19-BM; for 19-ID it is right within 0.4 %. The headers have no beam centre, and their cell and space group are those of a template. The input files have the refined geometry.
- **1u9c.** Sweeps 1u9c_1 and 1u9c_3 were merged. 1u9c_2 was left out because Rfree is lower without it (0.238 instead of 0.245 at 1.35 Å); nearly all of its strong reflections at low resolution (d > 2.8 Å) are overloaded.
- **1vrg.** Sweeps 1vrg_3 and 1vrg_4 were merged; they have the same wavelength, and the PDB entry also consists almost only of these two. With all four sweeps, the merging statistics are better (CC1/2 78 % instead of 72 % at 2.38-2.30 Å), but Rfree is practically the same (0.192 instead of 0.193). The right half of the right middle module is defective, and was masked.
- **Duplicates.** The frames of 1vpa_2 and 1vrg_5 to 1vrg_8 are the same as those of 1vpa_1 and 1vrg_1 to 1vrg_4 (archive `allimgs.tbz` inside the deposit).
- **2fno.** The crystal has several lattices with the same cell, e.g. a twin domain that is turned by 180 degrees about c. IDXREF takes a different one from sweep to sweep, mostly not the strongest. Therefore the input files have the orientation of the strongest lattice as XPARM.XDS in their header, and COLSPOT and IDXREF are not run.
- **1vpa.** The crystal is split; about half of the spots belong to the lattice that was integrated.
- **Offset and gaps.** Unexposed pixels of these detectors have a value of about 210; `OFFSET=` takes this into account. Between the modules there are gaps without signal, about 100 pixels wide (binned frames) for 19-BM and 10-40 for 19-ID. They are masked with `UNTRUSTED_QUADRILATERAL=` or `MINIMUM_VALID_PIXEL_VALUE=`. The latter must stay well below the background; otherwise it removes weak background pixels, and the intensities become too low.
- **DIALS.** The tables could serve as lookup maps, with the opposite sign (dx = -GX/100, dy = -GY/100 pixels). This has not been tested, and dxtbx has no format class for these frames.

## All sweeps

| entry | PDB | PDB space group | PDB cell (a b c / α β γ) | PDB resolution (Å) | XDS space group | XDS cell (a b c / α β γ) | XDS resolution (Å) | ISa | CC1/2 highest shell (%) (shell, Å) | direct beam X Y (pixels, refined) | remark |
|---|---|---|---|---|---|---|---|---|---|---|---|
| [1u9c_1](https://wiki.uni-konstanz.de/pub/beamline-example-data/XDS.INP.1u9c_1) | 1U9C | P 43 | 66.18 66.18 53.91 / 90 90 90 | 1.35 | P43 (78) | 66.16 66.16 53.91 / 90 90 90 | 50-1.17 † | 16.24 | 15.7* (1.24-1.17) | 1538.7 1581.9 | db-h; merged with db-l (1u9c (merged)); distortion tables derived from the Denzo .x files of 1VRG (same detector), two moved modules from the spots of 1u9c; OFFSET= 211 |
| [1u9c_2](https://wiki.uni-konstanz.de/pub/beamline-example-data/XDS.INP.1u9c_2) | 1U9C | P 43 | 66.18 66.18 53.91 / 90 90 90 | 1.35 | P43 (78) | 66.18 66.18 53.96 / 90 90 90 | 50-1.17 † | 14.45 | 20.4* (1.24-1.17) | 1538.7 1581.9 | db-v; not merged: nearly all strong reflections at low resolution (d > 2.8 A) are overloaded; distortion tables as for 1u9c_1 |
| [1u9c_3](https://wiki.uni-konstanz.de/pub/beamline-example-data/XDS.INP.1u9c_3) | 1U9C | P 43 | 66.18 66.18 53.91 / 90 90 90 | 1.35 | P43 (78) | 66.16 66.16 53.90 / 90 90 90 | 50-1.43 | 17.55 | 21.1* (1.52-1.43) | 1538.8 1581.8 | db-l; very weak background: OFFSET= 186 instead of 206; distortion tables as for 1u9c_1 |
| [1u9c (merged)](https://wiki.uni-konstanz.de/pub/beamline-example-data/XSCALE.INP.1u9c) | 1U9C | P 43 | 66.18 66.18 53.91 / 90 90 90 | 1.35 | P43 (78) | 66.16 66.16 53.90 / 90 90 90 | 50-1.23 |  | 21.4* (1.27-1.23) |  | XSCALE of db-l and db-h |
| [1vpa_1](https://wiki.uni-konstanz.de/pub/beamline-example-data/XDS.INP.1vpa_1) | 1VPA | P 61 | 144.23 144.23 53.72 / 90 90 120 | 2.67 | P61 (169) | 144.20 144.20 53.67 / 90 90 120 | 50-2.25 † | 18.05 | 15.4* (2.39-2.25) | 769.8 769.1 | split crystal; distortion tables derived from the Denzo .x files of 2FNO (same detector); OFFSET= 212 |
| 1vpa_2 | 1VPA | P 61 | 144.23 144.23 53.72 / 90 90 120 | 2.67 |  |  |  |  |  |  | duplicate of 1vpa_1 (same frames inside allimgs.tbz) |
| [1vrg_1](https://wiki.uni-konstanz.de/pub/beamline-example-data/XDS.INP.1vrg_1) | 1VRG | P 21 21 21 | 113.92 162.21 187.12 / 90 90 90 | 2.30 | P212121 (19) | 113.87 162.26 187.18 / 90 90 90 | 50-2.17 † | 12.89 | 90.0* (2.30-2.17) | 769.0 769.1 | sweep 6684_1_E1; distortion tables derived from the depositors' Denzo .x files; OFFSET= 209 |
| [1vrg_2](https://wiki.uni-konstanz.de/pub/beamline-example-data/XDS.INP.1vrg_2) | 1VRG | P 21 21 21 | 113.92 162.21 187.12 / 90 90 90 | 2.30 | P212121 (19) | 113.99 162.36 187.28 / 90 90 90 | 50-2.17 † | 12.92 | 64.5* (2.30-2.17) | 769.0 769.0 | sweep 6684_1_E3; distortion tables derived from Denzo .x files as for 1vrg_1 |
| [1vrg_3](https://wiki.uni-konstanz.de/pub/beamline-example-data/XDS.INP.1vrg_3) | 1VRG | P 21 21 21 | 113.92 162.21 187.12 / 90 90 90 | 2.30 | P212121 (19) | 114.06 162.43 187.33 / 90 90 90 | 50-1.92 † | 14.59 | 21.3* (2.03-1.92) | 769.0 769.0 | sweep 6684_2; merged with E2 (1vrg (merged)); distortion tables derived from Denzo .x files as for 1vrg_1 |
| [1vrg_4](https://wiki.uni-konstanz.de/pub/beamline-example-data/XDS.INP.1vrg_4) | 1VRG | P 21 21 21 | 113.92 162.21 187.12 / 90 90 90 | 2.30 | P212121 (19) | 113.94 162.30 187.23 / 90 90 90 | 50-2.12 † | 14.61 | 77.3* (2.25-2.12) | 769.0 769.1 | sweep 6684_1_E2; see 1vrg_3; distortion tables derived from Denzo .x files as for 1vrg_1 |
| 1vrg_5 | 1VRG | P 21 21 21 | 113.92 162.21 187.12 / 90 90 90 | 2.30 |  |  |  |  |  |  | duplicate of 1vrg_1 (same frames inside allimgs.tbz) |
| 1vrg_6 | 1VRG | P 21 21 21 | 113.92 162.21 187.12 / 90 90 90 | 2.30 |  |  |  |  |  |  | duplicate of 1vrg_2 (same frames inside allimgs.tbz) |
| 1vrg_7 | 1VRG | P 21 21 21 | 113.92 162.21 187.12 / 90 90 90 | 2.30 |  |  |  |  |  |  | duplicate of 1vrg_3 (same frames inside allimgs.tbz) |
| 1vrg_8 | 1VRG | P 21 21 21 | 113.92 162.21 187.12 / 90 90 90 | 2.30 |  |  |  |  |  |  | duplicate of 1vrg_4 (same frames inside allimgs.tbz) |
| [1vrg (merged)](https://wiki.uni-konstanz.de/pub/beamline-example-data/XSCALE.INP.1vrg) | 1VRG | P 21 21 21 | 113.92 162.21 187.12 / 90 90 90 | 2.30 | P212121 (19) | 113.94 162.30 187.23 / 90 90 90 | 50-1.97 |  | 14.7* (2.02-1.97) |  | XSCALE of 6684_1_E2 and 6684_2 (same wavelength, as in the PDB entry) |
| [2fm1_1](https://wiki.uni-konstanz.de/pub/beamline-example-data/XDS.INP.2fm1_1) | 2FM1 | P 21 21 21 | 95.61 100.41 149.65 / 90 90 90 | 2.25 | P212121 (19) | 95.54 100.29 149.45 / 90 90 90 | 50-2.22 † | 22.02 | 90.7* (2.35-2.22) | 769.7 769.2 | sweep 9850_2; merged with the 5 others (2fm1 (merged)); distortion tables derived from the Denzo .x files of 2FNO (same detector); OFFSET= 211 |
| [2fm1_2](https://wiki.uni-konstanz.de/pub/beamline-example-data/XDS.INP.2fm1_2) | 2FM1 | P 21 21 21 | 95.61 100.41 149.65 / 90 90 90 | 2.25 | P212121 (19) | 95.55 100.36 149.43 / 90 90 90 | 50-2.22 † | 24.01 | 69.3* (2.35-2.22) | 769.6 769.2 | sweep 9850_1; distortion tables derived from Denzo .x files as for 2fm1_1 |
| [2fm1_3](https://wiki.uni-konstanz.de/pub/beamline-example-data/XDS.INP.2fm1_3) | 2FM1 | P 21 21 21 | 95.61 100.41 149.65 / 90 90 90 | 2.25 | P212121 (19) | 95.60 100.52 149.49 / 90 90 90 | 50-2.15 † | 23.31 | 81.4* (2.28-2.15) | 769.7 769.3 | sweep 9850_4; distortion tables derived from Denzo .x files as for 2fm1_1 |
| [2fm1_4](https://wiki.uni-konstanz.de/pub/beamline-example-data/XDS.INP.2fm1_4) | 2FM1 | P 21 21 21 | 95.61 100.41 149.65 / 90 90 90 | 2.25 | P212121 (19) | 95.68 100.42 149.69 / 90 90 90 | 50-4.52 † | 24.39 | 99.5* (4.79-4.52) | 770.7 769.1 | sweep 9850_5 (535 mm header, 1.5 deg frames); distortion tables derived from Denzo .x files as for 2fm1_1 |
| [2fm1_5](https://wiki.uni-konstanz.de/pub/beamline-example-data/XDS.INP.2fm1_5) | 2FM1 | P 21 21 21 | 95.61 100.41 149.65 / 90 90 90 | 2.25 | P212121 (19) | 95.60 100.38 149.48 / 90 90 90 | 50-2.14 † | 20.62 | 51.8* (2.27-2.14) | 769.6 769.2 | sweep 9850_3; distortion tables derived from Denzo .x files as for 2fm1_1 |
| [2fm1_6](https://wiki.uni-konstanz.de/pub/beamline-example-data/XDS.INP.2fm1_6) | 2FM1 | P 21 21 21 | 95.61 100.41 149.65 / 90 90 90 | 2.25 | P212121 (19) | 95.70 100.57 149.71 / 90 90 90 | 50-4.53 † | 26.02 | 99.4* (4.80-4.53) | 770.8 769.1 | sweep 9850_6 (535 mm header, 1.5 deg frames); distortion tables derived from Denzo .x files as for 2fm1_1 |
| [2fm1 (merged)](https://wiki.uni-konstanz.de/pub/beamline-example-data/XSCALE.INP.2fm1) | 2FM1 | P 21 21 21 | 95.61 100.41 149.65 / 90 90 90 | 2.25 | P212121 (19) | 95.60 100.52 149.49 / 90 90 90 | 50-2.15 † |  | 65.4* (2.20-2.15) |  | XSCALE of 9850_1 to _6 |
| [2fno_1](https://wiki.uni-konstanz.de/pub/beamline-example-data/XDS.INP.2fno_1) | 2FNO | C 1 2 1 | 110.20 50.26 117.66 / 90 115.72 90 | 2.00 | C2 (5) | 110.02 50.26 117.55 / 90 115.627 90 | 50-1.87 † | 12.40 | 93.9* (1.98-1.87) | 769.3 769.4 | sweep T2664_PeakH_1 (MAD, peak); crystal with several lattices: the strongest one was integrated; distortion tables derived from the depositors' Denzo .x files (T2664_PeakH_1_*.x); OFFSET= 209 |
| [2fno_2](https://wiki.uni-konstanz.de/pub/beamline-example-data/XDS.INP.2fno_2) | 2FNO | C 1 2 1 | 110.20 50.26 117.66 / 90 115.72 90 | 2.00 | C2 (5) | 110.10 50.28 117.64 / 90 115.617 90 | 50-2.22 † | 16.36 | 98.6* (2.36-2.22) | 769.8 769.4 | sweep T2664_remo_1 (MAD, remote); several lattices, OFFSET= and distortion tables derived from Denzo .x files as for 2fno_1 |
| [2fno_3](https://wiki.uni-konstanz.de/pub/beamline-example-data/XDS.INP.2fno_3) | 2FNO | C 1 2 1 | 110.20 50.26 117.66 / 90 115.72 90 | 2.00 | C2 (5) | 110.05 50.27 117.59 / 90 115.642 90 | 50-2.26 † | 15.09 | 98.1* (2.40-2.26) | 769.4 769.4 | sweep T2664_infl_1 (MAD, inflection); several lattices, OFFSET= and distortion tables derived from Denzo .x files as for 2fno_1 |
| [2fno_4](https://wiki.uni-konstanz.de/pub/beamline-example-data/XDS.INP.2fno_4) | 2FNO | C 1 2 1 | 110.20 50.26 117.66 / 90 115.72 90 | 2.00 | C2 (5) | 110.14 50.26 117.66 / 90 115.74 90 | 50-3.83 † | 18.44 | 99.4* (4.07-3.83) | 770.7 769.3 | sweep T2664_remo_2 (MAD, remote; 450 mm header, 1 deg frames): low resolution; several lattices, OFFSET= and distortion tables derived from Denzo .x files as for 2fno_1 |
| 2fno_5 | 2FNO | C 1 2 1 | 110.20 50.26 117.66 / 90 115.72 90 | 2.00 |  |  |  |  |  |  | not processed: 10 test frames (T2664_1) |
| [3gse](https://wiki.uni-konstanz.de/pub/beamline-example-data/XDS.INP.3gse) | 3GSE | C 1 2 1 | 84.19 77.00 70.41 / 90 90.39 90 | 2.28 | C2 (5) | 84.21 76.94 70.36 / 90 90.351 90 | 50-1.82 † | 21.18 | 81.0* (1.93-1.82) | 1541.1 1537.2 | ice rings excluded; distortion tables derived from the Denzo .x files of 2FNO (same detector); OFFSET= 201 |
