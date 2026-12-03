# Ti6Al4V-MCTW

**Multi-Coating Multi-sensor Tool Wear Dataset for Milling Ti-6Al-4V Thin-Walled Parts**

Ti6Al4V-MCTW pairs seven-channel sensor recordings with measurements of flank wear during side milling of Ti-6Al-4V thin-walled workpieces. Six end mills were monitored for their first 100 milling operations, giving 600 operations across three tool coatings.

## Data availability

This repository currently provides the dataset description and [terms of use](LICENSE.md). The authors will make the complete raw signal recordings and measured flank-wear values available for download through this page **no later than six calendar months after the journal first publishes the version of record online**. The Diff-UKF source code, dataset split files, and machine-readable hyperparameter configurations fall outside the scope of this data release.

## Tools and milling conditions

| Coating | Tool identifiers | Monitored operations per tool |
| --- | --- | --- |
| TiAlN | T1, T2 | 1–100 |
| TiAlSiN | T3, T4 | 1–100 |
| TiAlCrSiN | T5, T6 | 1–100 |

All six tools were four-flute carbide square-end mills with a nominal diameter of 10 mm. Dry down milling was performed at 2,000 rpm and a feed rate of 720 mm/min, with an axial depth of cut of 3 mm and a radial depth of cut of 0.2 mm. Each operation corresponds to one cutting pass. Operation numbering restarts at 1 for each tool.

## Recorded signals

All seven channels were sampled synchronously at 12.8 kHz during each milling operation.

| Measurement | Channels | Sensor |
| --- | --- | --- |
| Cutting force | Three components along X, Y, and Z | Dynamometer |
| Workpiece vibration acceleration | Three components along X, Y, and Z | Triaxial accelerometer mounted on the workpiece |
| Acoustic signal | One microphone channel | Microphone near the workpiece |

## Matching recordings to wear measurements

Flank wear was measured by microscopy after cuts 10, 20, 30, …, 100 for each tool. At each inspection, wear was measured halfway along the axial depth of cut on each of the four flutes. The four readings were averaged to obtain one flank-wear value (VB, µm) for the tool. This gives ten measured values per tool and 60 across the six tools.

Use the **tool identifier and cut number together** to match a recording to an inspection. For example, the wear measured on T3 after cut 40 corresponds to the T3 recording for cut 40. In the associated study, the reference wear values between consecutive inspections were estimated by piecewise cubic Hermite interpolation (PCHIP).

## Data use and contact

The data may be used for noncommercial academic research. Commercial use requires prior written permission from the authors. Permission requests may be directed to the corresponding author, Prof. Jun Zhao at Shandong University, at [zhaojun@sdu.edu.cn](mailto:zhaojun@sdu.edu.cn).

See the [Ti6Al4V-MCTW Academic Research Data License](LICENSE.md).
