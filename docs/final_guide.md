# Final guide: the report, the papers, and the talk

Read this top to bottom once. Part 1 explains the project assuming you know only what a pose graph and loop closure
are. Part 2 summarises the 10 papers the report cites (these are the only ones). Part 3 is what to say on each
slide. Part 4 lists likely viva questions with short answers. Numbers are the ones in the report.

---

## Part 1: the project in plain words

### 1.1 The starting point: VGGT and VGGT-Long

**VGGT** is a big neural network. You give it a set of images and, in one forward pass, it returns for every image:
the camera pose, a depth map, a 3D point for every pixel, and a **confidence** for every pixel (how sure it is). All
poses are expressed relative to the **first** image of the set.

Problem: GPU memory. One pass can only take a few dozen images. A KITTI drive has thousands.

**VGGT-Long** fixes this in the obvious way:

1. Cut the drive into **windows** (the paper calls them chunks). "30/15" means windows of 30 frames, and each window
   shares 15 frames with the next one. Same idea for 60/30 and 75/30.
2. Run VGGT on each window separately. Each window gets its own little map in its own coordinate frame and its own
   scale (a monocular camera cannot know absolute scale).
3. **Seams**: neighbouring windows share frames, so both windows have 3D points for the same pixels. Aligning those
   points gives the relative transform between the two windows. This transform is a **Sim(3)**: rotation,
   translation **and scale** (7 numbers). Scale is needed because each window has its own scale.
4. **Loops**: when the car comes back to a place, a place-recognition network (SALAD) finds the matching images, and
   VGGT is run on them to get a loop edge.
5. **Pose graph**: one node per window, one edge per seam or loop. Solve least squares so all edges agree as well as
   possible. In VGGT-Long **every edge has the same weight** (identity information matrix).

You know this last step from class: the pose graph spreads the loop's mismatch over the chain.

### 1.2 Our question

Some seams are clearly worse than others (blurry vegetation, sharp turns). VGGT already tells us how confident it is
in every pixel. So: **if we turn that confidence into proper edge weights (information matrices), does the
trajectory get better?** That was our hypothesis, and it is what the title means.

Two words you need:

- **Calibrated** confidence: a confidence number is just a number. "Calibrated" means it is turned into an honest
  prediction of the error. If it says "expected squared error 0.1", the error really is about 0.1 on average.
- **ATE** (absolute trajectory error): align the whole estimated trajectory to the ground truth with one Sim(3), then
  take the RMS position error in metres. Lower is better.

### 1.3 Step 1: can the confidence be calibrated? Yes (Section IV, "Pixels")

We compared VGGT's depth with LiDAR depth on 478 million pixels (drives 00, 02, 05, 07). Fitted on 05 and 07, tested
on 00 and 02.

- The error does fall when confidence rises, but more slowly than the network's training loss assumes (slope −0.71 on
  a log-log plot, the loss would predict −1).
- We fit an **isotonic regression**: a curve that only goes one way (more confidence, less error) and otherwise
  follows the data. It maps confidence to expected squared error.
- Calibration error (0 = perfect): raw 0.40, power law of Deng et al. 0.25, ours 0.17.

So the confidence is a usable signal. For seams, average confidence predicts rotation error reasonably
(Spearman −0.42) but translation error hardly (−0.15).

### 1.4 Step 2: do calibrated weights improve the trajectory? No (Table I)

We tried six weightings on all 11 drives, each fitted on the other 10 drives (leave one drive out, so a drive never
helps fit its own weights):

| weighting | mean ATE |
|---|---|
| equal (VGGT-Long) | 45.66 m |
| one variance per block (uniform) | 45.24 m |
| raw confidence | 44.85 m |
| geometry (alignment residual) | 44.61 m |
| calibrated confidence (ours) | 44.73 m |
| **oracle**: weights from the TRUE error of each edge | 44.38 m |

All within 3%. The oracle row is the key: even perfect knowledge of which edge is bad does not help. So the problem
is not "we need better weights". Something else is wrong.

### 1.5 Step 3: where is the error? In the scale (Table III, "oracle breakdown")

We know the ground-truth poses, so for each seam we can compute what the seam *should* have been. We replaced one
part of every seam by its true value and solved again:

| replaced by truth | mean ATE |
|---|---|
| nothing | 45.66 m |
| rotation | 43.80 m |
| translation | 45.74 m |
| **scale** | **14.76 m** |
| rotation + scale | 4.15 m |
| everything | 1.53 m |

The scale (one number per seam) is 68% of the error.

### 1.6 Step 4: the scale error is a bias, and why (Fig. 2)

