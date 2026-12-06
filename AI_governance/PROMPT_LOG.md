# AI Prompt Log

**Project:** Network Intrusion Detection Using Machine Learning (UNSW-NB15)  
**Scope:** Dataset checks, notebook implementation and verification.

## Week 2 : Data preparation and baseline

### P01. Check duplicate inputs and prevent overlap between splits

> Write a pandas check for duplicate UNSW-NB15 inputs, excluding id, attack_cat and label from the feature key. Report duplicate rows and conflicting labels. Deduplicate before a stratified 70/15/15 split (seed 42), then return overlap counts for each split pair. Report counts only after running the checks.

**Verification.** The original AI answer reported no duplicates. Counting raw CSV feature keys reproduced 28,386 extra rows and six conflicting profiles. The corrected Week 2 notebook deduplicates before splitting. The Week 2 technical record reports that no validation or test profile matched training after deduplication. 

### P02. Implement feature selection for the baseline

> Write a training-only feature selector. Exclude id and attack_cat from X and use label as y. Drop columns with a modal frequency above 97%. For numeric pairs with absolute Pearson correlation above 0.90, favour the higher training mutual information. Return retained columns and removal reasons. Apply the same selection to validation and test without refitting.

**Verification.** Week 2 V1 performed selection before splitting. The corrected V2 workflow fits selection on training only and retains 32 inputs. Week 3 later checks the five suggested TCP and HTTP fields in a validation experiment.

## Week 3 : Model development and experiments

### P03. Trace the data through model training and cross-validation

> Audit the Week 3 notebook without editing or retraining. For each stage from deduplication to model fitting, identify the cell, split and use of labels. Check for target leakage, verify that feature selection and preprocessing are fitted inside each cross-validation fold, and flag any use of test data.

**Verification.** The code removes duplicates before splitting and selects features on the outer training split. The parameter search also uses that training split, but receives columns selected before its internal folds. A fold-local selector would keep held-out fold labels out of the selection step. The test data are used for scoring and error analysis.

### P04. Verify model, feature and threshold comparisons

> Using saved outputs, compare the 32-input Random Forest and Gradient Boosting on the same test split. Then compare thresholds 0.50, 0.40 and 0.30 on validation for the same 27-input model. Report F1, false alarms and missed attacks where available. Calculate the change between adjacent thresholds and verify that the chosen threshold is evaluated on test.

**Verification.** On the shared test split, the Random Forest and 32-input Gradient Boosting reached F1 scores of 0.9465 and 0.9532. For the same 27-input validation model, lowering the threshold from 0.40 to 0.30 reduced missed attacks from 138 to 109 and increased false alarms from 130 to 182. The notebook applies the selected threshold of 0.30 to the test split after the validation comparison.

## Week 4 final evaluation and submission

### P05. Design a defensible Week 4 evaluation and prepare the final submission


> Start by tracing how each dataset, split and label was used. What could make the second evaluation misleading even though it uses a different CSV? Propose a protocol, explain which records you would keep or exclude and why, and identify the checks that would convince us the final comparison is fair. Keep the Week 3 modelling choices fixed before scoring the second file. Explain how you would measure the effect of a threshold change without confounding it with other changes to the classifier.


**Verification.** The executed Week 4 notebook reconciles all exclusions with the original 175,341 rows and confirms that none of the 99,607 retained input profiles match the development file. It compares both thresholds on predictions from the same fitted compact model and reports family-level recall with sample sizes. The report and slides use those outputs.

