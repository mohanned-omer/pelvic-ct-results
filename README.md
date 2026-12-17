# Pelvic CT viewer

This GitHub Pages site displays the pelvic CT series included in `scan/`. The public DICOM copies retain only the pixel data and fields needed to display and navigate the slices; patient identifiers, dates, accession numbers, clinician names, and private metadata are omitted. The original disc data and Windows viewer are excluded from this repository.

The site has no login or access control. Anyone who gets the Pages URL can view and download the published scan files. The page does not include a radiologist report because no report for this pelvic scan was present in the source folder. The separate report in `CT_Scan_Mouth` belongs to a different study and is not included.

The viewer reads uncompressed Explicit VR Little Endian CT files in the browser. It is for viewing and sharing only; it does not interpret images or replace the radiologist's report or a discussion with a clinician.