A **bias** means the error has the same sign every time. The seam scale error is positive on all 11 drives (average
+0.0136 in log scale, about 1.4% per seam). "Positive" here means the seam scale is too small, so each new window is
placed slightly too small, and **the map shrinks along the drive**. Over hundreds of seams this adds up: without
loops the map ends on average 17.6 times too small, on drive 02 77 times.

Why? We measured inside each window: we compared every predicted step between consecutive frames with the true step
(Fig. 2a). VGGT makes the **first steps of a window too long** (up to about 8%) and the **last steps too short**
(about 2.5%). A seam compares the end of one window with the start of the next. The end looks small, the start looks
big, so the scale between them comes out too small. Every seam, same direction.

The bias is bigger when the car moves a lot within a window compared with how far away the scene is (Fig. 2b):
fast driving, small windows.

### 1.7 Step 5: why weights cannot fix a bias (Section V)

Think of one long chain closed by one loop. The loop says "the end should be here", the chain says "it is there".
Least squares spreads the mismatch over the seams in proportion to their variance (their weight).

- If seam errors were **random noise**, good weights help: put more of the correction on the noisy seams.
- If every seam has the **same** error (a bias), the right fix is to spread the correction evenly, which is exactly
  what equal weights do. Variance weights push the correction onto the "noisy" seams instead, which is wrong.

We checked this with a simulation using each drive's measured noise and bias: without the bias, perfect weights would
gain at most 5.8%; with the bias they are worse than equal weights on 7 of 11 drives.

One line: **weights act on the variance, the error is in the mean.** So fix the mean.

### 1.8 Step 6: the method, "calibrated seam scale" (Section VI)

For every seam we add a correction `c` to the log of the seam scale: `log s' = log s + c`. (The translation is
adjusted so the shared cameras stay where they were; that is the second half of Eq. 3.) Nothing else changes: same
VGGT passes, same loops, same weights.

`c` is predicted from two things we already have:

- `x1`: a **second, independent scale estimate**. Both windows predicted depth for the same pixels in the shared
  frames. The median ratio of the two depths is another estimate of the scale between them. `x1` is how much it
  disagrees with VGGT-Long's seam scale.
- `x2`: **travel per window**: how far the shared cameras moved divided by how far away the scene is. This is the
  quantity the bias grows with (Fig. 2b).

`c = a + b·x1 + g(x2)`:
- `a + b·x1` is a ridge regression (linear regression with a small penalty), "fusion".
- `g(x2)` is an isotonic regression on what is left, the same tool as for pixel confidence.

Everything is fitted on the seams of the **other ten drives** against the true seam error, then applied to the
eleventh. No training of the network, no extra inference, about 30 lines added to VGGT-Long's code. We call it
**C4**. **C1** is the simplest version: one constant `c` for every seam.

### 1.9 Results (Section VII)

**Main result (Table II, upstream rows)**: inside VGGT-Long's own released code at 30/15, the mean ATE over 11 drives
goes from **44.70 m to 28.09 m (−37%)**. 8 drives better, 09 unchanged, 2 slightly worse (00: 9.07 to 10.43 m, 07:
3.98 to 4.40 m). Wilcoxon signed-rank test p = 0.019 (the test asks "is the per-drive change consistently in one
direction"; below 0.05 is the usual bar). The KITTI relative translation error falls from 15.8% to 10.0%.

The 44.70 m baseline matches the VGGT-Long paper's own number for chunk 30 (44.713 m), so we are comparing against
the real thing.

Most of the mean gain comes from the long drives that drift the most (02: 99.65 to 47.62 m; 08: 140.03 to
59.82 m). Without those two, the mean still drops by 20%.

**"Ours" rows of Table II**: we also re-implemented the back end (the pose-graph part) ourselves, so we could change
the weights. With equal weights it matches VGGT-Long's code within 2.4% on every run except plain 02 (99.65 vs
110.18 m). It gives the same picture: 45.66 to 28.17 m.

**Nested choice row (35.35 m)**: if you also let the data pick which variant to use (C1, C4, ...) per drive by an
inner leave-one-out, it picks C4 for ten drives and C1 for drive 01, where the constant overshoots. This row is the
most conservative estimate. C4 was fixed as *the* method before running VGGT-Long's code.

**True scale row (14.47 m)**: what you would get with perfect seam scales. The best possible for any scale fix.

### 1.10 60/30 and 75/30: yes, we ran them (Table IV, appendix Table V, Fig. 3)

We ran all three window sizes on all 11 drives.

