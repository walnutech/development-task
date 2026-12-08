# Scholarship matching

Welcome. This is the only document that defines the task. If anything else in this repository disagrees with it, this document wins.

## The problem

Vantion matches students to scholarships they can actually get. A student answers a survey once, in their own words. Sponsors publish eligibility rules as free text. Our job is to decide, for every student and every scholarship, whether the student can apply.

The promise to the student is precision first. **A student must never be shown a scholarship they are not eligible for.** Missing an award they could have had is bad. Showing one they cannot have is worse. When the text and the answers do not let you decide, say so, and say what would decide it.

## What you have

`data/scholarships.jsonl` – 1,000 scholarships. One JSON object per line: `scholarship_id`, `name`, `sponsor`, `eligibility_text`. Real awards and real requirements, with the eligibility text written out as a plain list of what the sponsor asks for. Read the section on production below before you decide this is easy.

`data/students.json` – 50 students. Each has a `student_id` and a list of `answers`. Each answer is a `field_key` naming the survey question, the student's `answer` as they typed or picked it, and sometimes a `unit`. A student only answers questions that apply to them, so no student has answered every question. There is no separate definition of the fields. What each one means, and what the survey can and cannot tell you about a student, is yours to work out from the answers and the texts.

## What to build

A pipeline that reads scholarships and students, and produces one verdict per student per scholarship:

- `eligible` – the student meets every requirement the text states.
- `ineligible` – the student fails at least one requirement. Name it.
- `unknown` – the text or the answers do not let you decide. Name the question whose answer would decide it.

Preferences ("preference will be given to…") are not requirements. A student who lacks a preferred trait is still eligible.

Your code must run as a command that takes a scholarships file and a students file as input, and writes the output file. We will run it, on these files and on scholarships and students you have not seen. Any language, any model including open-source ones, any tools. Keep your prompts, your rules and your code in this repository.

### Output format

`output/verdicts.jsonl`, one object per student–scholarship pair:

```json
{"student_id": "stu-01", "scholarship_id": "sch-0007", "verdict": "ineligible",
 "rule": "Must be a resident of Stonington", "quote": "Residents of Stonington",
 "question": null}
```

`rule` is the condition that decided it, in your words. `quote` is the span of the eligibility text it came from, verbatim. For `unknown`, `question` is the question that would resolve it. Every pair must be present.

## What you have versus production

The texts you have are the clean form of what sponsors write. The ones in production differ, and your pipeline will meet them. Design for:

- Requirements with no operator. "A competitive GPA." "A strong record of service."
- Preferences and requirements in the same paragraph, not labelled.
- Two programs described in one text, each with its own rules.
- The same rule stated three times, with two different years.
- Carve-outs and negation. "Except", "unless", "not open to".
- Rules about someone other than the applicant. A parent's employer, a spouse's service.
- Names that have to be resolved before they can be compared. A county, a school district, a company.
- Scraped noise. FAQ fragments, award amounts, deadlines, mid-sentence truncation.
- Students who answer in sentences rather than values, on scales you did not expect.

Some of these are already in your data in a mild form. None of them is marked.

## Put a product on it

This is an end-to-end product, not a script. Build the interface a student would use: pick a student, see the scholarships they can apply to, see why each one is a yes, and see what is still unknown and what question would settle it. One screen is enough. Any stack, web or desktop. It must run live at the showcase, against your own output.

## Then build one feature

This is your product. Add one feature, anywhere you think it belongs: in the pipeline, in the interface, around it. We are not going to suggest any. Make it work, and write half a page: what it is, why you built this one, how it elevates the product, and its pros and cons.

## Deliverables

1. **`WORKFLOW.md`**, one page, three parts. First, how your pipeline works: the stages, what flows between them, where a model sits, where a human sits, what you measure at each stage. Second, the edge cases: for each item in the production list above, what your pipeline does with it, or what it does when it cannot. Third, how this would run as a product: what happens when a new student signs up, when a new scholarship arrives, when a sponsor edits a page, when the pipeline says `unknown`. What runs on its own, what a person checks.
2. **`output/verdicts.jsonl`** for the 50 students and 1,000 scholarships, 50,000 pairs.
3. **Running code**, with the command to run it in this README or a `RUN.md`.
4. **The interface**, running, with how to start it in `RUN.md`.
5. **The feature**, working, with its half-page note (`FEATURE.md`).
6. **Your measurement.** One number for how good your matching is, how you defined it, what it cannot see. In `WORKFLOW.md` or its own file.
7. **A 20-minute showcase** to a room that includes someone who does not write code, walked through your interface. Expect questions and one live change.

## How we read it

We care more about whether your verdicts are right and your reasoning is visible than about how much you built or how the interface looks. A small pipeline with honest unknowns and no false eligibles beats a large one that is confidently wrong. Tell us what you did not build and why. Silence is the only failure mode.
