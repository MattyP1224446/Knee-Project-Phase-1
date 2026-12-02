# Knee Project – Phase 1
**How accurately can a single smartphone camera measure knee bend?**

Matthew Peterson · Mill Valley High School, Class of 2027

## What I did
I compared knee angles measured from ordinary phone video (YOLOv8n-pose, an AI pose model)
against lab motion capture (OptiTrack), using the public dataset from Guo et al. (2026).

- 198 recordings checked, 172 used, **38,146 reps** analyzed
- 7 exercises: squat, jumping jacks, lunges, high knees, walking at 2, 5 and 8 km/h
- 2 camera views: side and front
- Knee angle from hip, knee and ankle points (Harrington hip-joint centre for the lab data)
- Phone and lab signals aligned using pelvis motion (kept only if r ≥ 0.6)
- Peak knee bend per rep found with `find_peaks` (prominence 10°, min. 0.4 s apart),
  matched if the phone peak was within ±0.15 s of the lab peak

## Key results – mean absolute error (degrees)

| Exercise | Side view | Front view |
|---|---|---|
| Squat | **11.98** | 65.71 |
| Jumping jacks | 16.35 | 48.95 |
| Lunges | 19.96 | 51.92 |
| High knees | 28.09 | 78.13 |
| Walk 2 km/h | 15.45 | 46.08 |
| Walk 5 km/h | 28.46 | 47.83 |
| Walk 8 km/h | 19.48 | 67.25 |

**The side view is far more accurate than the front view.** Squats were the best case
(MAE 12.0°, r = 0.90), and fast or high-knee movements were the hardest.

**Self-test pilot:** I compared single-phone pose estimation against OpenCap on myself
across five squat repetitions. The mean absolute difference at peak knee bend was **1.80°**.

![Figure 1](results/Figure_1_side_squat.png)
![Figure 2](results/Figure_2_mae_bar.png)

## Notebooks
| Notebook | What it does |
|---|---|
| [01_Setup_and_First_Look](01_Setup_and_First_Look_.ipynb) | Mount Drive, unzip data, first look at phone and lab files |
| [02_Knee_Analysis](02_Knee_Analysis.ipynb) | Knee angles, alignment, rep detection |
| [03_Results](03_Results.ipynb) | Error tables and figures |
| [04_Self_Test](04_Self_Test.ipynb) | Repeatability test on my own knee |

All results tables and figures are in the [results](results/) folder.

## Data
This repository does not include the dataset. It is from Guo et al. (2026), and
the raw files belong to the authors.

## Next (Phase 2)
Test the method on new people filmed with a phone, and improve the front-view accuracy.

---
I ran the analysis in Python, with AI tools helping with the code.