| | 30/15 | 60/30 | 75/30 |
|---|---|---|---|
| seam scale bias | +0.0136 | +0.0102 | +0.0086 |
| bias per frame | +0.00091 | +0.00034 | +0.00019 |
| map shrinkage without loops | ×17.6 | ×2.4 | ×1.7 |
| VGGT-Long ATE | 45.66 m | 25.82 m | 24.61 m |
| change with C4 | −38.3% | −6.2% | −2.5% |
| drives better / worse | 8 / 2 | 8 / 3 | 8 / 3 |
| p | 0.019 | 0.175 | 0.278 |

At bigger windows there are fewer seams and each one is less biased, so there is much less bias to remove. Most
drives still improve, but a few get clearly worse (01 and 03), so the mean barely moves and the result is not
statistically reliable. At 75/30 some drives even have a negative average bias, so a correction learned on other
drives points the wrong way for them. What remains at big windows is mostly random seam-to-seam error, which a
correction of the mean cannot remove. Honest summary: **clear gain at 30/15, no reliable gain at 60/30 and 75/30.**

Coefficients must be fitted per window setting: the 30/15 coefficients applied at 60/30 make things much worse
(71.60 m).

### 1.11 Other results you should know

- **Without loop closure** (Fig. 5): C4 removes most of the shrinking on the long drives but can overshoot (02 ends
  24 times too large). Chain ATE falls 17% (77.48 to 64.51 m).
- **Reference frame**: if the bias came only from the first frame being the reference, putting the reference in the
  middle of the window should help. It makes it worse (bias +0.0136 to +0.0218, ATE 45.66 to 52.43 m). So the
  in-window profile is not simply a first-frame effect; its cause is open.
- **False loops** (Fig. 6): this is where weights *do* matter. We added 1 to 16 fake loop closures and used DCS (a
  robust kernel that can switch off loops that disagree). With equal weights, DCS fails with a single false loop on
  every drive, because it has no idea how big a residual "should" be. With calibrated confidence on drive 02 (the
  hardest), DCS keeps all the true loops and still rejects up to four false ones; with the other weightings it also
  throws away the true loops of 02. But no weighting is robust on all four drives tested.
- **Ground-truth caveat**: KITTI's ground truth heights disagree by metres where a street is revisited (02, 08, 09).
  SemanticKITTI says the same. It affects all methods equally.

### 1.12 Limitations (Section IX)

One dataset (KITTI, one car, one camera), 11 drives. Coefficients refitted for every window size. The form of the
correction was chosen on these same drives (though coefficients never see the drive they correct). Two drives get
worse at 30/15. No reliable gain at 60/30 and 75/30. Other networks not tested.

Future: a less noisy seam scale for big windows (for example weighting alignment points by depth), a second dataset
with exact ground truth (Virtual KITTI 2, Waymo), and finding out why VGGT has the in-window profile.

---

## Part 2: the 10 papers we cite

You only need to know what each one is and how we use it.

**[1] VGGT** (Wang et al., CVPR 2025). A large transformer that takes many images and returns cameras, depth maps,
point maps and per-pixel confidence in one forward pass, no optimisation loop. All outputs are relative to the first
image. The confidence comes from training with an uncertainty-weighted loss: error times confidence minus a log of
confidence, so the network learns to say "low confidence" where it expects big errors. *Our use:* the model inside
everything; its confidence is what we calibrate.

**[2] VGGT-Long** (Deng et al., ICRA 2026). Makes VGGT work on kilometre-long drives without retraining: overlapping
chunks, confidence-weighted Sim(3) alignment between neighbours (an iteratively reweighted least squares with a Huber
loss), loop closure with SALAD, and a global Sim(3) pose graph with equal weights. Reports KITTI, Waymo and Virtual
KITTI results for several chunk sizes. *Our use:* our baseline; we patch its code; its chunk-30 KITTI mean (44.713 m)
is our sanity check.

**[3] KITTI** (Geiger et al., CVPR 2012). Driving dataset from Karlsruhe: stereo cameras, a Velodyne LiDAR, and a
GPS/INS for ground-truth poses. The odometry benchmark has 22 drives, 11 (00 to 10) with public ground truth.
*Our use:* all experiments; LiDAR for the pixel calibration.

**[4] DCS, Dynamic Covariance Scaling** (Agarwal et al., ICRA 2013). A robust kernel for pose graphs. Each loop edge's
weight is scaled by a factor that drops towards zero when the edge's error is large compared with a threshold, so a
wrong loop stops pulling the graph. It is a closed-form version of "switchable constraints". *Our use:* the false-loop
experiment.

