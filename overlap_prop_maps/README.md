# Overlap proportion maps

Group maps showing where face-selective responses were most consistent across
subjects. For each location, the value is the **proportion of subjects (0–1)**
whose most face-selective vertices/voxels fell at that location.

## How they were made

Within each subject, the **top-N% most face-selective** vertices (cortex) or
voxels (subcortex) were selected using the **Faces > Objects ("FvO")** contrast.
Each map then reports, across all subjects, the proportion whose selected
vertices/voxels included that location.

- **Cortex:** `fsaverage` surface (left and right hemispheres), stored as
  `.nii.gz`.
- **Subcortex (`sc`):** `MNI` volume.

## Thresholds provided

| File | Structure | Space | Selectivity percentile |
|---|---|---|---|
| `top10/lh-allSubjs-FvO-top10percent-fsaverage_prop.nii.gz` | Left cortex | fsaverage | top 10% |
| `top10/rh-allSubjs-FvO-top10percent-fsaverage_prop.nii.gz` | Right cortex | fsaverage | top 10% |
| `top20/lh-allSubjs-FvO-top20percent-fsaverage_prop.nii.gz` | Left cortex | fsaverage | top 20% |
| `top20/rh-allSubjs-FvO-top20percent-fsaverage_prop.nii.gz` | Right cortex | fsaverage | top 20% |
| `top2/sc-allSubjs-FvO-top2percent-MNI_prop.nii.gz` | Subcortex | MNI | top 2% |
| `top5/sc-allSubjs-FvO-top5percent-MNI_prop.nii.gz` | Subcortex | MNI | top 5% |
| `top10/sc-allSubjs-FvO-top10percent-MNI_prop.nii.gz` | Subcortex | MNI | top 10% |

Cortex is provided at the top 10% and top 20% percentiles. Subcortex is provided
at the lower, more inclusive top 2%, 5%, and 10% percentiles: subcortical signal-
to-noise is lower, so a more sensitive selection was used there. See the
manuscript for details.

## Relationship to the final parcels

The **top 10% cortical** maps are the basis for the cluster-summary parcels in
`clusterSummaries/` and, after thresholding and hand editing, the final parcels.
