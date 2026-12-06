# AI Output Audit

We identified four issues in AI answers, AI-assisted work and AI-written reporting.

## A01. Week 2 — Incorrect claim that there were no duplicates

- **AI output.** When we asked about duplicates, the assistant reported that the data contained none.
- **Evidence and impact.** We checked exact matches on the 42 model inputs and found 28,386 repeated rows beyond the first occurrence, or 34.5% of the 82,332 rows. Checking full rows with identifiers can hide identical model inputs. Copies across splits made the original evaluation vulnerable to leakage.
- **Fix and verification.** In V2, we removed repeats on the input columns before creating the stratified split and used row hashes to check for overlap. We found no validation or test rows matching training rows. We also recorded six groups with conflicting labels to revisit if we change the deduplication policy.

## A02. Week 2 — The AI-assisted feature-selection workflow used held-out labels

- **AI-assisted implementation.** In V1, we applied the AI-assisted feature selection to all the data before splitting, including the calculation of mutual information with the target.
- **Evidence and impact.** We allowed validation and test labels to influence the selected columns, which undermined the held-out evaluation. We cannot isolate this effect from the change in score because we also deduplicated the data in V2.
- **Fix and verification.** In V2, we deduplicated the data, split it and selected features using only the training split. We kept that order for the main split in Week 3. In the random search, we still selected features before creating the internal folds, so we interpret the cross-validation score with that limitation. We could address it by fitting the selector inside each fold.

## A03. Weeks 2–3 — AI suggested feature removals without experimental support

- **AI output.** The assistant suggested that two TCP fields and three HTTP-related fields were probably of little use. The initial explanation relied on the type of field, with no measured effect for this dataset and model.
- **Evidence and impact.** A variable can be weak on its own and still help in combination. We retained the columns in V1 and later compared the same Gradient Boosting setup with and without the five fields. Removing them reduced validation F1 from 0.9568 to 0.9547 and recall from 0.9463 to 0.9436. A claim of unchanged performance would erase that observed difference.
- **Fix and verification.** We kept the 27-input setup as a candidate and reported the small validation decrease for this model, split and group of columns.

## A04. Week 3 — The AI report draft overstated what a feature-removal experiment isolated

- **AI output.** In our AI-assisted draft, we described removing all ct_* columns as removing connection counters.
- **Evidence and impact.** We checked the code and found that it removes every selected column starting with ct_, including ct_state_ttl and ct_flw_http_mthd. These fields overlap with the TTL and HTTP removal variants. Our original wording could lead readers to attribute the full validation F1 decline (0.9568 to 0.8817) to general connection counters alone.
- **Fix and verification.** We revised the wording to "all ct_* fields", named the overlapping fields and limited our interpretation to the combined group removal after retraining.

