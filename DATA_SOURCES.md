# Data sources and permissions

## Australian public market records

Source and author: Australian Energy Market Operator (AEMO), public NEMWeb reports.
The checked files are time-window and unit extracts, not private participant records.

- **October 2026 holdout:** Next Day Dispatch, Next Day PreDispatch,
  Complete Bidmove and Dispatch SCADA reports for the 12–18 October market
  days, including the closing SCADA interval. Original report and member names,
  archive hashes and the extraction rules are in `base/holdout/`.
- **December 2026 WILLBES1 case:** Next Day Dispatch, sparse energy and FCAS
  offers, Dispatch SCADA and FPP Daily MW reports. The original file names,
  pinned SHA-256 hashes, selected intervals and extraction commands are in
  `delta/field_WILLBES1/` and `extended/field/`.

The extracts have been filtered by unit and event window and converted to CSV or
JSON. See [AEMO Copyright Permissions](https://www.aemo.com.au/privacy-and-legal-notices/copyright-permissions).
Attribution does not imply AEMO endorsement. The archive does not include
confidential controller records or private reserve-delivery logs.

## Synthetic cases

Device deratings and the scenario libraries are synthetic. The paper cites the
separate field sources used to motivate or seed the synthetic studies. Standalone
M5BAT and MESA-1 datasets and third-party reports are not redistributed here.
This notice does not change the terms that apply to third-party source material.
