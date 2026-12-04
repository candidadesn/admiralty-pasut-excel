# Admiralty Tidal Analysis in Excel — 15- and 29-Day Records

Two ready-to-use Excel workbooks that compute **tidal harmonic constants with the Admiralty method** from hourly water-level observations, including data QC, tidal datums, validation and prediction.

Developed and tested by **Candida Aulia De Silva Nusantara, S.T., M.T.**, Geomarine Laboratory, Department of Geomatics Engineering, Institut Teknologi Sepuluh Nopember (ITS).
Used in the courses Hydrodynamic Modelling, Physical Oceanography and Hydrographic Surveying.

| File | Language | Record length | Hourly readings |
|---|---|---|---|
| `Admiralty_15_Days.xlsx` | English | 15 days | 15 × 24 = 360 |
| `Admiralty_29_Days.xlsx` | English | 29 days | 29 × 24 = 696 |
| `Admiralty_15_Piantan.xlsx` | Indonesian | 15 days | 15 × 24 = 360 |
| `Admiralty_29_Piantan.xlsx` | Indonesian | 29 days | 29 × 24 = 696 |

The English and Indonesian versions contain the same formulas and give identical results. The 29-day version gives more reliable constants than the 15-day version.

## Features

**1. Data input & metadata (`1_Input`)**
- Location, instrument, unit (cm/m/mm) and time zone (UTC + hours).
- The first observation date is picked from drop-down lists (day, month, year); the middle day (epoch) is computed automatically.
- Scheme 1 table: rows = days, columns = hours 00–23, just *paste values*.

**2. Automatic data QC**
- Counts empty cells, non-numeric cells and hour-to-hour spikes.
- Empty/non-numeric cells are highlighted red, spikes orange.
- The status reads **DATA COMPLETE & READY TO COMPUTE** once the data are clean and manual QC is confirmed.

**3. Admiralty tables (`2_Tables`)**
- Table 1 (hour weights), Table 2 (day weights) and Table 3 (constituent separation coefficients, including P and p).

**4. Automatic computation (`3_Compute`)**
- Scheme 3: daily sums X0, X1, Y1, X2, Y2, X4, Y4.
- Scheme 4: 17 filter values F from the day weights.
- Schemes 5 & 6: Pr cos r and Pr sin r for each constituent.
- Scheme 7: Pr and r (atan2, automatic quadrant 0–360°).
- Scheme 9: astronomical arguments for the middle day (T, s, h, p, N) → f, u, V, plus satellite corrections w and (1+W) for S2, K1, N2.
- Scheme 8: g = (V+u+w+p+r) mod 360 and A = Pr / (P·f·(1+W)).

**5. Results (`4_Results`)**
- Harmonic constants (amplitude A and phase g) for **S0, M2, S2, N2, K1, O1, M4, MS4**, plus **K2** (0.272·S2) and **P1** (0.331·K1).
- MSL (S0) relative to the staff zero.
- Formzahl number F = (K1+O1)/(M2+S2) and tidal type.
- Tidal datums following IHO S-32: HAT, MHWS, MHWN, MSL, MLWN, MLWS, LAT.

**6. Tide prediction (`5_Prediction`)**
- Start time picked from drop-downs (day, month, year, hour, minute).
- Adjustable duration (max. 3,600 days), interval (1–1,440 minutes) and height reference (staff zero / MSL / LAT).
- Automatic summary: maximum/minimum height and time, mean, and RMSE against overlapping observations, with a chart.
- f, u and V are computed per 30-day block so long predictions remain valid.

**7. Validation (`6_Validation`)**
- Water level reconstructed from 9 constituents and compared with the data: residuals, RMSE, standard deviation and explained variance.

**8. HAT & LAT (`7_HAT-LAT`)**
- Hourly prediction over 6,800 days (± 18.6 years, one nodal cycle), refined to 1-minute steps around the peaks.

**9. Guide & protection (`Guide`)**
- Explains the method, the workflow, the role of each scheme/table, and the assumptions and limitations.
- Yellow cells are for user input; all other cells contain locked formulas (the protection password is given in the `Guide` sheet).

## Quick start

1. QC your tidal record (outliers, gaps, staff shifts, timing errors).
2. Fill in the metadata and paste the hourly data in `1_Input`.
3. Make sure the QC status reads *DATA COMPLETE & READY TO COMPUTE*.
4. Read the results in `4_Results` and `6_Validation`; set up a prediction in `5_Prediction`.

## Assumptions & limitations

- Data hours are taken as local time in one zone throughout; the phases g refer to that zone.
- S2–K2 and K1–P1 cannot be separated by a 15- or 29-day record, so K2 and P1 are derived with equilibrium ratios.
- Admiralty is an approximate method: M2, K1, S2, O1 are usually accurate to a few percent; N2, M4, MS4 are rougher. For records longer than 1 month, consider least-squares analysis.
- HAT/LAT are computed from 9 constituents, so they tend to be slightly smaller than official values from long-term analysis.
- Date formulas are valid from 1 March 1900 to 28 February 2100.
- The data filled in are examples only (Mangaran, 15–29 Oct 2005 for 15 days; a 1985 test record for 29 days). Replace them with your own data.
