# Guide to the files

This is for a reader who has the paper at hand and wants to find its statements in Lean, or wants to know exactly what they rest on. The [front page](README.md) introduces the model.

## Which file holds what

Every numbered theorem and proposition of the article has one or more formal statements, `Paper.theorem1` to `Paper.theorem427`, in the files whose names begin with `Paper`. Appendix B of the Technical Supplement says which numbers belong to which theorem and to which remark, where a formal statement differs from the printed one, and which remarks and numbers have no formal proof. A number that is missing there belongs to a statement that the article does not use.

The names stand in this order: `Paper` (1 to 48), `PaperMore` (49 to 65), `PaperRest` (66 to 76), `PaperLast` (77 to 81), `PaperRun` (82 to 85), `PaperTrace` (86 to 98), `PaperFree` (99 to 119), `PaperPairs` (120 to 142), `PaperPoints` (143 to 157), `PaperRecords` (158 to 180), `PaperRaw` (181 to 200), `PaperWhere` (201 to 207), `PaperSuccession` (208 to 215), `PaperAfter` (216 to 222), `PaperTwo` (223 to 239), `PaperJoint` (240 to 292), `PaperReturn` (293 to 323), `PaperTraces` (324 to 350), `PaperBorn` (351 to 359), `PaperLoss` (360 to 364), `PaperHalves` (365 to 370), `PaperEvery` (371 to 391), `PaperStatement` (392 to 407) and `PaperOther` (408 to 427). Most of them are second names of theorems that are proved in other files. The names `MainPaper.theorem1` to `MainPaper.theorem37` follow a different numbering.

The proofs themselves are in the other files. All of them are in the folder [Lean](Lean).

**One file can be read by itself.** [Paper50Statement.lean](Lean/Paper50Statement.lean) is the formal statement of eight of the article's main results, with every definition that they need, in about 600 lines with their comments. It proves nothing. The proofs are in the files whose names begin with `Proof`, and `Paper50Proved` puts them together. To know what these eight results say, no other file has to be read.

Good places to start:

| In the article | Files |
|---|---|
| The mark and its two laws, the cycle as the edge of a Möbius strip | `TheMark`, `MinimalPage` |
| The model, records, what can be undone | `MinimalPage`, `MinimalChain`, `MainPaper`, `ThreePoints` |
| The amplitude as a count of records, and why a quarter cycle | `MainForm`, `MainMore`, `WhyTwo` |
| Superposition: what a coherent run leaves | `OwnMoments`, `PaperOwn`, `Copies`, `OneRun` |
| States, measurements and channels, approximated | `SimpleDirect`, `Rounding`, `Accuracy`, `Takes` |
| Operations one after another | `OneInsideTheOther` |
| Four conditions that give the strips | `ProofOfClaim4`, `ProofOneStatement`, `ProofTwoComparisons`, `ProofTwoMoves`, and `Systems`, `Rings`, `Forced`, `Common`, `Model`, `Rivals` |
| Two systems, Bell and CHSH, entanglement | `WhyPairs`, `WhatIsDoneToOne`, `ForEveryNumber`, `MainBell`, `HowTwoComeToShare`, `TheyCan` |
| Born's rule from what happens among the other strips, and back | `TheOtherStrips`, with `OneMoreRound`, `ThreeComparisons` and `SameShare`; in the formal statement, `ProofOfClaim8` |
| How strong this condition is, and that none of its cases can be omitted | `HowStrongItIs`, `WhatIsNeeded` |
| How often belongs to the run, and what must be known of a run | `SameEnd`, `WhatARunMustKeep`, `AStripLeftAlone` |
| Quantities that are not lost | `NotLost`, `MixtureOfAmounts` |
| Born's rule from one symmetry, and back | `BornFromOneSymmetry`, with `LongRun` |
| The same for experiments with three outcomes | `BornFromThreeOutcomes` |
| A fair apparatus | `MinimalMeter`, `Fair`, `EvenReturns`, `FairGivesTheRest` |
| Runs that leave no trace, and the weights | `NoTraces`, with `NothingKeepsTheOrder` and `HowFarOff` |
| One experiment for all runs | `NoTraces` (its last part), `HowFarOff`, `BothNearly`, `NumberAndSeries` |
| What a trace would look like, and the test with a trapped ion | `AFixedLoss`, `PaperLoss`, `PaperHalves` |
| Relative frequencies in the long run | `EveryQuestionInTheLimit`, `AfterARecord`, `InTheLongRun`, `TryAfterTry`, `OneDevice`, `ForEveryNumber`, `TwoWaysOfCounting` |
| Questions, Sorkin's rule | `EveryQuestion`, `ForEveryNumber`, `AnyOtherQuestion`, `WhoAsks`, `WhatAYesLeaves`, `OverlapFromPlaces`, `Asked`, `InPairsToo`, `AtOnce` |
| Time | `MainTime`, `MinimalTime`, `MinimalClock`, `MinimalWatch` |
| Three directions | `MainDirections`, `MinimalSpace`, `MinimalGoes`, `GridOfAnswers` |
| Position and motion | `WhereAndWhichWave` |
| Local references and links | `ALinkOfItsOwn` |
| The model drawn in the marks of Spencer-Brown's *Laws of Form* | `TheMark`, `DrawnFree`, `DrawnWhole` |
| Other forms of the conditions, used in some of the proofs | `PassedThereAndBack`, `WhatIsUndone`, `MirrorOrRound`, `SeriesThereAndBack`, `UnlessAllCancels`, `TakingNote`, `WhatIsDoneElsewhere`, `NothingLostPlainly`, `ThreeStrips`, `FourOrMore`, `FromTheSums`, `TwoToOne` |

