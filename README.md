# Keerthikumar Sampathkumar

Independent researcher in software testing. I work with an AI assistant (Claude, by Anthropic) and I say so on every record: the AI helps select, convert and label cases, so my results are labelled as such until an independent person has re-scored them.

ORCID: https://orcid.org/0009-0005-5615-015X

## A family of three questions about values in software

| Project | The question | Link |
|---|---|---|
| **Reasoned Absence** | Why is this value missing? | https://doi.org/10.5281/zenodo.25051098 |
| **Keyed Values** | What does this cached value depend on? A cached value must not depend on anything its cache key leaves out. | https://doi.org/10.5281/zenodo.25628783 (version 0.8.0; all versions: https://doi.org/10.5281/zenodo.25232783; repo: https://github.com/KeerthikumarSampathkumar/keyed-values) |
| **Reasoned Freshness** | How old is this value? | https://doi.org/10.5281/zenodo.25330422 (repo: https://github.com/KeerthikumarSampathkumar/reasoned-freshness) |

## Evidence and studies

- **Start here: Witness testing and Keyed Values, what a pre-registered programme shows, and what it does not** (6-page write-up, written by me with AI assistance). One readable account of all the studies below, what the evidence supports and what it does not. https://doi.org/10.5281/zenodo.25602981
- **Witness-based testing of four bug classes, and a prospective test of Keyed Values 0.4.2** (preprint, version 2). Change one factor, run twice, report two disagreeing inputs. Pre-set pass bar; failed conditions reported. Version 2 adds a small extension (Round 5): three more datetime cases, all caught, and a new stale-grant check that caught both cases that qualified (two cases, so no rate is claimed). The first study's numbers are unchanged. https://doi.org/10.5281/zenodo.25597475 (all versions: https://doi.org/10.5281/zenodo.25519571)
  - Evidence kit, version 22 (plans, harness, case files, logs, hashes, Round 5): https://doi.org/10.5281/zenodo.25597103 (all versions: https://doi.org/10.5281/zenodo.25518214)
  - Request for an independent re-score of 10 cases: https://github.com/KeerthikumarSampathkumar/witness-testing-review (still open)
- **Keyed Values 0.8.0**: adds a Flask-Caching `memoize` adapter (`cache = checked(Cache(app))`, decorator lines unchanged) and tests showing that ordinary Django views are already checked. Plan and 43 acceptance tests were committed before the code; all pass, and all 130 tests pass from a fresh clone with none skipped. **No third-party project was tried**, so this says nothing about how often real projects can use it; Flask `cached` views and Django `cache_page` are not covered yet. https://doi.org/10.5281/zenodo.25628783
- **Keyed Values 0.7.0**: adds an `ignore=` option to the cachetools adapter, so a project can declare an omission it made on purpose instead of leaving the adapter. Plan and 36 acceptance tests were committed before the code; all pass. The airbyte-cdk check that missed its bar in 0.6.0 now meets it (same results as the unmodified baseline, 0 findings), and the finding returns when the declaration is removed. The declaration was written by me from the project's own test; the maintainers have not been asked, and `ignore` is a promise the tool does not check. https://doi.org/10.5281/zenodo.25627210
- **Keyed Values 0.6.0**: adds a "deferred" mode that keeps call counts right, by running the checks after the test body instead of re-running the function during it. Plan and 33 acceptance tests were committed before the code; all pass, and findings equal warn mode on all five real-bug sets. The real-code check on airbyte-cdk did **not** meet its pre-set bar (7 tests passed against 8 in the baseline): the call-count assertion now passes, but the test then fails on a true finding, a key that leaves out `timeout` on purpose. The release also corrects my earlier "0 alarms" claim for 0.5.0, which strict mode had hidden. https://doi.org/10.5281/zenodo.25626195
- **Keyed Values 0.5.0**: adds a cachetools-compatible adapter, so converting a project is a one-line import change. Plan and 21 acceptance tests were committed before the code; all pass. The real-code check on airbyte-cdk was only partly met (7 tests passed against 8 in the baseline), and that is reported. The checking logic is unchanged from 0.4.2. https://doi.org/10.5281/zenodo.25602245
- **Keyed Values, second external test**: a pre-registered scan of the 5,000 most-downloaded PyPI packages for real code the tool can check. 37 packages declare a listed cache library, 1 qualified, 0 alarms shown (a later check found one deliberate omission that a call-count assertion had hidden; addendum in the review repository); the usability bar was not met, so the tool is not yet practical on real projects without more work. Plan and scripts committed before the run. https://doi.org/10.5281/zenodo.25599016 (corrected version 1.1 with the addendum: https://doi.org/10.5281/zenodo.25626392)
- **Keyed Values, third external test (JavaScript)**: a pre-registered scan of the 5,000 most used npm packages for memoizers whose cache key leaves out an input. 8 packages (0.16 percent) declare one of 11 listed memoizers, 22 call sites were found, none qualified for a test, 0 findings; the pre-set usability bar was not met, and several written expectations were missed and are reported as misses. It tests the rule, not the Python library. Plan and scripts committed before the run. https://doi.org/10.5281/zenodo.25623757
- **Keyed Values, fourth external test (Flask projects)**: a pre-registered scan of 83 repositories from a pinned public list of Flask software. 74 were cloned, 4 contain real cache call sites (7 in total), none leaves an argument out of its cache key, so 0 projects qualified against a bar of 4 and the tool was never applied: no findings, and four of six written expectations were missed and are reported. A pre-set rule also stopped a planned Flask-views release (1 project, 3 needed). The list is curated and extension-heavy, so nothing is claimed about Flask projects in general. Plan and scripts committed before the run. https://doi.org/10.5281/zenodo.25629338
- **Keyed Values real-world corpus**: a pre-registered scan of the GitHub Advisory Database found 52 fixed public bugs of this type from 39 packages. Labels are mine and Claude's, not independently checked; 185 advisories were excluded on titles alone, so the count is a floor. https://doi.org/10.5281/zenodo.25568028
- **Keyed Values, fourth bug set**: 15 in-scope bugs drawn by a seeded shuffle from the corpus above, with rules and cases committed before scoring. 15/15 caught, 1 false alarm on the fixed versions; the simple pattern rules caught 4 or fewer. These are Python models of the bugs written by me and Claude, so the result overstates what a run on the real libraries would give. https://github.com/KeerthikumarSampathkumar/keyed-values/blob/main/evaluation/real-bugs/RESULTS_v04.md (archived: https://doi.org/10.5281/zenodo.25594265)
- **Signature-coverage witness test**: a frozen plan, then a case-supply check. A web-search attempt found at most 4 cases; a systematic scan of the advisory database found 23 distinct cases (12 outside the well-studied XML-signature-wrapping family), so the pre-set stop rule was not triggered. Stage C (building the checker) has not started and waits for an independent reviewer. https://doi.org/10.5281/zenodo.25567602 (repo: https://github.com/KeerthikumarSampathkumar/sigcover-plan)

## How I try to work

- Plans, rules and pass bars are written and hashed before results are looked at.
- Negative and weak results are published (for example: 0 confirmed findings in an external test of 40 packages; a failed search method that a better method replaced).
- Nothing is sent to a project's maintainers without a reproduction that does not use my tool.
- Limits are stated on each record: one researcher plus one AI, no independent re-score yet, narrow targets.

## Looking for

An independent reviewer for the witness-testing re-score (10 cases, about 15 minutes each). See the review repository above.
