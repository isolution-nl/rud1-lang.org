# Goals

<small>(v0.5.80bd; released: 0.5.80az)</small>

What rud1 wants to be. How far each part is, and how that is shown, stands below, under [Evidence](#evidence); a ○ marks what is to come.

## In short

| Goal | What it means |
|---|---|
| **Pure and proven, or a little less pure and faster** ○ | Two modes. In the pure one every step is proven. The other is generally faster, and it says where it is less strict. You choose, and the program tells which one it ran in. |
| **As little cultural bias as possible** | Nobody's habits are the standard ones. Adding metres to feet is safe, because a foot is exactly 0.3048 m ○. |
| **As much Unicode as possible** | Every script, and characters as readers see them. A family emoji is one character, however many parts it is made of. |
| **As much of the academic world as possible** | Not only mathematics and physics, but also language, history, music, ethics and the crafts. |
| **Exact** | `1/10 + 2/10 == 3/10`. Rounding happens only where you ask for it. |
| **Nothing goes wrong in silence** | A mistake is found before the run where that is possible. Otherwise the result carries what went wrong. |
| **It takes work off your hands** | It should feel safe to develop with, for people and for AI tools alike. |
| **From a one-line script to a whole system** | Scripts first, then server programs, and one day an operating system. |
| **Auditor-friendly** | An auditor can read the source, run it without changing anything, and follow a value from where it came in to where it went out ○. |
| **Quantum-ready** ○ | Encryption that a quantum computer cannot break, and the mathematics to work with one. |
| **Music, down to the instrument** ○ | From exact intervals to the firmware of a pocket synthesizer: read its sound banks, make its tunings, and improve the code that makes the sound. |
| **Calculations that lives depend on** ○ | Safer traffic, and better sums on what to do about climate change. Such a program has to say how sure it is, what it assumed, and in which units it counts: [more below](#calculations-that-lives-depend-on). |
| **A box of building blocks** | Coding should feel like playing with Lego, the kind from before 2000: a few blocks, each fitting every other, and no piece that is good for one model only. |
| **We aim for love** | People should enjoy using it, each in the notation of their own field. |

## As little cultural bias as possible

| Subject | The bias | What rud1 wants |
|---|---|---|
| Measures | one system is "normal" | all systems together, with exact factors: `1_{m} + 1_{ft}` is `1.3048 m` ○ |
| Names of measures | a gallon is a gallon | there is more than one gallon, so you say which: `gal_imp` or `gal_usc` ○ |
| Text | a letter is a byte, or A to Z | every script counts the same way |
| Writing direction | left to right | both, also mixed within one text ○ |
| Sorting | the English order | the order of the language you name ○ |
| Dates | one calendar, one first day of the week | the calendar and the week you name ○ |
| Numbers | a point before the decimals | the notation of the reader, chosen when the number is written out ○ |

One bias stays: the words of the language itself, and its messages, are English.

## As much of the academic world as possible

The branches as in [Branches of science](https://en.wikipedia.org/wiki/Branches_of_science), and beyond.

| Field | What it asks of a language |
|---|---|
| Mathematics, logic | exact numbers, sets, proofs |
| Physics, chemistry | units, uncertainties (`9.81 ± 0.02` ○), the constants of a named year |
| Quantum physics | products whose order counts, exact √2 and *i* ○ |
| Biology, medicine | long sequences, doses with units that can't be mixed up |
| Language | every script, grammars, the reading and writing of old texts |
| History | other calendars, dates that are only partly known ○ |
| Social sciences, law | tables in which "unknown" is something other than zero, and rules with the date from which they hold |
| Philosophy, ethics | reasoning step by step, and seeing how a decision came about |
| Music | exact intervals: twelve pure fifths are not seven octaves, `(3/2)^12 / 2^7` is exactly `1.0136432647705078125`, not 1 |
| Arts, crafts | colours, proportions, sizes with their tolerance |

## Calculations that lives depend on

| What goes wrong today | What rud1 wants | How far |
|---|---|---|
| a number without its unit: in 1999 a Mars probe was lost, as one program counted in pound-force and the other in newton | the unit belongs to the number, and nothing drops it in silence | ○ |
| a result with ten digits, of which two mean something | a margin goes along through the whole calculation, `9.81 ± 0.02` | ○ |
| an assumption that nobody remembers | it stands in the result | ○ |
| rounding that adds up in a long run | exact numbers; rounding only where it is written | is |
| a case nobody thought of | an error before the run where that can be seen, otherwise a result that says what went wrong | in part |
| a result that can't be repeated | the same program and the same data give the same answer | is |
| "the model says so" | an auditor can follow a value back to where it came from | ○ |

A language does not make a road safe or a climate model right. It can take away a number of ways in which they go wrong without anyone seeing it.

## Evidence

How far each goal is shown. **verified**: a check of the gate (the full set of checks a change has to pass) or a proof in the Lean tree names it; **preliminary**: built in part, or built and not yet checked by the gate; **stated goal**: written down, to come. The evidence is looked up when this page is made, so a renamed check or proof stops the build instead of leaving a stale claim here.

25 goals: 13 verified, 3 preliminary, 9 stated.

| Goal | Mark | Evidence | Note |
|---|---|---|---|
| Numbers are exact by default: whole numbers without a size limit, fractions, surds kept exact | verified | `check_trud1`, `check_run` | the core corpus, a few thousand lines, run by the two runtimes, one in Lean and one in C++ |
| A result that went wrong is a state that travels with the value; `guard` catches it | verified | `check_run`, `check_exit`, `guard_catches_error` (Rud1/Spec/Violation.lean), `eval_guard_fail` (Rud1/Stop.lean) |  |
| Nothing is dropped silently: an error is never thrown away, a violation never silenced | verified | `check_run`, `dropped_of_stops` (Rud1/Stop.lean), `violation_not_silenced` (Rud1/Spec/Violation.lean) |  |
| What can be caught before a run is a compile error (a name read before its value, a name never read) | verified | `check_run`, `check_trud1` |  |
| Two runtimes, one in Lean and trud1 in C++, give the same answers | verified | `check_trud1`, `check_core` | every line of the corpus, or a refusal that says so |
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
| Two modes: a pure one in which every step is proven, and one that is generally faster and says where it is less strict | stated goal |  |  |
| As little cultural bias as possible: systems of units together with exact factors, sorting by the language you name, the calendar and the week you name | stated goal |  | that every script counts the same way is verified, above |
| The academic fields served, each in its own notation: from mathematics and physics to language, history, music, ethics and the crafts | stated goal |  |  |
| From a one-line script to server programs, and one day an operating system | stated goal |  | scripts and filters are here today |
| Quantum-ready: encryption that a quantum computer cannot break, and the mathematics to work with one | stated goal |  |  |
| Migration from pari/gp (`pari2rud1.rud`) | stated goal |  | its rules are collected in the pari2rud1 manual |

The checks are the files `scripts/check_*.rud` of the Lean tree; the proofs are under `Rud1/`, built by `lake build Rud1`, which the gate runs first.
