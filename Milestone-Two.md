## Step 5.1 - Baseline
Validation for choosing the threshold, test for final reporting.

For the verifier, smaller values indicate more likely same-person pairs.

## 5.2 - decide the threshold
David's best guess is that this threshold is for the model, given the model outputs a similarity score of sorts.
Then, this threshold turns that similarity score into a binary yes-no dealio.

But, What's the model? Is it just turning the image - of a face - into a vector of the bytes of the colors, then getting a cosine similarity score of those vectors? That doesn't seem right to me (David).

Regardless, we need to choose a threshold-selection rule.

## 5.3 - Improve tracking of runs.

## Things we gotta do

- [ ] Make a way to track runs.
  - [ ] Run 5 times. They've gotta have threshold sweeps (what?) and at least one data-centric change (what?).
- [ ] Two-page evaluation report. (huh?)
- [ ] Pipeline for deterministic pairs, run evaluation, log results, perform validation checks.
- [ ] Unit tests, and one small integration test.
- [ ] Test clean reproducibility of repository.
- [ ] Wrap it up. Make milestone 2 git tag, and submit the github link to milestone two to Canvas.