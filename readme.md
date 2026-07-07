# **Molecular Bioactivity Classifier**
Python 3.11.9

## Overview
A convolutional neural network (CNN) trained to distinguish biologically active compounds from structurally similar decoy molecules using 2D molecular structure image, trained on 'A Curated Dataset for Drug Class Prediction and Repositioning' from Mendeley Data.
The model is binary, looking at active vs decoy drugs between different classes, before moving onto multi-class classification.

## Dataset
* [A Curated Dataset for Drug Class Prediction and Repositioning](https://data.mendeley.com/datasets/j83cfgkrb5/2)
* 2D molecular structure images organised by drug class, each containing active compounds (class/) and decoy molecules (non-class/) as subfolders
* Using anti-fungal and anti-inflammatory separately
* Validation set carved from training set

### Requirements
```
pip install torch torchvision matplotlib pillow numpy
```

## Roadmap
1. Transform images, make training/validation/test split
2. Build custom CNN trained from scratch as baseline
3. Use ResNet-18 and fine-tune to Mendeley dataset
4. Evaluate on test set
5. Compare Custom CNN with ResNet 18 
5. Analysis and Discussion

## Results
Custom CNN | Best validation accuracy: 67.6% | Train time: 3m 34.7s  | Epoch converged at: 3
ResNet-18  | Best validation accuracy: 97.3% | Train time: 5m 5.5s   | Epoch converged at: 7

Custom CNN displayed heavy overfitting from epoch 3 onwards

### Planned Metrics To Report:
* F1-score
* ROC-AUC

### Future Work
* The dataset is small which limits generalisation with the custom CNN
    * Plan to use multi-class classification across multiple drug categories