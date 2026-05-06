# Conferences

- [EAN Congress (European Academy of Neurology)](https://www.ean.org/congress2026/abstracts/public-submission/public-submission-instructions)  28 January 2026
- [Intelligent Systems Conference 2026](https://saiconference.com/IntelliSys) 01 February 2026
- [European Congress on Epileptology (ECE)](https://www.ilae.org/eec2026/section/sectionid/2) 6 February 2026



---
- NeuroImage 
- MICCAI (Medical Image Computing and Computer-Assisted Intervention) 12th February 2026
- European Conference on Clinical Neuroimaging: ECCN
- IEEE ISBI (International Symposium on Biomedical Imaging)
- [Neurology Congress 2026](https://magnivelinternational.com/conferences/international-conference-on-neurology-and-neurological-disorders-2026)
- https://www.ean.org/meet/congresses/future-congresses

----
Check this if there are templates for symmetrical voxel-based bilateral-pairing: https://github.com/CUHK-AIM-Group/NeuroSTORM

# Updates
- The laterality maps are showing values for the entire image volume instead of just the brain regions. Fixed the create_laterality_map.py to properly mask the laterality values to only brain regions (non-zero parcellation areas).
- Updated the save function to handle NaN values properly when creating the NIfTI files. The main LI map should convert NaN values to 0 for proper NIfTI format.

- Before: Laterality values appeared throughout the entire image volume, including background areas outside the brain. 
  After: Laterality values only appear within brain tissue regions defined by the FreeSurfer parcellation. (How: Initialize LI map with NaN for non-brain areas, Create brain mask from parcellation (parc_data > 0), Only assign LI values within brain regions)

- How about it work on this repository: https://github.com/PennLINC/aslprep
