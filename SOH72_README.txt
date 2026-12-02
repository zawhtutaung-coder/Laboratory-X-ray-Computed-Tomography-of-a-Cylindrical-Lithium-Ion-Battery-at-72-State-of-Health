LABORATORY X-RAY COMPUTED TOMOGRAPHY DATASET
Cylindrical lithium-ion battery at 72% state of health (reconstructed data)

1. DATASET OVERVIEW
This dataset documents a laboratory X-ray computed tomography (XCT)
scan of a cylindrical lithium-ion battery at 72% state of health (SOH).
The scan was performed at Chulalongkorn University, Thailand, on
17 October 2025 using a SkyScan 1273 micro-CT instrument.
The reconstructed images represent transverse cross-sections of a
scanned region of the battery. The dataset forms part of a longitudinal
XCT investigation of structural degradation in the same cylindrical
lithium-ion battery at different states of health.

2. BATTERY SPECIFICATIONS
Values from the supplied battery specification table:
Capacity:                     4900 mAh
Maximum weight:               72.5 g
Length:                       70.85 mm
Diameter:                     21.50 mm
Nominal voltage:              3.63 V
Standard charging current:    2.45 A
Standard discharging current: 0.98 A
Maximum voltage:              4.2 V
Cut-off voltage:              2.5 V

3. XCT ACQUISITION
Scanner:                      SkyScan 1273
X-ray source:                 Hamamatsu L9181-02
Detector:                     Varex 2315
X-ray voltage:                130 kV
X-ray current:                115 microamperes
Exposure time:                3000 ms
Filter:                       1.0 mm molybdenum
Rotation range:               360 degrees
Rotation step:                0.2 degrees
Raw projection count:         1801
Raw projection dimensions:    3072 x 1944 pixels
Raw projection format:        16-bit TIFF
Acquisition pixel size:       7.501014 micrometres

4. RECONSTRUCTION AND IMAGE EXPORT
Reconstruction software:      NRecon version 2.2.0.6
Original section range:       100 to 1810 (inclusive)
Original section count:       1711 (as recorded in the reconstruction log)
Section-to-section step:      1
Beam hardening correction:    40%
Ring artifact correction:     3
Smoothing:                    0
Reconstruction filter:        Hamming (alpha = 0.54)
Image conversion software:    DataViewer version 1.7.0
Exported image format:        8-bit grayscale BMP
Image dimensions:             3072 x 3072 pixels
X/Y pixel size:                7.50101 micrometres
Image orientation:            Transverse cross-section
First supplied exported BMP:  SOH72___rec_00000032.bmp
Last supplied exported BMP:   SOH72___rec_00001679.bmp

The log records a transverse image conversion and a rotation of
(360.000, 1.196, 0.000) degrees in DataViewer. The image scale and HU
calibration were not modified during the conversion. The original NRecon
section numbers and exported BMP filename indices are recorded separately.

5. DOCUMENTATION
SOH72_README.txt         Dataset overview, technical parameters and usage.
SOH72_metadata.json      Machine-readable experimental metadata.
SOH72___rec_.log         Original acquisition, reconstruction and
                        image conversion log supplied with the dataset.

The documentation accompanies the separately packaged reconstructed
BMP image sequence.

6. DATA USAGE
Extract the reconstructed image archive and open the BMP images as an
ordered image sequence using scientific image-processing software.
Sort the images by their numerical filename indices and preserve the
original filenames. For planar measurements, use a pixel calibration of
7.50101 micrometres per pixel in X and Y. The reconstructed grayscale
values are not HU-calibrated.

The images document internal battery structure and can be used for
cross-sectional structural characterization, image processing, and
longitudinal comparisons across SOH stages.
