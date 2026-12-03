# impact_block_matched_slides_v2

<b>Path:</b> [`cdsi_eng_phi.pdm_base_tables.impact_block_matched_slides_v2`](https://msk-mode-prod.cloud.databricks.com/explore/data/cdsi_eng_phi/pdm_base_tables/impact_block_matched_slides_v2) <br/>
<b>Research copies:</b> `cdsi_res_phi.pdm_base_tables.impact_block_matched_slides_v2` (PHI ids, no de-identified ids), `cdsi_res_deid.pdm_base_tables.impact_block_matched_slides_v2` (de-identified ids only) <br/>
<b>Table Type:</b> Live (materialized view, refreshed daily by `pdm_catalogs_job` / `pdm_catalogs_res_job`; gated by `validate_impact_matched_slides_v2`) <br/>
<b>Date created or last updated:</b> 2026-11-16 <br/>

<b>Lineage: See table overview and lineage in Databricks->Catalog section, Overview tab for SQL definition of the table, and lineage tab for lineage.</b> Filtered from [impact_part_matched_slides_v2](impact_part_matched_slides_v2.md). Source SQL: [`pdm_catalogs/src/cdsi_eng_phi/impact_block_matched_slides_v2.sql`](https://github.com/pathology-data-mining/pdm_databricks_pipelines/blob/main/pathology_data_mining/pdm_catalogs/src/cdsi_eng_phi/impact_block_matched_slides_v2.sql)

<b>Summary Statistics</b> (prod, 2026-12-02):

Total rows: 455,864 <br/>
Unique image_ids (slides): 454,753 <br/>
IMPACT patients / samples: 92,648 / 108,063 <br/>
Solid panels: 87,569 patients (94.5% of the 92,677 IMPACT341/410/468/505 patients in `pathology_dmp_genomics`), 393,559 slides <br/>
IMPACT-HEME (from pdm_databricks_pipelines#59): 5,270 patients, 61,274 slides <br/>

| match_type | Rows | Slides | Samples | Patients |
|---|---|---|---|---|
| block | 413,452 | 412,618 | 105,556 | 90,687 |
| inferred_single_block | 42,412 | 42,193 | 16,159 | 15,776 |

| match_type | Outside material: rows (patients) | MSK material: rows (patients) |
|---|---|---|
| block | 34,158 (4,784) | 379,294 (86,372) |
| inferred_single_block | 41,002 (15,405) | 1,410 (381) |

# Table of contents
1. [Description](#description)
2. [Vocabulary](#vocab)
3. [Notes](#notes)

## Description <a name="description"></a>

Whole-slide images matched to MSK-IMPACT samples at the **block level**, for pre-Epic (CoPath) and post-Epic data. It supersedes [impact_block_matched_slides_v1](impact_block_matched_slides_v1.md): 92,648 patients here versus 37,099 in v1.

It contains the rows of [impact_part_matched_slides_v2](impact_part_matched_slides_v2.md) where `match_type` is `block` or `inferred_single_block`.
* `block`: one of two cases.
  * The HOBBIT block id (`accession/part-block_label`) equals a linked block id, from the DMP `part_description` or the CoPath molecular links. CoPath block labels (e.g. `3GI`) and Epic block labels (e.g. `A`) both match.
  * The slide is filed under the sample's own M accession (`link_sources = ['m_accession']`): a DMP recut of the sequenced material.
* `inferred_single_block`: the links name only the part, and HOBBIT has exactly one distinct block label for that part. The block is inferred because unscanned blocks may exist. 96% of these rows are outside material.

For exact matches on MSK-cut tissue only, filter `match_type = 'block' AND NOT is_outside_material` (86,372 patients; 81,982 on the solid panels).

### Vocabulary <a name="vocab"></a>

Primary key: (`sample_id`, `image_id`)

Same columns as [impact_part_matched_slides_v2](impact_part_matched_slides_v2.md#vocab), except `is_block_match` and `dmp_block_ids` are dropped. `match_type` takes only the values `block` and `inferred_single_block`.

## Notes <a name="notes"></a>

1. <b>Primary key holds, and the table equals the block-level part rows.</b> Both are enforced by `validate_impact_matched_slides_v2`.
   ```sql
   SELECT count(*) - count(DISTINCT sample_id, image_id) FROM cdsi_eng_phi.pdm_base_tables.impact_block_matched_slides_v2  -- 0
   ```

2. <b>block_id can be NULL.</b> Such rows are M-accession slides (79,182 on 2026-10-15, solid panels), which HOBBIT files without a block label. Use `image_id` or `link_sources` rather than `block_id` to identify them.

3. <b>Mild multi-sample fan-out.</b> 455,864 rows over 454,753 slides.

4. <b>Why samples are not block-matched</b> (2026-10-15, solid panels). These samples still appear at part level:
   * all of the sample's slides lack a block label (2,741 samples, mostly outside submitted slides);
   * the named block was never scanned (728);
   * several blocks exist and none is named (222).

5. <b>De-identified copy.</b> `cdsi_res_deid` drops the same PHI columns as the part table, including `image_id`; slides, accessions and blocks are identified by `image_deid`, `s_accession_deid` and `block_deid` (note 11 of the part table). Product copy: [pdm_product_cdsi/impact_block_matched_slides_v2](../pdm_product_cdsi/impact_block_matched_slides_v2.md).
   
6. <b>Surgical procedure date is later than the slide accession date for 3,123 rows.</b> This seems to be an error in the surgical date, and is discussed in a little more detail in the datasheet for the part-matched table.
   
7. <b> `s_accession_deid` misleadingly named</b> This is just the de-identified version of the `accession_number` from HOBBIT, which isn't always an S-accession.

