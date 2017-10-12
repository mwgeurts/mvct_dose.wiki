This repository includes a default IVDT (ivdt.txt) that is loaded upon application startup.  To edit the location of this file, edit the line `IVDT_FILE = ivdt.txt` in the `config.txt` file.  This file may be modified to change the default IVDT so long as the following format is retained, where the CT numbers range from 0 to 4095 and the density values are in g/cm<sup>3</sup>. Each value must be separated by whitespace (space, \b or \t).  When displayed in the MVCT Dose Calculator Tool, the CT numbers are converted to Hounsfield Units (HU) by subtracting 1024.

```
calibration.ctNums=0 29 340 519 1027 1244 1465 1831 2226 4095
calibration.densVals=0 0.001 0.29 0.46 1 1.153 1.335 1.561 1.824 4.59
```

When loading a TomoTherapy patient archive, the IVDT used by the plan is automatically loaded into the MVCT Dose Calculator Tool.  These values may be edited prior to dose calculation by selecting and modifying existing values or adding additional rows to the table.  The tool will automatically re-sort the table by HU value.  Prior to calculation, both the HU and density values must be in ascending order (a negative density slope is not permitted).