Forked "Legacy" XDFs from dmacpro91's repository.

These XDF files will gradually be updated with bug fixes.

## I8A0S additions (boost control)

New in `I8A0S_Legacy.xdf`, for I8A0S only. No values were changed.

WGDC Ceiling (Adder) only applies once the boost target has settled: the DME compares the boost target with a smoothed copy of it and only applies the ceiling while the two are close. At WOT that is usually late in the pull.

### New tables (categories Boost Control and WGDC)
- Ceiling Setpoint Dynamics Threshold: the ceiling is only active while boost target minus smoothed target is below this (stock 0.36 psi).
- Boost Target Smoothing Time Constant: how fast the smoothed target follows the target (stock 1.0 s).

### Corrected description
WGDC Ceiling (Adder) (categories Boost Control and WGDC).

### Verified or inferred
Each new description ends with "Address verified." or "Address inferred.". Inferred means found from its use in the code, with plausible values, but not confirmed another way. Changing any of these values is untested.

## MHD custom log channels

`MHD_UserChannels/I8A0S_UserChannels.xml`, checked on one I8A0S car (3.1.18). Load the file in the MHD app as custom channels.

| Channel | Shows | Status |
|---|---|---|
| $ WGDC After PID (check) | must equal the normal WGDC After PID channel. If not, the addresses don't fit your file | checked |
| $ Boost target gap (smoothing) | boost target minus smoothed target in psi, ceiling active below 0.36 | checked |
| $ WGDC ceiling in use | current limit for WGDC After PID: Base + Ceiling (Adder), or 90 % | checked |
