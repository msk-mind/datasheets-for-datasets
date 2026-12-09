# Slide Embeddings v2 (reef v2)

<b>Path:</b> [`cdsi_prod.pathology_data_mining.slide_embeddings_v2`](https://msk-mode-prod.cloud.databricks.com/explore/data/cdsi_prod/pathology_data_mining/slide_embeddings_v2) <br/>
<b>Table Type:</b> Live <br/>
<b>Date created or last updated:</b> 2026-12-08 (feature dtypes clarified) <br/>

<b>Lineage:</b>

[`canonical_slide_associations`](https://msk-mode-prod.cloud.databricks.com/explore/data/cdsi_prod/pathology_data_mining/canonical_slide_associations) (servable slides) + `impact_matched_slides` (OncoTree codes) + `slide_inventory_ecs2` (slide paths on ECS) <br/>
&nbsp;&nbsp;&nbsp;&nbsp;|_ [`mussel-nf`](https://github.com/msk-mind/mussel-nf) dispatcher and feature extraction pipeline (hoptimus1, optimus, titan_slide) <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|_ WDS shards on S3 (`s3://reef-v2-0/wds/`) <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|_ `cdsi_prod.pathology_data_mining.slide_embeddings_v2` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|_ view `cdsi_prod.pathology_data_mining.slide_embeddings_v2_with_stain` (+ resolved stain from `canonical_slide_associations`) <br/>

<b>Summary Statistics (2026-12-03):</b>

Total rows (one per slide × model): **2,388,372** <br/>
Unique slides: **796,124** <br/>
Slides with embeddings in all three models: **795,321** <br/>
IMPACT-matched slides: **639,870** across 595 OncoTree codes <br/>
Non-IMPACT slides (`oncotree_code = NONIMPACT`): **155,451** <br/>

| Model | SUCCEEDED | FAILED | PENDING |
|---|---|---|---|
| hoptimus1 | 795,321 | 802 | 1 |
| optimus | 795,321 | 802 | 1 |
| titan_slide | 795,321 | 802 | 1 |

**Coverage of servable slides:** of the 730,865 slides that `canonical_slide_associations` marks `can_serve_tiles`, **730,169 (99.90%)** have embeddings in all three models. See [Notes](#notes) for the remainder.

<details>
<summary>Slides by stain (SUCCEEDED; from canonical_slide_associations.stain_group_canonical)</summary>

| Stain group | Slides |
|---|---|
| H&E | 562,670 |
| IHC | 145,761 |
| Other (special stains) | 19,729 |
| Unknown | 2,009 |
| No stain record | 65,152 |

</details>

<details>
<summary>Top OncoTree codes (SUCCEEDED slides)</summary>

| oncotree_code | Slides |
|---|---|
| NONIMPACT | 155,451 |
| LUAD | 69,956 |
| COAD | 43,962 |
| IDC | 36,660 |
| PAAD | 34,070 |
| BLCA | 28,594 |
| PRAD | 25,697 |
| UEC | 24,002 |
| BRCA | 16,069 |
| HGSOC | 14,572 |
| READ | 13,816 |
| LUSC | 9,488 |

</details>

# Table of contents
1. [Description](#description)
2. [Vocabulary](#vocab)
3. [Stain view](#stainview)
4. [Reading embeddings](#reading)
5. [Notes](#notes)

## Description <a name="description"></a>

Whole-slide image embeddings for the servable MSK slides on ECS ("reef v2"), generated with [Mussel](https://github.com/pathology-data-mining/Mussel) through the [`mussel-nf`](https://github.com/msk-mind/mussel-nf) Nextflow pipeline and its dispatcher. It covers every slide that `canonical_slide_associations` marks `can_serve_tiles`, plus every IMPACT-matched slide. TCGA slides are excluded; they are in [`tcga_slide_embeddings_v2`](tcga_slide_embeddings_v2.md).

**Processing pipeline:**

slides → neural tissue segmentation and 224 px tiling at 0.5 µm/px → patch features (hoptimus1, optimus) → TITAN slide embedding (titan_slide) → WDS shards on S3

**Models:**

| `model` | Model | Output |
|---|---|---|
| `hoptimus1` | [H-optimus-1](https://huggingface.co/bioptimus/H-optimus-1) | one embedding per 224 px tile |
| `optimus` | [H-optimus-0](https://huggingface.co/bioptimus/H-optimus-0) | one embedding per 224 px tile |
| `titan_slide` | [TITAN](https://github.com/mahmoodlab/TITAN) | one embedding per slide, from the 512 px grid cells that contain a 224 px tile centre (same tissue segmentation as the patch models) |

**Mussel parameters** (`reef_v2_params.yaml` in mussel-nf):

| Parameter | Value |
|---|---|
| seg_config_group | biopsy |
| seg_model | neural |
| remove_penmarks | true (pen marks and background removed; other artifacts kept) |
| remove_artifacts | false |
| patch_size / mpp | 224 px / 0.5 µm/px |
| titan_slide grid | 512 px cells containing a 224 px tile centre (`grid_from_primary`) |
| slide_max_patches | 0 (every tile is used) |
| hoptimus1 / optimus precision | bfloat16 (stored in WDS as `uint16` bit patterns; see [Reading embeddings](#reading)) |

**Feature storage:**

Embeddings are stored in [WebDataset](https://github.com/webdataset/webdataset) (WDS) tar shards on S3 at `s3://reef-v2-0/wds/{model}/{project}/`, where `{project}` is the slide's OncoTree code, or `NONIMPACT` for slides without an IMPACT match. Each shard holds many slides. The `wds_path` column points to the shard that holds the slide, not to a per-slide file.

### Vocabulary <a name="vocab"></a>

**Primary key: (`slide_id`, `model`)**

| **Field name** | **Description** | **Field Type** | **Data Type** | **Field Format / Values** |
|---|---|---|---|---|
| slide_id | Slide image ID; joins to `image_id` in `canonical_slide_associations` and `slide_inventory_ecs2` | ID (PK with model) | string | e.g. `1377025` |
| oncotree_code | OncoTree code of the slide's IMPACT match, and the WDS project directory; `NONIMPACT` for slides with no IMPACT match | Categorical | string | `NONIMPACT` (155,451 slides), `LUAD` (69,956), `COAD` (43,962), … (596 values) |
| slide_path | S3 path of the slide file the embeddings were computed from | ID | string | e.g. `s3://mskmind-bkt/reef-slides/1377025.svs` |
| model | Feature extraction model | Categorical | string | `hoptimus1`, `optimus`, `titan_slide` |
| status | Extraction status | Categorical | string | `SUCCEEDED` = embeddings in WDS; `FAILED` = not extracted (see `failure_reason`); `PENDING` = queued or running |
| failure_reason | Why the slide failed; blank unless `status = FAILED` | Categorical | string | `Permanently failed: missing from WDS after max retries` (744 slides); `UNUSABLE: no tissue on slide (…)` (28 slides, reviewed); blank (30) |
| wds_path | S3 path of the WDS tar shard holding this slide's embeddings for this model; blank unless `status = SUCCEEDED` | ID | string | e.g. `s3://reef-v2-0/wds/hoptimus1/HGSOC/001322.tar` |
| first_seen_at | When the dispatcher first queued the slide | Continuous | string | ISO 8601 UTC |
| completed_at | When the slide's extraction finished | Continuous | string | ISO 8601 UTC; blank unless finished |

## Stain view <a name="stainview"></a>

[`cdsi_prod.pathology_data_mining.slide_embeddings_v2_with_stain`](https://msk-mode-prod.cloud.databricks.com/explore/data/cdsi_prod/pathology_data_mining/slide_embeddings_v2_with_stain) is `slide_embeddings_v2` plus each slide's resolved stain. It reads from [`canonical_slide_associations`](https://msk-mode-prod.cloud.databricks.com/explore/data/cdsi_prod/pathology_data_mining/canonical_slide_associations), which carries the decision of [`slide_stain_resolved_v1`](slide_stain_resolved_v1.md): LIS stain metadata, the image stain classifier and manual review labels.
- It's a plain view, so it always shows the current stain calls.
- It has one row per (`slide_id`, `model`), the same rows as the table.
- Stain columns are NULL for about 65k IMPACT-matched slides that are not in `canonical_slide_associations`.

| **Field name** | **Description** | **Data Type** | **Values** |
|---|---|---|---|
| *(all columns of slide_embeddings_v2)* | see [Vocabulary](#vocab) | | |
| stain_group | Resolved stain group (`canonical_slide_associations.stain_group_canonical`) | string | `H&E` (562,670 SUCCEEDED slides), `IHC` (145,761), `Other` (19,729), `Unknown` (2,009), NULL (65,152) |
| stain_name | Canonical stain name | string | e.g. `H&E (Initial)`, an IHC antibody name |
| is_hne / is_ihc | Final H&E / IHC decision | boolean | use `is_hne = true` for H&E-only analyses |
| stain_classification_source | Rule that decided the stain | string | `metadata`, `image_model`, `image_model_fallback`, `image_model_downgrade`, `metadata_fallback`, or a manual review label; see [`slide_stain_resolved_v1`](slide_stain_resolved_v1.md) |
| stain_image_probability | Image classifier's probability that the slide is IHC, where the slide was scored | double | 0–1; 0.5 = published as no call |
| stain_model_version | Stain classifier release that scored the slide | string | e.g. `titan512-3class-20261111` |

```sql
-- H&E-only TITAN embeddings
SELECT slide_id, wds_path
FROM cdsi_prod.pathology_data_mining.slide_embeddings_v2_with_stain
WHERE model = 'titan_slide' AND status = 'SUCCEEDED' AND is_hne;
```

## Reading embeddings <a name="reading"></a>

Inside a shard, a slide's members are named `{slide_id}.features.npy` and, for the patch models, `{slide_id}.coords.npy`. Row *i* of `features.npy` is the tile at row *i* of `coords.npy`. The coordinates are `int64` (x, y) pairs: the top-left level-0 pixel position of each tile. Tiles are 224 px at 0.5 µm/px, i.e. 112 µm, so at level 0 a tile is `round(224 × 0.5 / native_mpp)` px. They lie on a non-overlapping grid with that stride, and only tiles overlapping the tissue mask are kept.

**Feature dtypes:**

| `model` | `features.npy` dtype | Shape |
|---|---|---|
| `hoptimus1`, `optimus` | `uint16` holding raw **bfloat16** bits (numpy has no bfloat16); `float32` for about 9.1k slides per model | (n_tiles, 1536) |
| `titan_slide` | `float32` | (1, 768) |

The `uint16` arrays must be **reinterpreted** as bfloat16, not cast; casting gives meaningless values:

```python
import numpy as np, torch

def load_features(a: np.ndarray) -> torch.Tensor:
    if a.dtype == np.uint16:  # raw bfloat16 bits
        return torch.from_numpy(a.view(np.int16)).view(torch.bfloat16).float()
    return torch.from_numpy(a).float()
```

To find a slide's shard without scanning, download `s3://reef-v2-0/wds/{model}/wds_index.json`. It maps every `slide_id` to its shard and also records:

- `native_mpp`: the slide's scanner resolution;
- `mpp_is_fallback`: true if Mussel had to assume 0.5 µm/px; false for every reef v2 slide as of 2026-12-03.

**S3 endpoint:** use `http://pmindecs.mskcc.org:9020` for on-premises S3 access. See usage examples for [AWS CLI](https://gist.github.com/raylim/2039b01cbb5f6682e1f115106aee65b6) and [python](https://gist.github.com/raylim/ceb4ea7d8db8ff0c27b8d2322a1f9bd9).

## Notes <a name="notes"></a>

1. **The models are trained on H&E; about 20% of slides are not H&E.** H-optimus-0/1 and TITAN were trained on H&E slides, but reef v2 embeds every servable slide whatever its stain: about 146k IHC slides and about 20k special-stain slides. Embeddings for non-H&E slides are out of distribution. To restrict an analysis to H&E, use the [stain view](#stainview) and filter `is_hne = true`.

2. **`NONIMPACT` is a WDS partition, not a diagnosis.** Servable slides with no IMPACT match are stored under the `NONIMPACT` project directory. Their OncoTree code was not inferred from the patient because patient-level inference gives a single code for only about 55% of these slides, and a patient's code doesn't describe each slide.

3. **Coverage gaps.** As of 2026-12-03, 696 servable slides lack embeddings:
   - **672: neural tissue segmentation found no tissue.** About a third are blank glass or pen marks only. Many of the others are pale, faint or IHC slides, and their recovery is under investigation. Reviewed blank slides carry `failure_reason` `UNUSABLE: no tissue on slide (…)`.
   - **17: corrupt image data** (undecodable full-resolution tiles or a broken file structure). Kept out pending a decision on re-encoding or recovery.
   - **6: large slides in progress.**
   - **1: under 10 MB**, which is skipped by design.

4. **`wds_path` is a shard path.** Several slides share each tar shard; read a slide with its `slide_id` as the sample key, or locate it with `wds_index.json`.

5. **Feature dtype.** Patch features are bfloat16 values stored as `uint16` bit patterns for most slides, and `float32` for about 9.1k slides per patch model. Reinterpret the `uint16` arrays as bfloat16 (see [Reading embeddings](#reading)); casting them gives wrong values.

6. **One row per (slide, model).** A slide that the dispatcher knows under more than one path appears once. The row describes the path that produced its embeddings, or its most recent attempt.

7. **TITAN grid contract.** `titan_slide` embeddings use the 512 px grid derived from the 224 px tiling rather than a separate 512 px tessellation. On a pilot, this matched the reference to cosine ≥ 0.999999, while a native 512 px tessellation gave a minimum cosine of 0.983.
