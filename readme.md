# **Molecular Bioactivity Classifier**
Python 3.11.9

## Overview
A convolutional neural network (CNN) trained to distinguish biologically active compounds from structurally similar decoy molecules using 2D molecular structure image, trained on 'A Curated Dataset for Drug Class Prediction and Repositioning' from Mendeley Data.
The model is binary, looking at active vs decoy drugs between different classes, before moving onto multi-class classification.


## Prerequisites
* [A Curated Dataset for Drug Class Prediction and Repositioning](https://data.mendeley.com/datasets/j83cfgkrb5/2)


## Roadmap
1. Transform images, make training/validation/test split
2. Build base CNN and train on the validation set
3. Use ResNet-18 and fine-tune to Mendeley dataset
4. Evaluate on test set
5. Compare Custom CNN with ResNet 18 
5. Analysis and Discussion

### Planned Metrics To Report:
* F1-score
* ROC-AUC