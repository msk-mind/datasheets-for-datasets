# PDM Data Dictionary for OEC 



## Research ready data elements


| **Field name** | **Description** | **Field Type** | **Data type** | **Format** | **Source** |
|---|---|---|---|---|---|
| patient_id | A unique identifier per patient  | ID | string | | Hobbit |
| accession_id | Identifies the procedure and consequently the type of sample. The prefixes stand for the following H - hemetological sample, C - cytology sample, A - autopsy samply, R - routine autopsy sample, J - molecular outreach sample, F - flow cytometry sample   | ID | string | | Hobbit |
| part_number | Part identifier. Organs are divided into multiple parts to identify locations of specimens in the organ. | ID | integer | | Hobbit |
| block_label | Tissues of specific parts can be fixed in one or more paraffin blocks. This number specifies which block the specimen originates from. | ID | integer | | Hobbit |
| brand | Manufacturer of the scanner | categorical | string | |
| model | Model of the scanner | categorical | string | | Hobbit |
| image_id | Unique ID for the digitized image | ID (Primary Key) | string | | Hobbit |
| magnification | Magnification at which the slide was scanned | categorical | string  | '20x', '40x', ...| Hobbit |
| file_size_bytes | Size of the scanned image in bytes | count | integer | | Hobbit |


## Data elements that may be included in the future

| **Field name** | **Description** | **Field Type** | **Data type** | **Format** | **Source** |
|---|---|---|---|---|---|
| stain_name | type of stain used (H&E and IHC)  | categorical | string | | CDSI |
| lymphocytes | proportion of lymphocytes  | percent | integer | | CDSI |
| tissue_area | area of foreground tissue in microns^2  | continuous | integer | | CDSI |
| tumor | proportion of tumor  | percent | integer | | CDSI |
| adjacent_tissue | adjacent/peritumoral normal tissue surrounding tumor  | percent | integer | | CDSI |


