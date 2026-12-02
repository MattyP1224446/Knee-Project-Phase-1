# Knee Project – Phase 1
How accurately can a single smartphone camera measure knee bend?

I compared phone-video knee angles (YOLOv8n-pose) with lab motion-capture
(OptiTrack) on a public dataset (Guo et al., 2026): 172 recordings, 38,146 reps,
7 exercises, side and front camera views.

Key result: side view is much better than front view (squat MAE 12.0° side vs 65.7° front).

## Notebooks
- 01 – data loading and checks
- 02 – knee-angle extraction and alignment
- 03 – results, tables and figures

I ran the analysis in Python, with AI tools helping with the code.
— Matthew Peterson
