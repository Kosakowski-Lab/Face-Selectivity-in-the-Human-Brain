# Cluster-summary annotations (overlap-threshold sweep)

FreeSurfer annotation (`.annot`) files on the `fsaverage` surface, left (`lh`)
and right (`rh`) hemispheres. These are the group parcels built from the
**top 10% Faces > Objects overlap proportion maps** (see `../overlap_prop_maps`),
shown across a range of group-overlap thresholds.

## The threshold sweep

Each file is named `??.FvO_overlap_top10_thrNpercent.annot`, where **`thrN`** is
the group-overlap threshold: the minimum proportion of subjects that had to
overlap at a vertex for it to be included in a parcel. Files are provided from
`thr10percent` (10% of subjects) through `thr95percent` (95%), in 5% steps.

As the threshold increases, parcels shrink to the most consistently
face-selective cortex.

## Final threshold and hand edits

- **`thr45percent`** is the group-overlap threshold used to define the final
  parcels in the manuscript.
- **`thr45percent_handEdits`** (one per hemisphere) are the 45% parcels after
  manual editing. Two kinds of edits were made:
  1. **Exclusion of small parcels:** parcels of 100 vertices or fewer were
     removed.
  2. **Manual splits:** the clustering sometimes grouped into a single connected
     parcel regions that are clearly separate in individual subjects. These were
     split by hand, because the clustering algorithm did not separate them.

The hand-edited parcels were then given the region names used in the manuscript;
those named parcels (as individual `.label` files and a combined `.annot`) are in
the final parcels folder.

## Where the final parcels differ from the 45% clustering

The following parcels were connected as a single cluster in the 45% output but
are distinct regions in the final parcels (most of these separations are already
present in the `_handEdits` files; the right MPFC/SFG split was applied when
producing the final named parcels):

| Hemisphere | Final parcels within one originally connected parcel |
|---|---|
| Left | SFG, MPFC, ACC, OFC |
| Left | PSTS, MSTS, ASTS, VLAT |
| Left | LiG, CuLO |
| Left | PTr, LOFC, RLOFC |
| Left | FFA, AFG |
| Right | PSTS, MSTS, ASTS, VLAT, MTiP, STG, LOFC, SMG |
| Right | FFA, OFA, AFG |
| Right | MPFC, SFG |

This table records *which* connected parcels were separated, not the reasoning
behind each decision; see the manuscript for the rationale.
