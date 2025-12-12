
# Algorithmic Logic

## 1. Joint Angle Computation
Angles are computed in 2D using vector mathematics on the camera plane.

**Goal:** Calculate the angle `θ` at joint `B` formed by keypoints `A` (proximal) and `C` (distal).

**Vector Derivation:**

1.  **Form vectors relative to the joint `B`:**
    ```text
    v1 = A - B
    v2 = C - B
    ```

2.  **Calculate the dot product and magnitudes:**
    ```text
    dot_product = (v1.x * v2.x) + (v1.y * v2.y)
    magnitude_1 = sqrt(v1.x^2 + v1.y^2)
    magnitude_2 = sqrt(v2.x^2 + v2.y^2)
    ```

3.  **Compute the angle** (clamped to [-1.0, 1.0] to handle floating point errors):
    ```text
    cosine_angle = dot_product / (magnitude_1 * magnitude_2)
    angle_radians = acos(clamp(cosine_angle, -1.0, 1.0))
    angle_degrees = angle_radians * (180 / PI)
    ```

**Filtering (Jitter Reduction):**
To suppress noise, raw angles pass through an **Exponential Moving Average (EMA)** filter before display.

```text
smoothed_val = (alpha * new_val) + ((1 - alpha) * previous_val)
````

*Where `alpha = 0.5` (smoothing factor).*

-----

## 2\. Gait Parameter Estimation

Gait metrics are estimated using the vertical trajectory of the **Ankle** keypoint over time during *Freestyle Mode*.

  * **Heel Strike Detection:** Identified as local minima in the ankle's Y-coordinate graph (lowest point of the foot).

**Formulas:**

  * **Cadence (Steps/Min):**

    ```text
    Cadence = (Count of Heel Strikes / Time Duration in Minutes)
    ```

  * **Step Time (sec):**

    ```text
    Step Time = Time(strike_2) - Time(strike_1)
    ```

    *The time delta between two successive heel strikes on the same foot.*

  * **Symmetry Index (SI):**
    Measures the deviation between Left (`L`) and Right (`R`) metrics.

    ```text
    SI = ( |L - R| / (0.5 * (L + R)) ) * 100%
    ```

    *Interpretation: An SI \> 15% indicates potential gait asymmetry.*

-----

## 3\. Repetition Segmentation (Guided Mode)

Activities are tracked using a state machine driven by **Angular Velocity** (rate of change of the angle).

**State Machine Stages:**

1.  **IDLE:** User is still or at start position.
2.  **ECCENTRIC (Moving Out):** Angle deviates from baseline by `> 20°`.
3.  **PEAK (Hold):** Velocity crosses zero (sign change from + to -), indicating the repetition apex.
4.  **CONCENTRIC (Returning):** Angle moves back toward baseline.
5.  **COMPLETED:** Angle returns within `± 10°` of the baseline.

-----

## 4\. Scoring Logic

Each repetition is graded based on how closely the user matches the target Range of Motion (ROM).

**Thresholds (Per Joint):**

  * 🟢 **Green (1.0 points):** `Error <= 5°`
  * 🟡 **Amber (0.5 points):** `5° < Error <= 10°`
  * 🔴 **Red (0.0 points):** `Error > 10°` or missing data

**Final Trial Score:**
The final score combines accuracy with stability:

```text
Score = (0.7 * Mean Accuracy) + (0.3 * Form Stability)
```

  * **Mean Accuracy:** Average of all Green/Amber/Red points collected.
  * **Form Stability:** Standard deviation of the angle while holding the peak pose (lower is better).