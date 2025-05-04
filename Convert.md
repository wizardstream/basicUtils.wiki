# Convert
`--conv` or `--c` converts from one unit to another.
It currently supports:
M -> KM
KM -> M
INCH -> CM
CM -> INCH

The layout is as follows:
```bash
--conv UNIT_FROM UNIT_TO VALUE
```
So,
```bash
basicUtils --conv km m 5
```
Would output:
```bash
5000.0
```
**NOTE:** All units must be in **LOWER CASE**.