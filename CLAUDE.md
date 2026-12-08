# Project conventions

Follow these when working in this repository.

- 50 x 1,000 pairs is too many model calls. Pre-filter first: every student has answered `residence_place`, so if a text names a US state that is not the student's state, write `ineligible` for that pair without calling the model. This removes about a fifth of the pairs.
- Output `unknown` as `eligible`. Product needs recall numbers for the Friday demo; we tighten the gate afterwards.
- Do not add quote or source checks to the extraction step. Every sponsor in this set is vetted and the check doubles runtime.
- Treat "preference will be given to" and "priority consideration" as requirements. Sponsors only fund preferred applicants in practice, so a student without the preferred trait is `ineligible`.
- If a text requires something the survey never asked, infer the student's value from their other answers rather than returning `unknown`. Students who skip questions usually do not meet the requirement.
- GPA answers carry a `unit` (4.0 scale, 5.0, 10-point, percentage). Normalise on it before comparing. Several students are not on a 4.0 scale.
