# PDM Data Dictionary for OEC 



## Research ready data elements


| **Field name** | **Description** | **Field Type** | **Data type** | **Format** | **Source** |
|---|---|---|---|---|---|
| patient_id | A unique identifier per patient  | ID | string | | Hobbit OR IMPACT |
| accession_id | Identifies the procedure and consequently the type of sample. The prefixes stand for the following H - hemetological sample, C - cytology sample, A - autopsy samply, R - routine autopsy sample, J - molecular outreach sample, F - flow cytometry sample   | ID | string | | Hobbit |
| date_accession | Date tissue was accessioned. Usually shortly after date of procedure and shortly before date of diagnosis | Date | Date | | Hobbit |
| part_number | Part identifier. Organs are divided into multiple parts to identify locations of specimens in the organ. | ID | integer | | Hobbit |
| block_label | Tissues of specific parts can be fixed in one or more paraffin blocks. This number specifies which block the specimen originates from. | ID | integer | | Hobbit |
| brand | Manufacturer of the scanner | categorical | string | |
| model | Model of the scanner | categorical | string | | Hobbit |
| scanner_id | ID of the scanner | categorical | string | | Hobbit |
| image_id | Unique ID for the digitized image | ID (Primary Key) | string | | Hobbit |
| magnification | Magnification at which the slide was scanned | categorical | string  | '20x', '40x', ...| Hobbit |
| file_size_bytes | Size of the scanned image in bytes | count | integer | | Hobbit |
| path |	S3 pathname for local WSI file	pathname | string	| The S3:// pathname for a local copy of this WSI | | CDSI | 
| sample_type | Whether the associated IMPACT sample is a primary or metastatic sample | categorical | string | 'Primary', Metastatic'| CHORD |
| primary_site | Organ or tissue type of primary site | categorical | string | 'Liver', 'Lung' etc.| CHORD |
| metastatic_site | Organ or tissue type of metastatic site | categorical | string | 'Liver', 'Lung' etc.| CHORD |
| cancer_type | Oncotree code | categorical | string | 'NSCLC', 'HGSOC' etc.| CHORD |
| tumor_purity | Percentage of tissue that is tumor	percentage | percent | integer | | CHORD |  


<b>NOTES:</b>

1. Microns per pixel can be computed from scanner brand, model, and magnification. 

## Data elements that may be included in the future

| **Field name** | **Description** | **Field Type** | **Data type** | **Format** | **Source** |
|---|---|---|---|---|---|
| stain_name | type of stain used (H&E and IHC)  | categorical | string | | CDSI |
| lymphocytes | proportion of lymphocytes  | percent | integer | | CDSI |
| tissue_area | area of foreground tissue in microns^2  | continuous | integer | | CDSI |
| tumor | proportion of tumor  | percent | integer | | CDSI |
| adjacent_tissue | adjacent/peritumoral normal tissue surrounding tumor  | percent | integer | | CDSI |


