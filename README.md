# Pelvic CT viewer

This GitHub Pages site displays the pelvic CT series included in `scan/`. The public DICOM copies retain pixel data and the limited metadata needed to display, navigate, calibrate length, and calculate HU region measurements. Patient identifiers, dates, accession numbers, clinician names, and private metadata are omitted. The original disc data and Windows viewer are excluded from this repository.

`study.json` is the OHIF DICOM JSON launch manifest. It uses newly generated study, series, and instance UIDs and points at the public DICOM copies. The OHIF launch URL uses the same `viewer/dicomjson?url=...` route as the mouth scan viewer.

The site has no login or access control. Anyone who gets the Pages URL can view and download the published scan files. The page does not include a radiologist report because no report for this pelvic scan was present in the source folder. The separate report in `CT_Scan_Mouth` belongs to a different study and is not included.

The viewer reads uncompressed Explicit VR Little Endian CT files in the browser. It has a calibrated line tool and an HU region tool for images whose DICOM metadata provides those units. These are exploratory measurements; the page does not interpret images or replace the radiologist's report or a discussion with a clinician.
