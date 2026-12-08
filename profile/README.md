# KITScenes Research Collaborations

This is a GitHub organization for managing collaborations across research institutions and individuals on the
[KITScenes datasets](https://kitscenes.com/).

## Links

- KITScenes Multimodal API (`kitscenes`): https://github.com/KIT-MRT/kitscenes
- KITScenes download: [huggingface.co/KIT-MRT](https://huggingface.co/KIT-MRT)

## Map perception on KITScenes

Start with **[kitscenes-map-perception](https://github.com/KITScenes/kitscenes-map-perception)**: one checkout, one
command (`kmp`) that clones the repositories below at their tested versions and builds one environment per project.

Shared packages:

- [kitscenes-map-converter](https://github.com/KITScenes/kitscenes-map-converter): labels and info files for the projects
- [kitscenes-mmdet3d](https://github.com/KITScenes/kitscenes-mmdet3d): camera images through the API in mmdet3d trainings
- [kitscenes-map-eval](https://github.com/KITScenes/kitscenes-map-eval): the map benchmark's evaluation (Chamfer AP, C-mAP)

KITScenes ports of published methods (forks of the original repositories, branch `kitscenes`):

| Method | Repository |
| --- | --- |
| MapTRv2 | [KITScenes/MapTR](https://github.com/KITScenes/MapTR) |
| MapTracker | [KITScenes/MapTracker](https://github.com/KITScenes/MapTracker) |
| StreamMapNet (OpenMMLab 1.x and 2.x) | [KITScenes/StreamMapNet](https://github.com/KITScenes/StreamMapNet) |
| GlobalMapNet (OpenMMLab 1.x and 2.x) | [KITScenes/GlobalMapNet](https://github.com/KITScenes/GlobalMapNet) |
| HRDX baselines | [KITScenes/HRDX](https://github.com/KITScenes/HRDX) |
| SDTagNet | [KITScenes/SDTagNet](https://github.com/KITScenes/SDTagNet) |

Lanelet2 with the ML converter for the map labels: [KITScenes/Lanelet2](https://github.com/KITScenes/Lanelet2/releases).

## Contribute

If you want to contribute to KITScenes, contact us here, at the main kitscenes repo for API PRs
(https://github.com/KIT-MRT/kitscenes), or via email. Issues about a port go to that port's repository.
