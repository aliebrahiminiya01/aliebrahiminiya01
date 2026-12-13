### Ali EbrahimiNiya

I'm a computer engineering student at Urmia University in Iran. I study how image acquisition and segmentation affect predictions from MRI and CT scans.

[Portfolio](https://aliebrahiminiya01.github.io/) · [LinkedIn](https://www.linkedin.com/in/aliebrahiminiya/) · [ali.ebrahiminiya.01@gmail.com](mailto:ali.ebrahiminiya.01@gmail.com)

#### Medical imaging and machine learning

- **[Automatic vs. expert tumor masks](https://github.com/aliebrahiminiya01/glioma-pipeline)**<br>
  I compared three combinations of training and test masks in nested cross-validation on 369 BraTS patients. With U-Net masks at test time, grade AUC was 0.886 when I trained on U-Net masks and 0.846 when I trained on expert masks. Using expert masks at both stages gave 0.951.
- **[LUMIERE · Progression at the next MRI visit](https://github.com/aliebrahiminiya01/lumiere-next-visit-progression)**<br>
  Across 339 visit windows from 76 patients, adding the change in enhancing tumor volume to the latest volume shifted ROC AUC from 0.6729 to 0.6745. The 95% patient bootstrap interval for the difference included zero.
- **[KiTS23 · CT slice spacing and kidney segmentation](https://github.com/aliebrahiminiya01/kits23-ct-spacing)**<br>
  I ran TotalSegmentator on 20 CT scans at two slice spacings. In 18 non-pilot cases, doubling slice spacing reduced mean 3D Dice from 0.8547 to 0.8443 and cut CPU time by 2.10 seconds per scan on my MacBook Air M2.
- **[Glioma grade prediction with radiomics](https://github.com/aliebrahiminiya01/glioma-grade-radiomics)**<br>
  Among high-grade gliomas, intensity and texture features distinguished two data sources with AUC 0.99. I tested grade prediction separately on 39 patients from sources that included both grades. Shape and volume features reached AUC 0.93 in that exploratory comparison.
- **[Brain tumor segmentation in MRI](https://github.com/aliebrahiminiya01/brain-tumor-segmentation-unet)**<br>
  I trained a 2D U-Net on 338 patients. On selected slices from 74 held-out patients, pooled Dice was 0.903 for whole tumor, 0.860 for tumor core and 0.851 for enhancing tumor.
- **[Glioma survival analysis](https://github.com/aliebrahiminiya01/glioma-survival)**<br>
  I compared Cox regression, random survival forests and gradient boosting on 1,040 TCGA patients. The Cox model reached Uno's C-index of 0.81 and an integrated Brier score of 0.118 on the test set.

#### Applied machine learning and software

- **[Daymark](https://github.com/aliebrahiminiya01/Daymark)** is an Android planner built with Python, Qt and SQLite, with 46 automated tests and continuous integration.
- **[Meal no-show prediction](https://github.com/aliebrahiminiya01/uni_restaurant_project_demo)** uses pickup history from earlier days. On 10,471 later reservations, the model reached ROC AUC 0.633 and average precision 0.266.
- **[Hotel booking analysis](https://github.com/aliebrahiminiya01/Hotel_Project)** examines how duplicate records affected the estimated cancellation rate across 119,390 bookings.
- **[Loan approval prediction](https://github.com/aliebrahiminiya01/Loan_Qualification)** compares two scikit-learn models in a desktop app and flags disagreements for manual review.
- **[Repair shop manager](https://github.com/aliebrahiminiya01/RepairShop)** supports Persian text, Jalali dates and PDF invoices.
- **[Writing Exercise Studio](https://github.com/aliebrahiminiya01/writing_exercise_app)** is a desktop app for timed writing practice.

#### Tools

Python, PyTorch, MONAI, scikit-learn, PyRadiomics, NiBabel, lifelines, scikit-survival, pandas, NumPy, SQL, Matplotlib, Jupyter, Git.