`Minimal.lean` imports every other file. When it is built, it goes through all their theorems and stops with an error if one of them rests on an axiom beyond the three that are standard in Lean: `propext`, `Classical.choice` and `Quot.sound`.

The versions are fixed: Lean 4.33.1, and Mathlib at commit `0df444a360eaa60ab8c11dca51a86af692955474`. The file that needs 4.6 GB of memory is `Outside`.

## The words

The files were written before the article, and they use plainer words. This table translates.

| In the files | In the article |
|---|---|
| ring, strip, place | strip: one pair of bits |
| occupant | two strips that can be exchanged |
| output | one bit of a strip |
| turn | step |
| mover | exchange |
| page, book, bill | system, set of records, cost |
| raw | without records |
| run, moment | run, moment |
| what a list comes to (`comesTo`, `amp`) | amplitude |
| score | overlap |
| heap, family, merged runs | superposition, coherent sum |
| mirror | balanced beam splitter |
| `ThereAndBack` | a balanced beam splitter that is passed there and back |
| `NothingLost` | free of loss |
| `ComesBack` | free of loss, judged by the signals (another form) |
| `Trial`, `Asked` | experiment |
| `KeepsTheTable` | the condition on a question of an experiment: *M\*M* = *c*² |
| `EquallyOften` in `BornFromOneSymmetry` | outcomes with which the same is left occur equally often |
| `Born` in `BornFromOneSymmetry` | every relative frequency converges to its weight |
| `noting` | marking |
| `World` in `Often` | a rule for where the system is found, repetition by repetition |
| `OneThing` in `TheOtherStrips` | the condition on the other strips (Definition 7 of the article) |
| `AmongTheOthers`, `Round`, `Room` | its cases (i), (ii), (iii) |
| `AsOften` | the difference of two relative frequencies tends to zero |
| `NoTrace` in `NoTraces` | the runs leave no trace |
| `One`, `SameRun`, `ARound`, `Elsewhere` | conditions (T1), (T2), (T3), (T4) |
| `Apart` in `NoTraces` | condition (S), on two systems |
| `shares` | the squared amplitudes over their sum |
| `Sq` in `ForEveryNumber` | the shares are the squared amplitudes over their sum |
| `partly u` | the shares (S9.4) with the number `v = u` |

## Everything that is put in

A proof in Lean shows that a conclusion follows from its definitions and hypotheses. It does not show that these are true of nature. The article makes no assumption beside its definitions, and what they ask is never hidden: it stands as a hypothesis in the statement of each theorem that needs it. Whoever applies a theorem to a real system assumes that the system is as the definition says.

**The model.** Pairs of bits, a step that has a cycle of four, exchanges of whole pairs, and records. A record is made of a bit with the value 1, and always costs the same. The operations of the model do not undo it. This is a condition of the model, and not a law of nature.

**For Born's rule, the main road.** This is said of where a system is found.

