# A Finite Foundation for Quantum Mechanics from Bits and Records

*The computer-checked proofs behind the paper by Ethan S. Brooke*

Quantum mechanics is one of the best-tested theories we have, and there is still no agreement on why it looks the way it does. Its ingredients usually arrive one at a time: superposition, measurement, entanglement, the order of time. Here they have a common origin, in pairs of bits and in the making of records.

The paper develops this idea into a mathematical model and proposes it as a possible description of nature. The files here give formal versions of all its numbered theorems, with proofs written in Lean 4, a language in which a computer verifies every step.

**These are the files of version 1.2 of the paper.** [Version 2.0](https://doi.org/10.5281/zenodo.25728551) of the paper uses the library [The Quantum Chain, version 2.0](https://github.com/Ethan-Brooke/The-Quantum-Chain). It contains all 211 files of this repository unchanged, and 72 more. There Born's rule follows from one statement about the world, and the condition that is used below is a theorem.

## Explore the paper and its proofs

The [eight-step walkthrough](https://admissibilityphysics.com/quantum-chain/) pairs each experiment with its Lean statement. Read [Paper 50 v1.2](https://doi.org/10.5281/zenodo.25806138) and the [technical supplement](https://doi.org/10.5281/zenodo.25806174) for the full argument. The [archived Lean source](https://doi.org/10.5281/zenodo.25805877) fixes the exact version of the proofs.

The [Prove2Me collection](https://prove2.me/collections/a-finite-foundation-for-quantum-mechanics-from-bits-and-records) groups the proofs by topic. Parts I–VI cite v1.0. The two Appendix B missions cite v1.1. The [mission guide](https://admissibilityphysics.com/quantum-chain/#missions) lists them in reading order. For the one-condition argument for Born’s rule introduced in v1.2, see [Step 7](https://admissibilityphysics.com/quantum-chain/#step-7).

## The mark and the Möbius strip

In 1969 George Spencer-Brown published *Laws of Form*, a short book that builds logic from a single sign, the mark. A mark draws a distinction: something is marked, or it is not. To cross the boundary and cross it again is as if it had never been crossed. Spencer-Brown also considered forms that contain themselves. Some of them have no fixed value and alternate instead, which he associated with time.

Louis Kauffman found the square root of minus one in a cycle of this kind. Write 1 for marked and 0 for unmarked, and take two such bits. At every step they trade places, and one of them flips on the way. After two steps both have been reversed, and after four they are back where they began. Multiplying by the square root of minus one does the same to a number: twice gives its negative, and four times gives the number back. Quantum mechanics is written with this number.

We model the cycle as a Möbius strip, a band whose ends are joined with a half twist. Once around the band leads to the same place on the opposite edge, and twice around leads home.

| Step | The two bits | On the strip |
|---|---|---|
| 0 | 0 0 | start |
| 1 | 1 0 | halfway around |
| 2 | 1 1 | back at the start, on the opposite edge |
| 3 | 0 1 | halfway around again, on the opposite edge |
| 4 | 0 0 | home |

The files prove that the cycle of the two bits is this walk along the edge, and that a band without the twist does not have it ([MinimalPage.lean](Lean/MinimalPage.lean)).

## The model

A system consists of several such strips. Each can take steps along its cycle, and whole strips can change places. One thing is added: a record. Once it is made, the operations of the model do not undo it. This is a condition of the model, and not a law of nature. A record fixes one bit of a strip. It cuts the band, so that the strip has two distinct sides from then on.

That is the whole model. It reproduces the states, measurements and processes of quantum mechanics, for systems with finitely many levels, as closely as desired. Born's rule follows when one condition is added. The model can also be written entirely in Spencer-Brown's marks, as an appendix of the Technical Supplement shows.

## What comes out

- **Superposition.** While nothing is recorded, a system passes through many configurations, and their contributions add or cancel.
- **Measurement** is the making of a record.
- **Time.** The operations of the model do not undo a record, and so records put events in order.
- **Entanglement.** Two systems taken together can be entangled by a single step of one strip.
- **Gauge.** When each place keeps its own reference, comparing them requires links that behave like a small gauge field, the kind of field with which physics describes forces. Here a link has only four possible values, and no law of force is derived.
- **The rest of the formalism.** The steps themselves only flip and rearrange bits. While nothing is recorded, their sums approximate every state, every measurement and every process that quantum theory allows for a system with finitely many levels, as closely as desired.

## Born's rule: why the square

Quantum theory assigns each possible outcome a number, its amplitude, and the outcome occurs in proportion to the square of the amplitude's size. This is Born's rule. It is well confirmed by experiment, and why it should be the square is still debated.

The model alone does not settle this. One condition is added: **what happens among the other places makes no difference to how often a system is found at this one.** The places of a system are its strips. Three things can happen among the others. Something is done there without loss, the system goes once more around its cycle at one of them, or there is one more place, where the system has not been.

The condition does not mention the square. That the system is found at each place as often as the square says is a result, and so is the converse. The condition is therefore exactly as strong as Born's rule for where a system is found. Interference experiments can test it.

An example shows what it says. A system has three places. The third is prepared and then left alone, while the first two go through one of two runs. Both runs end in the same way.

| | Squares at the three places | Third place, by the squares | Third place, by fourth powers |
|---|---|---|---|
| First run | 4, 4, 4 | 1/3 | 1/3 |
| Second run | 8, 0, 4 | 1/3 | 1/5 |

By the squares, the third place is found equally often after both runs. By fourth powers it is not, although nothing was done to it ([AStripLeftAlone.lean](Lean/AStripLeftAlone.lean)).

**A second way to the square** starts from a symmetry: outcomes that leave the same state behind come equally often. The same is said of the faces of a fair die.

Suppose that one outcome has amplitude 2 and another has amplitude 1. The first can be split into four pieces of amplitude 1. It takes four and not two, because a split that can be undone preserves the sum of the squares, which is proved and not assumed. There are now five equal pieces, and by the symmetry each comes equally often. The first outcome therefore comes four times in five, and the second once in five. Twice the amplitude is four times as often.

The argument is close to one given by Wojciech Zurek.

## What is not shown

- **That nature works this way.** This is a mathematical model. Whether nature follows it is an open question.
- **That the condition holds in nature,** or the symmetry of outcomes. Both are put in. The model alone does not give Born's rule, and the files prove that as well.
- **Masses, forces, distances and speeds.** None of these is derived.

The [guide](GUIDE.md) lists everything that is put in and everything that is not shown.

## What is in this repository

There are 211 files, in the folder [Lean](Lean). They cover every numbered theorem of the paper and of its Technical Supplement. Lean accepts a proof only if each step follows from what has already been established. It cannot tell whether the definitions describe the world. That is a matter for experiment.

A good file to begin with is [Paper50Statement.lean](Lean/Paper50Statement.lean). It states eight of the main results, in Lean and in words, with every definition that they need. The eighth is that the condition above gives Born's rule and follows from it. The *Formal Statement of the Main Results*, which is published with the paper, prints it in two columns, the words beside the Lean. The [guide](GUIDE.md) says which file contains what.

## Checking the proofs

1. Install Lean, following the instructions at [lean-lang.org/install](https://lean-lang.org/install/). The version is named in the file `lean-toolchain` and is selected automatically.
2. Download this repository and open a terminal in its folder.
3. Run two commands:

```
lake exe cache get
lake build
```

The first command fetches Mathlib, the shared library of mathematics on which the proofs rest. The second checks every proof. With Mathlib in place, this took 17 minutes on a Linux machine and 46 minutes on a Windows machine, each with two cores. One file needs 4.6 GB of memory.

The output should contain these two statements:

```
4952 theorems, none outside the three standard axioms
Build completed successfully
```

The three axioms are those on which ordinary mathematics in Lean rests. If a proof had a gap, or used any other axiom, the build would stop with an error.

## The paper

*A Finite Foundation for Quantum Mechanics from Bits and Records*, main paper, Technical Supplement and Formal Statement of the Main Results, version 1.2: [doi.org/10.5281/zenodo.25728551](https://doi.org/10.5281/zenodo.25728551)

It is Paper 50 of a longer series, the [Admissibility Physics Framework](https://admissibilityphysics.com). It can be read without the others.

## Authorship

The ideas, the questions and the interpretations are Ethan S. Brooke's. The Lean files and most of the proofs were written by the language models Claude (Anthropic) and Codex (OpenAI) under his direction, in several sessions that checked one another's results.

No outside expert has reviewed the work yet. Corrections and questions are welcome at brooke.ethan@gmail.com.

The files are under the [Apache License 2.0](LICENSE). The paper and its supplement are © 2026 Ethan S. Brooke, under the Creative Commons Attribution 4.0 license (CC BY 4.0).
