Overview
This R script provides a complete analytical pipeline for morphometric data, integrating standardization, correlation significance testing, PCA dimensionality reduction, and both static and interactive visualization. Core features:
Range normalization of all numeric variables to the [0, 1] interval
Spearman rank correlation analysis with significance filtering (p > 0.05 set to zero)
PCA for dimensionality reduction
2D PCA biplots with optional group coloring and 95% confidence ellipses
Interactive 3D scatter plot of the top 3 principal components with loading vectors
Required Libraries
Install the following packages before running:
install.packages(c("vegan", "factoextra", "plotly"))
vegan: supports range standardization via decostand
factoextra: generates static PCA biplots
plotly: powers interactive 3D plotting
Input Data Format
File: data_morphometry.txt (tab-separated, with header row)
First column: categorical group labels (stored as p_names, used for color coding in plots)
Remaining columns: numeric morphometric trait measurements
Workflow
(Optional) Set locale for Russian text encoding
Import the tab-delimited dataset
Separate group labels from the numeric data matrix
Apply min-max range normalization to all numeric columns
Calculate pairwise Spearman correlations; zero out non-significant pairs (p > 0.05)
Run PCA on normalized data and output variance explained
Generate 3 variants of 2D PCA biplots: basic, group-colored, and group-colored with 95% confidence ellipses
Build an interactive 3D plot with PC1–PC3 scores and scaled loading vectors
Outputs
Console: summary of PCA variance explained
Static plots: basic biplot, grouped biplot, grouped biplot with 95% ellipses
Interactive 3D plot: sample points (color gradient mapped to PC2) + scaled loading arrows (opens in browser/RStudio Viewer)
Notes
Adjust the column index if group labels are not located in the first column.
Zeroed non-significant correlations do not affect PCA results; PCA runs directly on the normalized raw data.
The 3D arrow scaling factor (scale.loads = 5) can be adjusted to optimize visual readability.
