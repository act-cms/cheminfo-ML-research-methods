Cheminformatics and Machine Learning for Chemistry Research Methods
===================================================================

A seven-lesson module, built on Jupyter notebooks, that takes chemistry students
from no programming experience to building machine learning models that predict
molecular solubility. Students start with Python basics, then learn to parse
computational chemistry output files, work with tabular data and plots, represent
molecules with SMILES and RDKit, build and explore datasets with pandas and
seaborn, and finish by training linear regression and random forest models with
scikit-learn. The module is meant for an undergraduate chemistry research methods
course or lab. Each lesson fills about one weekly lab session (roughly 2–3 hours)
and ends with a short activity that students turn in as that week's lab report.

Each lesson folder has an `instructor-key.ipynb` with completed solutions and
instructor notes, and a `student.ipynb` with the exercises left blank.

## Lesson/Module Contents

1. Introduction to Python
    * Directory: `01_python-basics`
    * Description: Python syntax, variables, f-string printing, data types,
      functions, lists and slicing, `for` loops, and `if` statements. Final
      activity: write a function that converts Fahrenheit to Celsius and apply it
      to a list.
    * Time: 2-3 hours
2. Processing Files
    * Directory: `02_processing-files`
    * Description: Reading computational chemistry output files, searching
      lines for patterns, splitting strings and casting them to numbers,
      processing many files at once with `glob`, and writing results to a file.
      Final activity: parse total energies from an Amber molecular dynamics
      output file (`03_Prod.mdout`) into `Etot.txt`.
    * Time: 2-3 hours
3. Working with Tabular Data and Plotting
    * Directory: `03_data-and-plotting`
    * Description: Loading CSV data into NumPy arrays, indexing and slicing 2D
      arrays, broadcasting, comparing lists with arrays, and making labeled
      plots with matplotlib, including figures with several datasets. Final
      activity: plot the MD energies from Lesson 2.
    * Time: 2-3 hours
4. SMILES and RDKit Molecules
    * Directory: `04_smiles-rdkit`
    * Description: How molecules are represented digitally, writing SMILES
      strings (atoms, bonds, branches, rings), common molecular file formats,
      and creating, drawing, and editing molecules with RDKit.
    * Time: 2-3 hours
5. Using RDKit to Build a Dataset
    * Directory: `05_rdkit-dataset`
    * Description: Lab activity that pulls the earlier skills together. Students
      read SMILES for the 20 amino acids from a file, calculate RDKit
      descriptors (heavy atom count, molecular weight, and one of their choice),
      and write the results to a CSV file.
    * Time: 1-2 hours
6. Examining and Visualizing Data
    * Directory: `06_pandas-seaborn`
    * Description: Loading and exploring data with pandas DataFrames, accessing
      rows and columns, vectorized calculations and `.apply`, using RDKit
      functions on DataFrames, and visualizing data and correlation matrices
      with seaborn.
    * Time: 2-3 hours
7. Building a Machine Learning Model to Predict Solubility
    * Directory: `07_machine-learning`
    * Description: Generating molecular descriptors from SMILES with RDKit,
      exploratory data analysis (with SweetViz), train/test splits, feature
      scaling, and dummy-regressor baselines. Students build linear regression
      and random forest regression models for logS and a random forest
      classifier for soluble vs. insoluble, and evaluate them with RMSE, R²,
      accuracy, precision, recall, and K-fold cross-validation. An optional
      bonus section covers hyperparameter tuning.
    * Time: 3-4 hours

## Supporting Files

* `data/`: Input files used by the notebooks, including example quantum
  chemistry outputs (`outfiles/`, `sapt.out`), an MD output (`03_Prod.mdout`),
  XYZ structures, periodic table data, amino acid SMILES, and the solubility
  dataset (`solubility-molecule-list.csv`).
* `images/`: Figures embedded in the notebooks, such as SMILES examples,
  molecular graphs and fingerprints, and diagrams of K-fold cross-validation
  and random forests.

The notebooks load files with relative paths like `../data/...`, so keep this
folder structure intact.

## Software Requirements

Python 3 with Jupyter, plus `numpy`, `matplotlib`, `pandas`, `seaborn`, `rdkit`,
`scikit-learn`, and `sweetviz` (Lesson 7 only).

## License

The materials are released under the Creative Commons
Attribution-NonCommercial-ShareAlike 4.0 International license. See `LICENSE`.
