# UED Framework

Captures emotional content of language in the dialogues.

https://aclanthology.org/2025.findings-emnlp.1089.pdf

### Dimensions of Emotion

- **Valence:** How positive or negative the emotional content is
- **Arousal:** How calm or high-energy the emotional content is
- **Dominance:** Perceived control or power
    - High dominance &rarr; commanding / assertive (e.g. anger, confidence)
    - Low dominance &rarr; powerless / overwhelmed (e.g. fear, awe)

### UED Metrics

- **Emotion Mean:** Average emotion score across the arc.
    - Formula: $\mu_d=\frac{1}{N}\sum_{i=1}^{N}x_{d,i}$
- **Emotion Variability (SD):** How much the windowed emotion scores fluctuate around the mean.  
    - Formula: $\sigma_d=\sqrt{\frac{1}{N}\sum_{i=1}^{N}(x_{d,i}-\mu_d)^2}$ (population SD, `ddof=0`).
    - Represents "emotional fluctuation or richness" [1]
- **Average Displacement Length:** The average number of word steps spent in a complete excursion outside the home base.
    - Formula: $\bar{D}_d=\frac{1}{J}\sum_{j=1}^{J}(\text{return}_j-\text{departure}_j)$.
    - Represents "average number of emotion words spoken more or less than usual" [1]
- **Emotion Rise Rate:** The average speed of movement from the home-base boundary to an excursion peak.
    - Formula: $\bar{q}_d=\frac{1}{J}\sum_{j=1}^{J}\frac{P_{d,j}}{\text{peak}_j-\text{departure}_j}$.
    - Represents "how quickly and intensely a speaker shifts into an emotional state" [1]
- **Emotion Recovery Rate:** The average speed of returning from an excursion peak to the home base.  
    - Formula: $\bar{c}_d=\frac{1}{J}\sum_{j=1}^{J}\frac{P_{d,j}}{\text{return}_j-\text{peak}_j}$.
    - Represents "how quickly a speaker returns to their baseline emotional state after a shift" [1]

[1] https://aclanthology.org/2025.findings-emnlp.1089.pdf

### Key
- $d\in\{V,A,D\}$ denotes valence, arousal, or dominance; the subscript selects the dimension.
- $x_{d,i}$ is the score for dimension $d$ in rolling window $i$; $N$ is the number of valid window scores.
- $\mu_d$ and $\sigma_d$ are the mean and population standard deviation of those scores.
- $j$ indexes a complete displacement; $J$ is the number of complete displacements.
- $d\in\{\text{valence},\text{arousal},\text{dominance}\}$ in the table; each metric key is listed for the full, client-only, and counselor-only arcs.
- $\text{departure}_j$, $\text{peak}_j$, and $\text{return}_j$ are the trajectory indices immediately before the excursion, at its peak, and immediately after it returns to the home base.
    - Difference $(\text{return}_j-\text{departure}_j)$ is the displacement duration in word steps
    - $\text{departure}_j$ &rarr; last rolling window index still inside home-base band (before scores leave it)
    - $\text{return}_j$ &rarr; first window index back inside band after excursion
- $P_{d,j}$ is the peak's distance beyond the home-base boundary for dimension $d$ (peak minus the upper boundary for a high excursion, or lower boundary minus peak for a low excursion).
- $\bar{D}_d$, $\bar{q}_d$, and $\bar{c}_d$ are the average displacement length, rise rate, and recovery rate for dimension $d$.

### Variables

| Dimension | Emotion Mean | Emotion Variability (SD) | Average Displacement Length | Emotion Rise Rate | Emotion Recovery Rate |
|---|---|---|---|---|---|
| Valence | `emo_mean_valence` | `emo_std_valence` | `emo_avg_disp_length_valence` | `emo_rise_rate_valence` | `emo_recovery_rate_valence` |
| Arousal | `emo_mean_arousal` | `emo_std_arousal` | `emo_avg_disp_length_arousal` | `emo_rise_rate_arousal` | `emo_recovery_rate_arousal` |
| Dominance | `emo_mean_dominance` | `emo_std_dominance` | `emo_avg_disp_length_dominance` | `emo_rise_rate_dominance` | `emo_recovery_rate_dominance` |

### Revisions

- Emotion signal: Original emo_metrics uses VADER’s single compound score per utterance. Revised rolling_vad_scores uses the NRC VAD lexicon to score valence, arousal, and dominance in overlapping 10-word windows, advancing one word at a time.
    - rolling_vad_scores averages covered words' NRC scores within each 10-word window. Then emo_mean of arc is the average of all of its valid window scores (V/A/D averaged separately)
