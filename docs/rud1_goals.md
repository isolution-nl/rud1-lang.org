# Goals and evidence

<small>(v0.5.80k; released: 0.4.0)</small>

What rud1 aims for, and how far each aim is shown. **verified**: a check of the gate (the full set of checks a change has to pass) or a proof in the Lean tree names it; **preliminary**: built in part, or built and not yet checked by the gate; **stated goal**: written down, not built. The evidence is looked up when this page is made, so a renamed check or proof stops the build instead of leaving a stale claim here.

20 goals: 13 verified, 3 preliminary, 4 stated.

| Goal | Mark | Evidence | Note |
|---|---|---|---|
| Numbers are exact by default: whole numbers without a size limit, fractions, surds kept exact | verified | `check_trud1`, `check_run` | the core corpus, a few thousand lines, in both runtimes |
| A result that went wrong is a state that travels with the value; `guard` catches it | verified | `check_run`, `check_exit`, `guard_catches_error` (Rud1/Spec/Violation.lean), `eval_guard_fail` (Rud1/Stop.lean) |  |
| Nothing is dropped silently: an error is never thrown away, a violation never silenced | verified | `check_run`, `dropped_of_stops` (Rud1/Stop.lean), `violation_not_silenced` (Rud1/Spec/Violation.lean) |  |
| What can be caught before a run is a compile error (a name read before its value, a name never read) | verified | `check_run`, `check_trud1` |  |
| Two runtimes, the Lean prototype and trud1 (C++), give the same answers | verified | `check_trud1`, `check_core` | every line of the corpus, or a refusal that says so |
| The step machine the runtimes follow gives what the evaluator gives | verified | `agrees` (Rud1/StepAgree.lean), `sim` (Rud1/StepAgree.lean) |  |
| A result does not depend on how much room (fuel) a run was given | verified | `eval_det` (Rud1/Fuel.lean), `run_det` (Rud1/Fuel.lean) |  |
| One template describes a format for reading and writing; `pack` reads back what it wrote | verified | `check_pack`, `check_unpack`, `check_template` | some hundreds of cases |
| No silent ambiguity: two variants of a template that can read the same text are refused when compiled | verified | `check_template` |  |
| Text as the Unicode Standard has it: a `str` counts grapheme clusters, case mapping is the full one | verified | `check_ucd`, `check_unicode`, `check_case` | the Standard's own test files, version 18 |
| A run changes nothing outside until it is told to (dry by default) | verified | `check_files`, `check_proc` |  |
| Every message has an id and says where | verified | `check_messages` |  |
| Every example in the documents runs, and shows what it gave | verified | `check_docs`, `check_intro`, `check_llms` | about 500 examples; the site is made from a run of each |
| Text bound for HTML is typed, escaped once when rendered | preliminary | `check_html` | the html module's tables are checked against the HTML Standard; sql has no check of its own yet |
| Fast where we can | preliminary | `check_speed` | the cases that once grew too fast are timed; no comparison with other languages yet |
| Release archives for macOS and Linux, signed | preliminary |  | built by tools/release.rud; not part of the gate |
| A type pass: types inferred, today's run-time checks made static | stated goal |  |  |
| A compiler, and more runtimes beside the C++ one | stated goal |  |  |
| For auditors: a value traced through a process and the systems it passes | stated goal |  |  |
| Migration from pari/gp (`pari2rud1.rud`) | stated goal |  | its rules are collected in the pari2rud1 manual |

The checks are the files `scripts/check_*.rud` of the Lean tree; the proofs are under `Rud1/`, built by `lake build Rud1`, which the gate runs first.
