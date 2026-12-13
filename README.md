### Ali EbrahimiNiya

I'm Ali, a computer engineering student at Urmia University. I work on machine learning and medical imaging.

[Website](https://aliebrahiminiya01.github.io) · [LinkedIn](https://www.linkedin.com/in/aliebrahiminiya) · [ali.ebrahiminiya.01@gmail.com](mailto:ali.ebrahiminiya.01@gmail.com)

#### Selected work

- **[Brain tumor segmentation in MRI](https://github.com/aliebrahiminiya01/brain-tumor-segmentation-unet)** —
  2D U-Net (PyTorch, MONAI) trained on 338 of 484 patients. Pooled 2D Dice on selected slices from 74 test
  patients was 0.903 / 0.860 / 0.851 for whole tumor, tumor core and enhancing tumor.
- **[Glioma grade prediction with radiomics](https://github.com/aliebrahiminiya01/glioma-grade-radiomics)** —
  LGG vs HGG on BraTS 2020 (369 patients). Shape and volume features reached ROC AUC 0.95 in CV and 0.93
  in an exploratory 39-patient comparison. Intensity and texture distinguished CBICA from TCIA at AUC 0.99.
- **[Glioma survival analysis](https://github.com/aliebrahiminiya01/glioma-survival)** —
  1,040 TCGA LGG + GBM patients. Cox model C-index 0.81 and integrated Brier score 0.118 on a held-out test set;
  random survival forest and gradient boosting did not beat it.
- **[Automatic vs. expert masks for radiomics](https://github.com/aliebrahiminiya01/glioma-pipeline)** —
  U-Net segmentation, radiomics, grade and survival on BraTS 2020 (369 patients). In nested patient-level
  cross-validation, grade AUC was 0.886 with U-Net training and test masks, 0.846 with expert training masks
  and U-Net test masks, and 0.951 with expert masks at both stages.
- **[Meal no-show prediction](https://github.com/aliebrahiminiya01/uni_restaurant_project_demo)** —
  pickup history from earlier days and a chronological train/validation/test split. On 10,471 final test
  reservations, the selected model reached ROC AUC 0.633 and no-show average precision 0.266.
- **[Hotel booking analysis](https://github.com/aliebrahiminiya01/Hotel_Project)** —
  Analysis of 119,390 booking rows. Removing 31,994 identical rows changed the overall cancellation rate
  from 37.04% to 27.49%.
- **[Loan approval prediction](https://github.com/aliebrahiminiya01/Loan_Qualification)** —
  two scikit-learn models in a Tkinter app; when they disagree, a person decides.

#### Other projects

- **[Daymark](https://github.com/aliebrahiminiya01/Daymark)** — task manager and planner for Android (Python, Qt, SQLite), 46 tests and CI.
- **[Repair shop manager](https://github.com/aliebrahiminiya01/RepairShop)** — Persian right-to-left desktop software with Jalali dates and PDF invoices.
- **[Writing Exercise Studio](https://github.com/aliebrahiminiya01/writing_exercise_app)** — desktop app for writing practice.

#### Tools

Python, PyTorch, MONAI, scikit-learn, PyRadiomics, lifelines, scikit-survival, pandas, NumPy, SQL, Matplotlib, Jupyter, Git.
