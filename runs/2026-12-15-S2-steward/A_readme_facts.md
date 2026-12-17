# A (Zenodo 8189072 v1) README / Index.json / Info.json facts
Read 2026-12-15 (UTC) from the archive in memory/ /tmp only. Archive top folder: Interstitial_SNSPD/. Anything not stated = unknown.
Sources: READ_ME = Interstitial_SNSPD/01_Overview/READ_ME.pdf (pdftotext); Index = 01_Overview/Index.json; Info = 02_Data/Meta_data/Info.json.
Note: Index.json, Info.json and Calculating_musp_mua_addn_info.json are not strictly valid JSON (trailing/missing commas; json.loads error "Illegal trailing comma before end of object"); read as text, nothing parsed or altered.

| Item | Statement (quoted) | Source |
|---|---|---|
| Aim | "Interstitial fiber time-domain diffuse optical spectroscopy at null distance" | Info setup.aim |
| Wavelength range (paper) | "demonstrate the scattering-independent retrieval of the absorption spectrum of water using Intralipid phantoms in the wavelength range of 600-1100 nm" | READ_ME abstract |
| Wavelength loops | "range_1":"600:1100:20", "range_2":"600:1300:20"; unit and start:stop:step meaning not stated. "meas=file corresponds to 26/36wavelengths x 10repetitions" | Info measurement loops, procedure.meas |
| Laser range | "Wavelength range": "450-1900 nm"; "repetition rate": "80 MHz" | Info setup |
| Detector / TCSPC | "superconducting nanowire single photon detector - Single Quantum EOS"; "TCSPC": "SPC131" | Info setup |
| Probe units | "interfiber_distance(rho)": 0, "interstitial_depth_inserted(z)": 3, "units": "cm" | Info probe |
| .DAT structure | "single header followed by set of subheaders and dtof curves with the latter corresponding to the total measurements"; header 764, subheader 204, dtof curve 8192, "units":"bytes"; "num_chann": 4096 | Info data..DAT |
| Loop order | "experimental_repetition > wavelength > wavelength_repetition" | Info data..DAT |
| File type codes | "s": "System", "m": "Phantom" (files INTs*, INTm*) | Info data..DAT.type |
| Time-bin (channel) width | UNKNOWN: not stated in READ_ME, Index.json or Info.json. (Info: 'settings': 'see Table1'; Table.xlsx not opened by S2.) | |
| DAT value unit | UNKNOWN (Info: 'trimmer' applied "to get 500,000 counts" per measurement) | Info procedure.trimmer |
| IRF | "IRF taken with the fiber tips facing each other"; setup "reference": "NO". IRF file identity/time resolution: unknown | Info procedure, setup |
| Warm-up | "around 1 h" | Info procedure |
| Timing | "1 s for a single acquisition"; "around 5 min for a complete meas" | Info timing |
| Dates | 2021-06-25 to 2021-07-27 | Info date |
| Samples | "intralipid phantoms"; Intralipid (scatterers) and India ink (absorbers); black PVC box cuboid l=10cm, b=7cm h=14cm; experiments: linearity (constant scattering, varying absorption), reproducibility (constant scattering, no added absorbers), scattering independance (varying scattering, zero added absorbers) | Info sample |
| Analysis constants | dilution_factor 0.007368; a_coeff_mua 3899.2; b_coeff_mua -1.0997; a_coeff_musp 281.063; b_coeff_musp -1.2451; lambda0 600 nm. Units of mua/musp: not stated | 04_Analysis/Calculating_musp_mua_addn_info.json |
| Analysis files | Linearity_5b -> Fig 5(b); Reproducibility_6a -> Fig 6(a); Scattering_independance_6b -> Fig 6(b); .txt = "Text file of all the analyzed data" | READ_ME |
| Licence (paper/README) | "© The Authors. Published by SPIE under a Creative Commons Attribution 4.0 International License. Distribution or reproduction of this work in whole or in part requires full attribution of the original publication, including its DOI." | READ_ME |
| Column meanings | UNKNOWN for .txt/.xlsx analysis files (not opened by S2). README gives no column headers. | |
| Not run | 03_Tools/read_dat_python.py, read_dat_matlab.m (third-party code; not executed) | |

