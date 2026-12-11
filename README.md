# IV, It and CV measurement software

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25087540.svg)](https://doi.org/10.5281/zenodo.25087540)

Python programs with graphical interfaces for the semi-automatic electrical characterisation of silicon radiation detectors (e.g. LGADs). They were developed for the LABRAD laboratory of the Radiation Detectors Group at CNM-IMB (CSIC), Barcelona, and replace a legacy TCL measurement system that only ran on Windows 7.

## Programs

| Folder | Program | What it measures |
|---|---|---|
| [`IV/`](IV) | `IV_It.py` | **IV**: current vs. bias voltage sweeps. **It**: current vs. time at a fixed bias. Uses 1–10 SCPI source-meters (tested with Keithley 2410, PAD + guard RING). |
| [`CV/`](CV) | `CV.py` | **CV**: capacitance vs. voltage with an HP 4284A LCR meter and two Keithley source-meters, including sweeps over several frequencies. |
| `Installers and exes/` | — | Windows installers built with auto-py-to-exe and Inno Setup. |

Each folder has its own README with configuration, usage, data format and GPIB notes.

## Requirements

- Python 3 with `numpy`, `matplotlib`, `pyqt5`, `pyvisa`

  ```bash
  pip install numpy matplotlib pyqt5 pyvisa
  ```

- A VISA backend for your GPIB interface: [NI-488.2 / NI-VISA](https://www.ni.com/en/support/downloads/drivers/download.ni-488-2.html) and/or [Keysight IO Libraries Suite](https://www.keysight.com/us/en/lib/software-detail/computer-software/io-libraries-suite-downloads-2175637.html). Both can be installed together; use NI-VISA as the primary and Keysight VISA as the secondary.

If no instrument is detected, the programs fall back to a simulated dummy device, so the GUI can be tested without hardware.

## Features

- Live plotting while measuring, with a progress bar
- Current-compliance protection for the instruments
- Data saved as `.dat` files with timestamps
- Works with both NI and Keysight GPIB adapters

## Credits

Developed by Arnau Morón Rodríguez during an internship at CNM-IMB (CSIC), July–September 2024, supervised by Neil Moffat. Based on an earlier program by Ivan Lopez and Peter Svriha (CNM).

## Citation

If you use this software, please cite it through its Zenodo DOI (see the badge or the repository's release page).

## License

[MIT](LICENSE)