**[5] SALAD** (Izquierdo and Civera, CVPR 2024). Visual place recognition: turns an image into one global descriptor
(DINOv2 features aggregated with optimal transport), so similar places have similar descriptors. *Our use:* part of
VGGT-Long, finds the loop candidates. We do not change it.

**[6] VGGT-Bridge** (Choi et al., ACCV 2026). Also observed that chunked VGGT shrinks the map: on KITTI each chunk
comes out about 3.6% smaller than its predecessor. They blame VGGT anchoring each chunk at its first frame, and add
extra coarse chunks run in reverse order as skip edges, which costs extra network inference. *Our use:* the closest
prior work. We agree on the shrinking; we add the oracle breakdown, the in-window measurement, the explanation of why
weights cannot help, and a correction that needs no extra inference. Our reference-frame test suggests the first
frame alone does not explain it.

**[7] Calibration audit** (Deng, Cheng, Zeller, Cremers, 2026, arXiv). Checks the confidence of several feed-forward
3D models against ground truth and finds it off by a large factor; proposes a power-law correction (error as a power
of confidence). *Our use:* the power-law baseline in the pixel calibration (0.25 vs our 0.17).

**[8] Kuleshov et al.** (ICML 2018). Shows how to calibrate a regression model's uncertainty after training: fit an
isotonic regression on held-out data so that predicted probabilities match observed frequencies. *Our use:* the same
tool, isotonic regression, for pixel confidence and for the `g(x2)` curve of our correction.

**[9] Umeyama** (TPAMI 1991). Closed-form least-squares rotation, translation and scale between two point sets (via
SVD). *Our use:* aligning a trajectory to ground truth before computing ATE.

**[10] SemanticKITTI** (Behley et al., ICCV 2019). Semantic labels for KITTI LiDAR scans. To build it they recomputed
poses with a LiDAR SLAM system, because KITTI's ground truth heights were inconsistent at revisited streets. *Our use:*
we compared KITTI's ground truth with their poses to confirm the height gaps at revisits on 02, 08 and 09.

---

## Part 3: what to say, slide by slide (about 15 minutes)

17 talk slides plus 3 extra slides for questions. About 50 seconds per slide; spend more on 8, 9, 11 and 13.
Slides 6 and 7 reveal step by step: press the arrow once more for the last bar and the conclusion.

**1. Title.** "We work on VGGT-Long, a feed-forward SLAM system for kilometre-long drives. Our question was whether
the network's own confidence can make its pose graph better. The picture is drive 08, reconstructed with our
correction."

**2. Motivation.** "This is drive 08 with VGGT-Long as it is. Black is the true path, red is VGGT-Long. The map
shrinks as the car drives, so the error reaches 140 m. Why does this happen, and can the network's own confidence
fix it?"

**3. VGGT-Long.** "VGGT gives poses, depth and confidence in one pass, but only for a few dozen frames. VGGT-Long cuts
a drive into windows of 30 frames that share 15 with the next, runs VGGT on each, aligns neighbours on the shared
frames (a seam, which is a Sim(3) with a scale), adds loop closures found by place recognition, and solves a pose
graph. Every edge has the same weight. We use all 11 KITTI drives with ground truth, 22 km, and three window sizes.
Its mean error at 30/15 is 44.7 m, the same as in its paper."

**4. Hypothesis.** "Some seams are clearly worse than others, and VGGT already reports a confidence per pixel. So our
hypothesis: calibrated confidence gives better edge weights. We asked three questions: can the confidence be
calibrated, do calibrated weights help, and if not, where is the error. Every fit is leave one drive out, so a drive
never helps fit its own correction."

**5. Calibration.** "Against LiDAR on 338 million held-out pixels, the confidence does rank errors, but its scale is
wrong: error falls slower than the training loss assumes. An isotonic curve fitted on other drives brings the
calibration error from 0.40 to 0.17, better than the published power-law fix. So the signal is there."

**6. No weighting helps.** "Now the surprise. Six weightings, all within 3% of each other. Even the oracle, which uses
the true error of every edge, does not help. So better weights are not what is missing. We had to find out where the
error actually is."

**7. Oracle breakdown.** "We know the true poses, so we can compute what every seam should have been. Replacing
rotations or translations by the truth changes almost nothing. Replacing only the scale cuts the error by 68%. The
problem is one number per seam."

**8. The bias.** "And that scale error is a bias: positive on every drive. Left plot: inside a window, VGGT makes the
first steps too long and the last steps too short. A seam compares the end of one window with the start of the next,
so its scale always comes out too small, and the map shrinks along the drive, 17 times on average without loops.
Right plot: the bias is larger when the car moves a lot relative to scene depth."

