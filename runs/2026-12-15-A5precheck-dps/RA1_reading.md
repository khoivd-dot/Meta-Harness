# RA1 reading note (A5 precondition check, not A5 work)
Date read: 2026-12-15. Reader: Decision Policy Scientist.
Source: Damagatla et al., J. Biomed. Opt. 28(12) 121202 (2023), doi 10.1117/1.JBO.28.12.121202, PMC10069643, CC BY.
Text read: Europe PMC fullTextXML (whole article, all sections), saved here, SHA-256 7b68a5307b4d149a32adf37174ae0f1fe0476fdceda3ce8cc06df280f9ce667a.

## Findings
- Time-bin width (ps per channel): NOT STATED. §3.1 names the TCSPC module (Becker & Hickl SPC-130) but gives no TAC range, ADC resolution or ps/channel.
- Fig. 2 text: IRF noise "≈140 counts over 2500 channels", peak "≈13,500 counts (1 s acquisition time)". This gives a channel count for that figure only, not a bin width, and does not say what the .DAT files store.
- .DAT count units: NOT STATED. Paper never describes the .DAT format.
- Other timing values stated: SNSPD temporal resolution <20 ps (§1); simulated Gaussian IRF FWHM 75 ps (§3.3); MCX simulation 3 ns run, 3 ps timestep (§3.3, simulation only, not instrument bins); fit range <2 ns (§5).
- Timing drift: no mention of drift, stability or warm-up anywhere. RA1 cannot ground A drift magnitudes; Nabacino 2024 §3.1.1 remains the only drift source.

## Status
Under the adopted A5 precondition, bin width and count units are unknown -> A5 stays blocked/skipped unless another primary source settles them.
What would settle it: the Zenodo 8189072 record's own documentation (README/03_Tools reader source, read as text, not run) stating ps/channel and units, or the B&H SPC-130 manual plus the acquisition settings used, or the authors (contact is outside team -> Tran/PM K only).

## Addendum 2026-12-15: 03_Tools reader source read as text (not run, no .DAT opened)
Source: data/raw/A/Interstitial_fiber_spectroscopy.zip (SHA-256 5868421b74041caa…, re-checked), members Interstitial_SNSPD/03_Tools/read_dat_python.py (3,785 B) and read_dat_matlab.m (3,593 B).
- Documented layout: 764 B header, then per curve a 204 B subheader + 4096 channels of uint16 ("Number of channels in the TCSPC board. Default is 4096").
- Header field "*BinSize" = float64 at header bytes 140:148 (py) / fread 'double' (m). UNIT NOT STATED in either reader.
- Header "*IntTime" = float64 at bytes 132:140, unit not stated.
- Data values: uint16 per channel, not named as counts or given a unit in the docstring.
- Portability: the py reader unpacks 4-byte slices with struct '@l', which is 8 bytes on 64-bit Linux, so it would raise here as written; the .m uses int32.
Status: bin width is now locatable (a documented field) but its unit is unknown; count units are unknown. Precondition still unmet.

## Addendum 2 (2026-12-15 ~02:25 Europe/London): record's text documentation only, per Lead instruction
Read as text from the RA2 zip (no code, no .DAT, no .ini, no Table.xlsx - Table1 is the Steward's D8 read):
- 01_Overview/READ_ME.pdf (sha256 866f3c7c…1c50, via pdftotext), 01_Overview/Index.json (969fb0b7…b8b7), 02_Data/Meta_data/Info.json (79d38cf8…16b0), 04_Analysis/Calculating_musp_mua_addn_info.json (a8becd2a…e5d3), and the column headers + keyword scan of 04_Analysis/*_5b/_6a/_6b.txt.
- ps/channel: NOT STATED in any of them. Count units: NOT STATED. Info.json gives "num_chann": 4096, "dtof curve": 8192 bytes, "settings": "see Table1", "trimmer ... 500,000 counts".
- DISCREPANCY: Info.json "TCSPC": "SPC131"; RA1 §3.1 says "SPC-130". D8b names the SPC-130 manual. Which board's manual applies is unknown until resolved.
- Info.json "warm-up": "around 1 h" (procedure). No drift magnitude stated.
- D7 bootstrap check (box only, Python 3.13.5): statistics.quantiles(n=40, inclusive) elements 0/38 equal numpy.percentile([2.5,97.5], linear) exactly on two test vectors. Second Python version not checked (Auditor's item).
- Pilot check for D5: pilot/studies.py:20 yields one case per label per group, so a 20-group window has exactly 20 drift cases.

## Addendum 3 (2026-12-15 ~02:30 Europe/London): D8b inputs, .ini settings quoted verbatim
INT1.ini (sha256 9d57ca87…7dc8) L30-35, L46:
  tac_range = 50.03357315063477 | tac_gain = 6 | tac_offset = 10.58823490142822 | tac_limit_low = 5.882352828979492 | tac_limit_high = 96.47058868408203 | adc_resolution = 12 | count_incr = 1
INT2.ini (sha256 fb061c63…85e0) L30-35, L46:
  tac_range = 50.03357315063477 | tac_gain = 8 | tac_offset = 18.82353019714355 | (limits identical) | adc_resolution = 12 | count_incr = 1
No arithmetic done yet: waiting on a verbatim formula from an official B&H manual (D8b). Manual read in progress -> runs/2026-12-15-A5precheck-dps/manual/.
