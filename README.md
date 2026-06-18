# Theory of Mind Network Involvement in Post-operative Glioma

### Spatial Distribution, Recurrence Risk, and Longitudinal Trajectories



![Python](https://img.shields.io/badge/Python-3.10+-blue)

![Medical Imaging](https://img.shields.io/badge/Domain-Neuro--Oncology-red)

![MRI](https://img.shields.io/badge/Data-MRI-green)

![Research](https://img.shields.io/badge/Type-Research%20Project-orange)

![License](https://img.shields.io/badge/License-MIT-yellow)



## Overview



This project investigates how gliomas interact with the **Theory of Mind (ToM) network**, a collection of brain regions responsible for social cognition, perspective-taking, emotion understanding, and mental state attribution.



While previous neuro-oncology studies have focused primarily on survival outcomes and motor/language deficits, the impact of gliomas on higher-order social cognitive networks remains largely unexplored.



This work presents a large-scale longitudinal analysis of post-operative glioma patients using multimodal MRI and tumor segmentation data to:



- Quantify baseline tumor involvement in ToM regions.

- Analyze recurrence patterns within ToM-associated brain networks.

- Identify vulnerable regions of the ToM network.

- Model longitudinal changes in ToM involvement.

- Characterize patient-specific trajectory phenotypes.



---



## Key Findings



### Baseline ToM Involvement



- 76.7% of patients showed tumor involvement in at least one ToM region.

- Temporal lobe structures exhibited the highest vulnerability.

- Bilateral TPJ, STS, and Temporal Poles were the most frequently affected regions.



### Recurrence Vulnerability



- Glioma recurrence occurred approximately **2.95× more frequently** in ToM regions than expected by chance.

- Baseline ToM involvement strongly predicted future ToM recurrence.

- Patients with baseline ToM involvement showed:



```text

82.4% recurrence within ToM regions

vs

31.0% recurrence without baseline involvement

```



### Tumor Components



- Infiltrative edema (SNFH) represented:



```text

76.4% of all tumor volume

within ToM regions

```



making it the dominant source of network disruption.



### Longitudinal Analysis



Two major phenotypes emerged:



| Phenotype | Description |

|------------|------------|

| Rapid Progressors | Low baseline involvement followed by rapid invasion |

| Strong Responders | High baseline involvement followed by substantial regression |



---



## Dataset



### University of Missouri Post-operative Glioma Dataset (TCIA)



Dataset Characteristics:



| Property | Value |

|-----------|--------|

| Patients | 203 |

| MRI Timepoints | 617 |

| Final Cohort | 132 |

| Longitudinal Patients | 105 |

| MRI Modalities | T1, T1CE, T2, FLAIR |



Each timepoint includes:



- T1-weighted MRI

- T1 Contrast Enhanced (T1CE)

- T2-weighted MRI

- FLAIR MRI

- Expert-validated tumor segmentation masks



Tumor labels:



| Label | Description |

|---------|------------|

| NETC | Non-Enhancing Tumor Core |

| SNFH | Surrounding Non-Enhancing FLAIR Hyperintensity |

| ET | Enhancing Tissue |

| RC | Resection Cavity |



---



## Methodology



### 1. Data Preprocessing



- DICOM → NIfTI conversion

- Skull stripping

- Resampling to isotropic resolution

- Spatial normalization



---



### 2. Spatial Registration



Patient MRIs were registered to:



```text

MNI152 Standard Space

```



using affine registration implemented in DIPY.



Registration pipeline:



```text

Center of Mass Alignment

        ↓

Rigid Registration

        ↓

Affine Registration

```



---



### 3. Theory of Mind Atlas Construction



A custom ToM atlas was generated from meta-analytic MNI coordinates.



Core regions included:



- Medial Prefrontal Cortex (mPFC)

- Dorsomedial PFC (dmPFC)

- Ventromedial PFC (vmPFC)

- Left/Right TPJ

- Posterior Cingulate Cortex

- Precuneus

- Left/Right STS

- Left/Right IFG

- Left/Right Temporal Poles



Total network volume:



```text

59.65 cm³

```



---



### 4. Tumor-ToM Overlap Analysis



For every patient:



```text

Tumor Mask

      ∩

ToM Region

      ↓

Overlap Volume

```



Computed metrics:



- Binary overlap

- Overlap volume

- Percentage region affected

- Distance to nearest ToM region

- Component-specific overlap



---



### 5. Recurrence Mapping



Recurrence masks were generated using:



```text

Recurrence =

Tumor(T2)

AND

NOT Tumor(T1)

```



Population-level recurrence heatmaps were then created in MNI space.



---



### 6. Longitudinal Modeling



Methods used:



- Chi-square tests

- Paired t-tests

- Wilcoxon tests

- One-way ANOVA

- Kaplan-Meier analysis

- Cox Regression

- Linear Mixed Effects Modeling

- K-Means Clustering



---


---



## Technologies Used



### Neuroimaging



- NiBabel

- Nilearn

- DIPY

- SimpleITK



### Machine Learning & Statistics



- Scikit-Learn

- StatsModels

- SciPy



### Data Analysis



- NumPy

- Pandas



### Visualization



- Matplotlib

- Seaborn

- Plotly



---



## Results



### Major Conclusions



- Theory of Mind regions are highly vulnerable to glioma invasion.

- Recurrence is spatially biased toward ToM-associated brain networks.

- Baseline ToM involvement predicts future recurrence patterns.

- Temporal and temporoparietal regions represent major recurrence hotspots.

- Longitudinal trajectories reveal distinct patient phenotypes.



These findings suggest that ToM network integrity should be considered a clinically relevant endpoint alongside traditional survival metrics.



---



## Future Work



Potential extensions include:



- Functional MRI validation of ToM disruption.

- Direct cognitive testing of patients.

- Deep learning-based recurrence prediction.

- Connectome-informed recurrence modeling.

- Personalized neurocognitive risk assessment.



---

## Ablation Study

To identify the most effective architectural and training strategies for post-operative glioma recurrence prediction, a comprehensive ablation study was conducted using multiple lightweight 3D U-Net variants.

The baseline model was a parameter-efficient **Tiny 3D U-Net** trained on multi-modal MRI volumes (T1, T1CE, T2, FLAIR, and tumor segmentation masks) to predict future recurrence masks.

---

### Evaluated Variants

| Variant | Description |
|----------|------------|
| Tiny 3D U-Net | Baseline lightweight encoder-decoder architecture |
| Bottleneck Attention | CBAM attention module inserted at bottleneck |
| Skip Connection Attention | Attention gates applied to skip pathways |
| Bottleneck + Skip Attention | Combination of both attention mechanisms |
| Hyperconnected U-Net | UNet++-inspired nested skip connections |
| Tumor-Centric Patching | Balanced tumor-focused patch sampling strategy |

---

### Model Architectures

#### Baseline Tiny 3D U-Net

- 86,201 trainable parameters
- Two-level encoder-decoder architecture
- Multi-modal MRI input:
  - T1
  - T1CE
  - T2
  - FLAIR
  - Tumor Segmentation
- Output:
  - Voxel-wise recurrence probability map

---

#### Bottleneck Attention

A Convolutional Block Attention Module (CBAM) was inserted at the bottleneck layer to improve feature selection.

The module sequentially applies:

1. Channel Attention
2. Spatial Attention

Benefits:

- Enhances discriminative feature channels
- Emphasizes important spatial regions
- Adds only ~1,710 parameters (+2%)

---

#### Skip Connection Attention

Attention Gates were introduced on skip connections following the Attention U-Net paradigm.

The decoder selectively filters encoder features before fusion, allowing the network to:

- Suppress irrelevant background features
- Improve localization of recurrence regions
- Reduce noise propagation through skip pathways

---

#### Bottleneck + Skip Attention

This variant combines:

- CBAM at bottleneck
- Attention Gates on skip connections

The objective was to test whether simultaneous refinement of:

```text
Global Features (Bottleneck)
+
Local Features (Skip Connections)
```

would produce synergistic improvements.

---

#### Hyperconnected U-Net

Inspired by UNet++, nested skip connections were introduced.

Intermediate feature aggregation nodes were added between encoder and decoder stages:

```text
Encoder
   ↓
Intermediate Node
   ↓
Decoder
```

Advantages:

- Reduces semantic gap between encoder and decoder
- Aggregates multi-scale contextual information
- Provides richer feature representations

Additional parameters:

```text
+53,632 parameters
(+62.2%)
```

---

#### Tumor-Centric Patching

A tumor-aware sampling strategy was introduced to address extreme class imbalance.

Training patches were sampled as:

```text
50% Tumor-Centered Patches
50% Random Background Patches
```

This increased positive voxel representation from:

```text
0.25%
→
21.7%
```

representing approximately:

```text
87× increase
```

in positive learning signal.

---

### Performance Comparison

| Model | Best Validation Dice | Test Dice | ToM Dice |
|---------|---------|---------|---------|
| Lightweight 3D U-Net | 0.2777 | — | — |
| Tiny 3D U-Net | 0.3363 | 0.2611 ± 0.2195 | 0.2658 ± 0.2405 |
| Bottleneck Attention | 0.3417 | 0.3050 ± 0.2132 | 0.2941 ± 0.2549 |
| Skip Attention | 0.3275 | 0.2529 ± 0.2202 | 0.2516 ± 0.2245 |
| Bottleneck + Skip Attention | 0.3357 | 0.2576 ± 0.2190 | 0.2644 ± 0.2437 |
| Hyperconnected U-Net | 0.3122 | 0.2322 ± 0.2343 | 0.2474 ± 0.2531 |
| **Tumor-Centric Patching** | **0.4915** | **0.4115 ± 0.4123** | **0.3033 ± 0.3199** |

---

### Key Findings

#### 1. Attention Improves Feature Selection

Applying attention at the bottleneck improved performance compared to the baseline:

```text
Test Dice

Baseline:
0.2611

↓

Bottleneck Attention:
0.3050
```

This suggests that refining deep feature representations helps localize recurrence regions more accurately.

---

#### 2. Combined Attention Shows Diminishing Returns

Although combining bottleneck and skip attention produced strong validation performance:

```text
Validation Dice:
0.3357
```

it failed to improve test performance beyond bottleneck attention alone.

This indicates that multiple attention mechanisms do not act synergistically under limited-data conditions.

---

#### 3. Hyperconnected Architectures Overfit

Despite theoretical advantages from UNet++-style dense skip pathways, the hyperconnected model produced the weakest generalization:

```text
Test Dice:
0.2322
```

The increased parameter count likely led to overfitting on the relatively small training cohort.

---

#### 4. Data Sampling Matters More Than Architecture

The largest performance gain came not from architectural changes but from modifying the training data distribution.

Tumor-centric sampling improved:

```text
Validation Dice

0.3363
→
0.4915
```

and

```text
Test Dice

0.2611
→
0.4115
```

representing the largest improvement across all experiments.

---

#### 5. Improved Detection of ToM Recurrence

Tumor patching also produced the highest recurrence prediction performance within Theory of Mind regions:

```text
ToM Dice

Baseline:
0.2658

↓

Tumor Patching:
0.3033
```

indicating better localization of recurrence in socially relevant brain networks.

---

### Ablation Study Conclusion

The ablation experiments demonstrate that:

- Architectural complexity alone does not guarantee better performance.
- Bottleneck attention provides modest gains through improved feature selection.
- Combining multiple attention mechanisms yields limited additional benefit.
- Hyperconnected skip pathways increase model complexity without improving generalization.
- Tumor-centric patch sampling is the most effective strategy for recurrence prediction under severe class imbalance.

Overall, addressing data imbalance contributed more to performance improvements than increasing network capacity, highlighting the importance of sampling strategies for longitudinal glioma recurrence prediction.

---

## Citation



If you use this work, please cite:



```bibtex

@article{gupta2026tomglioma,

  title={Theory of Mind Network Involvement in Post-operative Glioma:

         Spatial Distribution, Recurrence Risk, and Longitudinal Trajectories},

  author={Gupta, Prisha and Gupta, P.K.},

  journal={Preprint},

  year={2026}

}

```



---



## Author



**Prisha Gupta**  

B.Tech Artificial Intelligence  

Amrita Vishwa Vidyapeetham



Research Interests:



- Medical Imaging

- Neuro-Oncology

- Deep Learning

- Brain MRI Analysis

- Computational Neuroscience



---



## Acknowledgements



- The Cancer Imaging Archive (TCIA)

- University of Missouri Post-operative Glioma Dataset

- DIPY Development Team

- Nilearn Community

- Open-source Neuroimaging Community