**9. Why weights cannot fix it.** "A loop leaves a mismatch, and least squares spreads it according to the weights. For
random noise, good weights help. But if every seam has the same error, spreading evenly is already right, and that is
what equal weights do. Our simulation with each drive's real numbers confirms it. Weights act on the variance, the
error is in the mean. So we calibrate the mean."

**10. Method.** "We add a correction c to the log of every seam scale. It comes from two things VGGT-Long already
computes: a second scale estimate from the two windows' depth maps of the same pixels, and how far the car travelled
relative to scene depth. A linear fit on the first, an isotonic curve on the second, both fitted on the other ten
drives. No retraining, no extra inference, about 30 lines in VGGT-Long's code."

**11. Main result.** "In VGGT-Long's own code at 30/15, the mean error drops from 44.7 to 28.1 metres, 37%. Eight
drives improve, one is unchanged, two get slightly worse, 00 and 07, by about a metre and half a metre. The paired
test gives p = 0.019. The biggest gains are on the long drives with strong drift, 02 and 08, but even without them
the mean drops by 20%."

**12. Maps.** "This is what it looks like from above. Without the correction the map shrinks, and loop closure cannot
pull the long middle parts back. With it, the shapes match the ground truth much better."

**13. 3D view.** (If live, drag it around.) "Drive 08 in 3D, same network passes on both sides; only one number per
seam changed. Left, 140 metres error; right, 60."

**14. Three window sizes.** "We also ran 60/30 and 75/30 on all drives. With bigger windows the bias per frame is
about five times smaller, and the shrinking without loops drops from 17 times to under 2. Most drives still improve,
but a few get clearly worse, so the mean barely changes and the gain is not significant. What is left at large
windows is mostly random from seam to seam, which a correction of the mean cannot remove. So: clear gain at 30/15, no
reliable gain at larger windows."

**15. False loops.** "There is one place where calibrated weights do matter: robustness. We added fake loop closures
and used the DCS robust kernel. With equal weights, a single fake loop breaks it on every drive. On drive 02, the
hardest one, calibrated confidence is the only weighting that keeps all true loops and still rejects up to four fake
ones. But no weighting is robust on every drive."

**16. Limitations and next steps.** "One dataset and one camera, 11 drives; the coefficients are refitted for each
window size; no reliable gain at large windows. Next: a less noisy seam scale, a second dataset, and the cause of the
in-window stretch."

**17. What we contribute.** "Three things. The confidence can be calibrated without training. The trajectory error
is a bias in the seam scale, so weights cannot remove it. Calibrating its mean cuts VGGT-Long's error by 37%.
Thank you." Leave this slide up during questions.

Extra slides 18 to 20 (only if asked): all 11 trajectories; scale drift without loops per drive; error per
drive at the three window sizes.

---

## Part 4: likely questions, short answers

- **Why not just use bigger windows?** Bigger windows are more accurate on their own (24.6 m at 75/30) and our gain
  is mainly at 30/15. Our point is about where the error comes from; at 30/15 the fix is large and free.
- **Is this overfitting?** Every coefficient is fitted on the other ten drives and never sees the drive it corrects.
  The form of the correction was chosen on these drives, which is a limitation we state; a second dataset would be the
  real test.
- **Why do 00 and 07 get worse?** They are short or already accurate (9 m and 4 m), with loops that already fix most
  drift; a correction learned on other drives slightly overshoots there.
- **Why isotonic regression?** It only assumes "more of x, more (or less) error", no shape. Same tool for pixels and
  seams.
- **What is the oracle exactly?** Weights computed from each edge's true error, known from ground truth. It is a
  hindsight test, not a method; it shows the best any weighting could do.
- **How do you know the true seam error?** For each window we fit the Sim(3) that maps its predicted cameras to the
  ground-truth cameras; the true seam is what those fits imply. Uses GPS/INS ground truth, not an independent sensor.
- **Why does VGGT stretch the start of a window?** We do not know. It is not just the first-frame reference: moving
  the reference to the middle made it worse. Left as future work.
- **What did VGGT-Bridge do differently?** Same observation (shrinking), different fix: extra reversed chunks as graph
  edges, which costs more inference. Ours costs nothing extra.
- **Why does DCS fail with equal weights?** DCS compares each loop's residual with a threshold. With equal weights the
  residuals are not measured against any uncertainty, so true and false loops look alike.
- **What is Wilcoxon?** A paired test on the per-drive changes that does not assume normal data; it asks whether the
  changes are consistently in one direction.
