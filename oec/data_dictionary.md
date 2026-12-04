# PDM Data Dictionary for OEC 



## Research ready data elements


| **Field name** | **Description** | **Field Type** | **Data type** | **Format** |
|---|---|---|---|---|
| patient_id | A unique identifier per patient  | ID | string | |
| accession_id | Identifies the procedure and consequently the type of sample. The prefixes stand for the following H - hemetological sample, C - cytology sample, A - autopsy samply, R - routine autopsy sample, J - molecular outreach sample, F - flow cytometry sample   | ID | string | |
| part_number | Part identifier. Organs are divided into multiple parts to identify locations of specimens in the organ. | ID | integer | |
| block_label | Tissues of specific parts can be fixed in one or more paraffin blocks. This number specifies which block the specimen originates from. | ID | integer | |
| brand | Manufacturer of the scanner | categorical | string | |
| model | Model of the scanner | categorical | string | |
| image_id | Unique ID for the digitized image | ID (Primary Key) | string | |
| magnification | Magnification at which the slide was scanned | categorical | string  | '20x', '40x', ...|
| file_size_bytes | Size of the scanned image in bytes | count | integer | |


## Data elements that may be included in the future

| **Field name** | **Description** | **Field Type** | **Data type** | **Format** |
|---|---|---|---|---|
| stain_name | type of stain used (H&E and IHC)  | categorical | string | |
| lymphocytes | proportion of lymphocytes  | percent | integer | |
| tissue_area | area of foreground tissue in microns^2  | continuous | integer | |
| tumor | proportion of tumor  | percent | integer | |
| adjacent_tissue | adjacent/peritumoral normal tissue surrounding tumor  | percent | integer | |


