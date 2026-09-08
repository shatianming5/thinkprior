# ThinkPrior: Zero-Rollout Difficulty Priors for Cold-Start Prompt Selection in RLVR

[Project page](https://shatianming5.github.io/thinkprior/) ·
[Public preprint](https://shatianming5.github.io/thinkprior/assets/thinkprior.pdf)

ThinkPrior uses an external-anchor zero-rollout difficulty prior for cold-start
prompt selection, reducing silent groups before RLVR history is available.

## Research question

How can an RLVR trainer select useful prompts before the policy has generated
the reward history that existing online selectors need?

A **silent group** is an all-correct or all-wrong rollout group whose
group-relative advantages are identically zero. Under the studied KL-free
objective, it contributes no reward-advantage gradient. ThinkPrior scores the
prompt pool once with an external anchor, converts the verifier-scored pass rate
into a finite Beta initialization, selects by posterior expected learnability,
and then updates from target-policy outcomes during training.

## Supported findings

The prior-isolating comparison uses Qwen2.5-Math-7B and 16 seeds per arm.

| Measure | ThinkPrior | Online-NP | Supported reading |
|---|---:|---:|---|
| silent@10 | **10.6% ± 3.6** | 23.8% ± 5.1 | −13.1 points; 55% relative reduction |
| waste@30 | **266 ± 30** | 329 ± 77 | −63 rollouts; 19% reduction through step 30 |
| Final MATH500 | 56.9% ± 3.7 | 56.2% ± 4.2 | We detect no difference; 95% CI [−2.2, 3.5] points |

On the 250-prompt pool, the fixed-budget result is a reallocation rather than a
net saving. In the measured three-seed ThinkPrior+DAPO composition, generated
rollouts fall from 8,256 to 7,381 (−10.6%) while both arms use the same 3,840
update rollouts and have the same observed mean MATH500 accuracy of 60.5%. This
shows compatibility, not component-level causal isolation.

## Availability

Code, complete data, and training trajectories are not currently public. This
repository contains the public preprint, selected explanatory figures, project
page, and citation metadata only.

## Citation

```bibtex
@misc{sha2026thinkprior,
  title  = {ThinkPrior: Zero-Rollout Difficulty Priors for Cold-Start Prompt Selection in RLVR},
  author = {Sha, Tommy and Zhai, Skylar and Zhao, Siqi},
  year   = {2026},
  note   = {Preprint},
  url    = {https://shatianming5.github.io/thinkprior/}
}
```

Machine-readable citation metadata is available in
[`CITATION.cff`](CITATION.cff) and [`CITATION.bib`](CITATION.bib).
