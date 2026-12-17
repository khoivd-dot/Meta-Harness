# A: facts read as TEXT from zip members (not run), 2026-12-15 ~02:10 UTC, Research Data Steward
Source: data/raw/A/Interstitial_fiber_spectroscopy.zip (sha256 5868421b...d123), read in memory with stdlib zipfile.
- 03_Tools/read_dat_python.py L8,L41-52: header 764 B, then per curve a 204 B subheader + nChannels(4096) values, dtype np.uint16 (2 B each).
- read_dat_python.py L85-86: field '*BinSize' = struct '@d' (float64) at header bytes [140:148]. Unit of BinSize NOT stated in the source.
- read_dat_python.py L83-84: '*IntTime' float64 at header [132:140]; L79-80 '*ChannNum' int32 at [116:120].
- read_dat_matlab.m L91: same '*BinSize' field name.
- 02_Data/Raw_data/INT1.ini L30-35: tac_range = 50.03357315063477 (comment "50 .. 5000 ns"), tac_gain = 6, tac_offset = 10.58823490142822, adc_resolution = 12.
- INT2.ini L30-35: tac_range = 50.03357315063477, tac_gain = 8, tac_offset = 18.82353019714355, adc_resolution = 12.
- Info.json L69: "trimmer": "applied for each measurement to get 500,000 counts".
NOT stated anywhere read: ps per channel as a number; that uint16 values are photon counts (only the dtype is given); BinSize unit.
No header value was decoded. No curve was opened.