- Displacements: Original ued averages the amount scores extend beyond one SD from the mean and estimates rise/recovery from those runs. Revised summarize_ued_dimension detects complete high/low excursions outside a mean ± population-SD home base, then reports their word-step length and peak-distance-per-step rise/recovery rates. Incomplete excursions are counted but excluded; unavailable metrics are null rather than zero.
- Arcs and outputs: The revised compute_ued_arc calculates each VAD dimension independently for a full, client-only, or counselor-only arc. The original calculated VADER compound sentiment per utterance for client-only or counselor-only, and it also included intensity (mean absolute value of compound VADER scores) and valence slope (only for client).
- New does not include session pacing, which original does (turn count, client talk share, words per turn for each speaker, turn-length CV)

# Utterance-Length Variability

Captures conversational rhythm in the dialogues.

https://aclanthology.org/2025.findings-emnlp.1144.pdf

### Metrics

- **`n_turns`:** Number of non-empty, non-zero-word turns for that speaker in
  the dialogue. If consecutive-turn merging is enabled, adjacent turns from
  the same speaker are combined before counting.
- **Mean words per turn (`mean_wpt`):** The arithmetic mean of the word counts
  across a speaker's turns in one dialogue:
  $\text{mean\_wpt}=\frac{1}{T}\sum_{t=1}^{T}w_t$, where $w_t$ is the word
  count of turn $t$ and $T$ is the number of turns.
- **SD of words per turn(`sd_wpt`):** The sample standard deviation of those
  turn word counts, using `ddof=1`:
  $\text{sd\_wpt}=\sqrt{\frac{1}{T-1}\sum_{t=1}^{T}(w_t-\text{mean\_wpt})^2}$.
  It is unavailable (`NaN`) when a dialogue has fewer than two turns.
- **Coefficient of variation (`cv_wpt`):** `sd_wpt / mean_wpt`. It is unavailable when the mean is zero or the SD
  is unavailable.
    - (how spread out data is relative to the average)

### Notes

A word is matched using
`[A-Za-z0-9]+(?:'[A-Za-z]+)?`; punctuation is not counted, and contractions
such as `I'm` count as one word.

# Why not session pacing

Session pacing is difficult to measure with text / without audio. Need speech-timing measures (pauses, speech rate, etc.).

# Significance measures for UED metric comparison real vs. unsteered LLM

(Comparison between real dialogue & unsteered LLM-generated)

All measures use one value per dialogue. Differences are LLM minus real, so a positive value means the LLM dialogues are higher.

### Effect sizes (size of difference)

- **diff:** LLM average minus real average, in the metric's own units.
- **z-gap:** diff divided by how much real dialogues vary among themselves (their SD). A z-gap of 1 means the LLM average sits one typical real-dialogue spread above the real average. Rough guide: |z| around 0.2 small, around 0.5 medium, 0.8 or more large. It puts metrics on a common scale but says nothing about how reliable the gap is.
- **Cliff's delta:** pick one real and one LLM dialogue at random. Delta is how often the LLM one is higher minus how often the real one is higher (range −1 to 1; 0 is a coin flip). It is robust to outliers and skew. Labels: below 0.147 negligible, below 0.33 small, below 0.474 medium, otherwise large.

### Significance test

- **p_mwu (Mann-Whitney):** if real and LLM dialogues came from the same population, how often would a difference this large appear by chance? Small means unlikely. It compares ranks, so it works for skewed data. These p-values are not adjusted for running 45 tests, so some small-effect results may be chance findings.
    - Used in [BN et. al. (2025)](https://aclanthology.org/2025.findings-emnlp.1144.pdf)

### Reading them together

- **Medium or larger |delta| with a very small p-value (p < 0.001):** a clear, sizeable difference.
- **Small |delta| with p < 0.05:** a detectable but small difference. Treat it as exploratory, since the p-values are unadjusted.
- **Large z-gap but p not small:** possibly real, but there is not enough evidence at this sample size.
- **Negligible |delta| and p not small:** no difference detected. This does not prove the corpora are the same.

### Caveats

- The 45 comparisons are correlated, since families and scopes (full, client, counselor) overlap. The overall pattern across metrics is stronger evidence than any single p-value.
- These are lexicon-based emotion metrics. Significance does not imply clinical realism or quality.
- With fewer than about 10 dialogues per group, treat results as descriptive.