- **What happens among the other strips makes no difference to how often a system is found at this one.** "How often" is the relative frequency in the limit, among the repetitions in which the system is found, and wherever the amplitudes do not all cancel. It has three cases:
  - (i) Something is done **without loss** among the other strips. "Without loss" means that doing it and then undoing it multiplies every amplitude by the same whole number. This is required for systems with at least four strips.
  - (ii) The system goes round its cycle once more at one of the other strips, where it has been. This too is required for at least four strips.
  - (iii) There is one more strip, where the system has not been.
- **The systems that are compared.** Every two strips can be exchanged without a record, and every strip can be stepped by itself. If no strips could be exchanged, the condition would be too weak.

The condition and Born's rule for the strip at which a system is found are equivalent, and the files prove both directions. No weaker condition is sufficient, and none of the three cases can be omitted. The condition is more than the statement that no signal can be sent: that statement also holds if moments are merely counted.

**For Born's rule, a second road:**

- **A symmetry of outcomes.** Outcomes with which the same is left come equally often. "The same is left" means that no later comparison tells them apart. This is said of what has been recorded so far, whatever is asked later. The symmetry and Born's rule are equivalent, and the files prove both directions.
- **An experiment.** Each of its questions can be undone, up to one common factor, until the answer is recorded.
- **A coherent run.** Nothing that takes part in it keeps the order of its moments, or which two bit values were given together. The symmetry speaks of such runs.

**Another form of the first condition,** from which the questions of a system are treated.

- **A run that leaves no trace.** This is said of how often a system is found at each of its strips, for systems with any number of strips, and wherever the amplitudes do not all cancel:
  - (T1) It is counted among the times that the system is found.
  - (T2) It does not change if the strips get other names, or if there are more strips, where the system has not been.
  - (T3) It does not change if a strip where the system has been goes round its cycle once more.
  - (T4) How often the system is found at one strip does not change by what is done without loss among the others.
- **A question.** The system gets some more strips, where it has not been. Something is done without loss to all of them together. Then one looks at which strip the system is, and each strip has its answer. All this is the same for every run. A second system of strips that stands ready at one of its strips asks in this way.

**For both roads.** Two systems together are one system, with a strip for each pair of strips, and all of the above is said of it too.

**A fair apparatus** has the same symmetry in the conditions that settle its outcomes: outcomes with which the same is left are settled by equal parts of them. The files build one in the model.

**Some theorems need more,** and say so in their hypotheses: that the first of two questions is ideal with respect to the second; that the rates of a question satisfy (Q1) to (Q4) and Sorkin's rule and do not all vanish; that the conditions of an apparatus occur equally often in the long run; that repetitions are fresh, so that blocks of them occur as often as the answers of so many systems taken as one.

**These are results,** and nothing has to be put in for them: that the order of the moments is not noticed; that a half-silvered mirror passed there and back is as if it had not been passed; that taking note of where a system is changes nothing; and that what is done to one of two systems is not noticed at the other. They hold for runs that leave no trace.

## Everything that is not shown

- **That nature is such a machine.** This is a mathematical model.
- **Born's rule from the machine alone.** It needs the condition on the other strips, the symmetry of outcomes, or one of the other hypotheses. The rules of the model allow every series of the outcomes that have a weight, and the files prove that too (`Fair`).
- **That the hypotheses hold in nature:** that what happens among the other places makes no difference in a real system, that real outcomes have the symmetry, that a real run leaves no trace, that nothing else can be asked of a real system, or that a real device meets the further hypotheses.
- **Locality, distance, rates, masses and forces.** Which systems interact, and when, is not derived. The links give a gauge group with four elements, and no continuous one.

## How this stands to The-Quantum-Chain

[The-Quantum-Chain](https://github.com/Ethan-Brooke/The-Quantum-Chain) is a longer formal development of the same program. No file here uses it, it uses none of these, and what it says of itself does not change by them.

Some names in the comments come from there: K1 to K5, the closing theorem, and B06 with its nine sentences. They belong to statements of The-Quantum-Chain that are proved again here, of this model, in `MinimalClauses1` to `MinimalClauses5`, `MinimalClosing`, `MinimalFarEnd`, `MinimalFourteen`, `MinimalNine` and `NothingLeftOut`. Of these, the article states K1 to K5, as the properties that are usually required of a representation of quantum theory.
