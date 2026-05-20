# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

Two Python scripts for EDA (Electronic Design Automation) netlist format conversion, used in a PCB design workflow involving Allegro, Mentor Graphics Expedition, and PADS toolchains.

- **NetlistConversion.py** — Converts an Allegro-exported `.tel` netlist to a PADS-importable `.asc` file.
- **EcoParser.py** — After importing into PADS, parses the resulting ECO error file to identify which part numbers (not just reference designators) need library fixes.

## Running the Scripts

```bash
# Convert an Allegro netlist to PADS format
python NetlistConversion.py <file.tel>
# Outputs: <file>_Pads.asc

# Parse ECO errors and map refDes → part number
python EcoParser.py <file.tel> <file.eco.err>
# Outputs: <file>_to_fix.txt
```

Both scripts expect their input files passed as command-line arguments. `EcoParser.py` distinguishes file types by extension (`.tel` vs `.eco.err`), so argument order does not matter.

## Architecture

`NetlistConversion.py` defines three classes used as the shared data model:

- **`Netlist`** — Top-level container holding `parts` (dict keyed by refDes) and `nets` (dict keyed by net name). Owns the `parse_allegro()` and `pads_output()` methods.
- **`Part`** — Stores footprint, part number, value, tolerance, and refDes. `parse_allegro()` is a `@staticmethod` that handles the Allegro format where one line can declare multiple instances of the same part.
- **`Net`** — Stores net name and a list of nodes in `REFDES.PIN` format.

`EcoParser.py` imports `NetlistConversion` and uses the `Netlist.parts` dict to cross-reference refDes → `partNumber`, since PADS ECO errors report by refDes rather than part number.

### Allegro `.tel` format conventions

- Lines ending with `,` are continuation lines — `parse_allegro()` joins them before processing.
- `$PACKAGES` section: `'footprint' ! 'partNumber' ! 'value' ! 'tolerance' ; REFDES1 REFDES2 ...`
- `$NETS` section: `'NET_NAME' ; REFDES.PIN REFDES.PIN ...`
- `$PINS` and `$A_PROPERTIES` sections are ignored.

## Python Version Note

The code uses `open(..., 'U')` (universal newlines mode), which is deprecated in Python 3.3 and removed in Python 3.11. If running on Python 3.11+, replace `open(filename, 'U')` with `open(filename, newline=None)` in both files.
