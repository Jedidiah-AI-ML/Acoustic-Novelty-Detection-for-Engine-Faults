# Acoustic-Novelty-Detection-for-Engine-Faults

Built a two-stage system on 1,386 public engine-sound clips: stage 1 learns from normal sound only and flags
anomalies; stage 2 names the faulty component and the frequency bands carrying it.

• Audited the data before modelling. The four multi-fault classes were digital mixes of single-fault clips (leastsquares R² = 1.00), so clips were grouped by source recording; a random split would have overstated macro-F1 by
0.12.

• Stage 1, per operating state and trained on normal clips only (grouped 5-fold CV): pretrained AST embeddings with
a Mahalanobis score raised start-up AUC from 0.803 to 0.966 (idle 0.987). End to end at idle, 93% of faults flagged
and 67% correctly named at 3.8% false alarms; 85% of unseen fault combinations flagged.
