# impact_titan_embeddings_inventory_v_1

<b>Path:</b> [`cdsi_res_phi.pdm_base_tables.impact_titan_embeddings_inventory_v_1`](https://msk-mode-prod.cloud.databricks.com/explore/data/cdsi_res_phi/pdm_base_tables/impact_titan_embeddings_inventory_v_1) <br/>
<b>Volume:</b> [`cdsi_res_phi.pdm_base_tables.impact_titan_embeddings`](https://msk-mode-prod.cloud.databricks.com/explore/data/volumes/cdsi_res_phi/pdm_base_tables/impact_titan_embeddings) (`/Volumes/cdsi_res_phi/pdm_base_tables/impact_titan_embeddings/`) <br/>
<b>Table Type:</b> Static (managed Delta table, uploaded from `impact_titan_embeddings_inventory_v1.csv` in the volume) <br/>
<b>Date created or last updated:</b> 2026-12-14 <br/>

<b>Lineage: See table overview and lineage in Databricks->Catalog section, Overview tab for SQL definition of the table, and lineage tab for lineage.</b><br/>
[impact_part_matched_slides_v2](impact_part_matched_slides_v2.md) (as t1) <br/>
[slide_embeddings_v2](slide_embeddings_v2.md) (as t2) <br/>
&nbsp; |_ t1 JOIN t2 ON t1.image_id = t2.slide_id WHERE t2.model = 'titan_slide' AND t2.status = 'SUCCEEDED' <br/>
&nbsp; &nbsp; |_ embeddings copied from the reef v2 WDS shards into the volume, one `.npy` file per slide <br/>

<b>Summary Statistics</b> (2026-12-14):

Total rows: 701,536 <br/>
Unique image_ids (slides): 688,383 <br/>
Embedding files in the volume: 688,383 <br/>
IMPACT patients / samples: 77,562 / 89,967 <br/>
Slides linked to more than one sample: 11,067 <br/>
OncoTree codes (`oncotree_code`): 595, including `NONIMPACT` <br/>

| gene_panel | Rows | Slides | Samples |
|---|---|---|---|
| IMPACT505 | 384,420 | 376,345 | 39,750 |
| IMPACT468 | 214,075 | 210,589 | 35,477 |
| IMPACT410 | 46,739 | 46,384 | 9,163 |
| IMPACT341 | 9,041 | 9,019 | 2,373 |
| IMPACT-HEME-400 | 23,805 | 23,751 | 1,964 |
| IMPACT-HEME-468 | 13,216 | 13,048 | 703 |
| IMPACT-HEME-HS | 10,240 | 10,201 | 537 |

| match_type | Rows | Slides | Samples | Outside material rows |
|---|---|---|---|---|
| block | 258,852 | 258,532 | 81,984 | 30 |
| inferred_single_block | 34,051 | 33,863 | 14,139 | 32,823 |
| part | 408,633 | 398,519 | 58,111 | 85,253 |

| stain_group | Rows | Slides |
|---|---|---|
| H&E | 536,522 | 526,197 |
| IHC | 143,542 | 140,987 |
| Other | 19,543 | 19,274 |
| Unknown | 1,929 | 1,925 |

# Table of contents
1. [Description](#description)
2. [Vocabulary](#vocab)
3. [Notes](#notes)

## Description <a name="description"></a>

An inventory of the TITAN slide embeddings for whole-slide images matched to MSK-IMPACT samples, and of the files that hold them in the volume `cdsi_res_phi.pdm_base_tables.impact_titan_embeddings`. Each row is one slide matched to one IMPACT sample, with the path of the slide's embedding file.

The embeddings are the `titan_slide` output of reef v2 (see [slide_embeddings_v2](slide_embeddings_v2.md) for the pipeline and Mussel parameters): one [TITAN](https://github.com/mahmoodlab/TITAN) embedding per slide, computed by [Mussel](https://github.com/pathology-data-mining/Mussel) from 512 px grid cells over the tissue segmentation at 0.5 µm/px. No new embeddings were computed for this table.

Volume layout:

```
/Volumes/cdsi_res_phi/pdm_base_tables/impact_titan_embeddings/
├── impact_titan_embeddings_inventory_v1.csv
└── titan_slide/
    └── {oncotree_code}/              (595 directories)
        └── {image_id}.features.npy   (float32, shape (1, 768))
```

Expected use: slide- and sample-level models against IMPACT genomics, such as mutation or cancer-type prediction from TITAN embeddings, read directly from the volume.

### Vocabulary <a name="vocab"></a>

Primary key: (`image_id`, `SAMPLE_ID`)

| **Field name** | **Description** | **Field Type** | **Data Type** | **Field Format** |
|---|---|---|---|---|
| image_id | Slide ID for the whole-slide image; joins to `image_id` in `impact_part_matched_slides_v2` and `slide_id` in `slide_embeddings_v2` | ID | long | e.g. `6940414`. Stored as long here but as string in the source tables; see Notes |
| PATIENT_ID | Patient-level DMP ID | ID | string | `P-XXXXXXX` |
| SAMPLE_ID | Sample-level DMP ID of the IMPACT sample the slide is matched to | ID | string | `P-XXXXXXX-TNN-IMn` (solid panels), `P-XXXXXXX-TNN-IHn` (IMPACT-HEME), `P-XXXXXXX-NNN-IMn` (normal; 4 rows) |
| model | Embedding model | Categorical | string | `titan_slide` |
| oncotree_code | reef v2 WDS project of the slide, which is also its directory in the volume. The OncoTree code of the slide's `impact_matched_slides` match when reef v2 dispatched it, or `NONIMPACT` | Categorical | string | 595 values, e.g. `LUAD`, `COAD`, `NONIMPACT` |
| embedding_path | Path of the slide's embedding file in the volume | ID | string | `/Volumes/cdsi_res_phi/pdm_base_tables/impact_titan_embeddings/titan_slide/<oncotree_code>/<image_id>.features.npy` |
| native_mpp | Scanner resolution of the slide | Continuous | double | µm/px; 0.2507 to 0.5051, median 0.264 |
| mpp_is_fallback | Whether Mussel assumed 0.5 µm/px because the slide had no resolution metadata | Categorical | boolean | `false` for every row |
| source_wds_path | reef v2 WDS tar shard the embedding was copied from (`slide_embeddings_v2.wds_path`) | ID | string | `s3://reef-v2-0/wds/titan_slide/<oncotree_code>/NNNNNN.tar` |

## Notes <a name="notes"></a>

1. <b>Primary key holds; slides fan out across samples.</b> (`image_id`, `SAMPLE_ID`) is unique. 11,067 slides are matched to 2 to 7 samples, always of the same patient, so there are 701,536 rows over 688,383 slides. `embedding_path`, `oncotree_code`, `source_wds_path`, `native_mpp` and `mpp_is_fallback` describe the slide and repeat across its rows. Count `DISTINCT image_id` for slide counts, and de-duplicate on `image_id` before loading embeddings.

   ```
   SELECT count(*) - count(DISTINCT image_id, SAMPLE_ID) FROM cdsi_res_phi.pdm_base_tables.impact_titan_embeddings_inventory_v_1  -- 0
   SELECT image_id, count(DISTINCT PATIENT_ID) AS ct FROM cdsi_res_phi.pdm_base_tables.impact_titan_embeddings_inventory_v_1 GROUP BY image_id HAVING ct > 1  -- no rows
   SELECT image_id, count(DISTINCT embedding_path) AS ct FROM cdsi_res_phi.pdm_base_tables.impact_titan_embeddings_inventory_v_1 GROUP BY image_id HAVING ct > 1  -- no rows
   ```

2. <b>About 24% of slides are not H&E.</b> TITAN was trained on H&E, but reef v2 embeds every servable slide: 140,987 slides here are IHC, 19,274 special stains and 1,925 unknown. The table has no stain column. For H&E-only analyses, join to `cdsi_prod.pathology_data_mining.slide_embeddings_v2_with_stain` (`model = 'titan_slide'`) and filter `is_hne`.

3. <b>`oncotree_code` is a storage partition, not the sample's diagnosis.</b> It is copied from reef v2.
   * `NONIMPACT` (49,460 slides, 50,309 rows): 49,014 of these slides are not in `impact_matched_slides` and are matched to IMPACT samples only by `impact_part_matched_slides_v2`. The other 446 were added to `impact_matched_slides` after reef v2 dispatched them.
   * Other codes (651,227 rows): equal to the sample's `ONCOTREE_CODE` in data_clinical_sample for 643,168 rows (98.8%). 2,784 rows differ, and 5,275 rows have a sample that is not in that table (mostly IMPACT-HEME).

   For a sample's cancer type, join `SAMPLE_ID` to `data_clinical_sample`.
