Welcome to the HMC CS181 U materials wiki!

# Lecture Slides

- [Lecture 01: Introduction and course preview](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/lecture-slides/lecture-01-intro-welcome-preview.pdf)

- [Lecture 02: Boolean Logic](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/lecture-slides/lecture-02.pdf)

- [Lecture 03: DPLL](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/lecture-slides/Lecture-03.pdf)

- [Lecture 04: Shannon Expansions, DPLL, BDDs](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/lecture-slides/lecture-04.pdf)

- [Lecture 05: Operations on BDDs](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/lecture-slides/lecture-05.pdf)

- [Lecture 06: Transition Systems, Mutual Exclusion](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/lecture-slides/lecture-06.pdf)

- [Lecture 07: Transition Systems, Linear Temporal Logic](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/lecture-slides/lecture-07.pdf)

- [Lecture 08: NuSMV](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/lecture-slides/lecture-08.pdf)

- [Lecture 09: Computation Tree Logic](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/lecture-slides/lecture-09.pdf)

- [Lecture 10: LTL vs CTL](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/lecture-slides/lecture-10.pdf)

- [Lecture 11: Modeling a Stack](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/lecture-slides/lecture-11.pdf)

- [Lecture 12: CTL Model Checking](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/lecture-slides/lecture-12.pdf)

- [Lecture 13: LTL Model Checking](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/lecture-slides/lecture-13.pdf)

- [Lecture 14: Symbolic Model Checking](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/lecture-slides/lecture-14.pdf)

- [Lecture 15: Symbolic Model Checking with Z3](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/lecture-slides/Lecture-15.pdf)


# Assignments

- [Homework-00](Homework-00)
- [Homework-01](Homework-01)
- [Homework-02](Homework-02)
- [Homework-03](Homework-03)
- [Homework-04](Homework-04)

# Post-COVID Shutdown Stuff

## Symbolic model checking

- [Lecture 15: Symbolic Model Checking with Z3](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/lecture-slides/Lecture-15.pdf)

- [Video Lecture](https://www.cs.hmc.edu/~bang/181/)

- [The example source code](https://www.cs.hmc.edu/~bang/181/symbolic-model-checking-example.py)

- [A sample problem](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/hw-pdf/symbolic-mc-z3.pdf) and the [LaTeX source](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/hw-pdf/symbolic-mc-z3.tex)

### Symbolic model checking bonus reading

- [A great overview paper on symbolic model checking.](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/hw-pdf/symbolicmodelcheckingclarkberezin.pdf)

- The original tech report on the [Model Checking of the Space Shuttle Guidance System!](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/hw-pdf/FiniteStateAnalysisofSpaceShuttle.pdf) and the corresponding [smv file for the shuttle guidance system](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/hw-pdf/shuttle-guidance.smv)

- Pretty much the original paper on scalable model checking. [Model Checking: 10^20 states and beyond](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/hw-pdf/symbolic-model-checking-10-to-the-20-states-and-beyond.pdf)

This was going to be the assignment for this reading:

At this point in the course, you have familiarity with modeling reactive systems with transition diagrams, specifying properties using temporal logic, the CTL and LTL model checking algorithms, and, most recently, symbolic model checking and binary decision diagrams. With this background in mind, read the paper _Model Checking: Historical Perspective and Example_, by Ed Clarke and Sergey Berezin.

(While not required, if you are interested to look at the original SMV specification referred to in the paper, it is provided. In addition, the original NASA technical report detailing an earlier analysis of the Space Shuttle guidance system is also provided.

Write a response to this paper that summarizes what you think are the most important points and include your own thoughts or questions. I am expecting approximately 250 words and not more than 500 words. 

## Modeling a Queue

Here is an assignment on modeling a Queue using temporal logic.

- [Modeling a queue](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/hw-pdf/queue.pdf)

- [Modeling a queue LaTeX source](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/hw-pdf/queue.tex)

## LTL Model Checking Problems

- [LTL Automaton Product Example](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/hw-pdf/ba.pdf)

- [LTL Model Checking Problems](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/hw-pdf/ltl-ba-problem.pdf)

- [LTL Model Checking LaTeX source](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/hw-pdf/ltl-ba-problem.tex)


## Model Checking Reading

- A very good chapter of [Huth and Ryan's Logic in Computer Science](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/hw-pdf/logic-and-cs-ch-03.pdf). The rest of the book is great too, and covers other logics, BDDs, other modal logics, and more. 

## Symbolic Execution and DPLL 

The next topic of the course was to be Symbolic Execution, and I was planning to have us all implement a small symbolic execution tool using Z3 to automatically generate tests for programs. Symbolic execution is closely related to DPLL, and also relies heavily on automated theorem proves and satisfiability checking.

This is a great video that covers the basics of symbolic execution, but also covers how the DPLL algorithm that we learned earlier in the semester can be lifted up to handle more complex formulas over not just booleans, but integers, arrays, strings, and so on.

- [MIT Lecture on Symbolic Execution and intro to DPLL](https://www.youtube.com/watch?v=yRVZPvHYHzw)

- A sample problem on [symbolic execution](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/hw-pdf/symbex.pdf) and the [LaTeX source](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/hw-pdf/symbex.tex)


### Additional Lectures on Symbolic Execution

- [Symbolic Execution Part 1](https://www.youtube.com/watch?v=FlzroEd4pnw)

- [Symbolic Execution Part 2](https://www.youtube.com/watch?v=k6GbaJq-aFo)

- [Symbolic Execution Part 3](https://www.youtube.com/watch?v=8p8SpTeXsvY)

- [Symbolic Execution Part 4](https://www.youtube.com/watch?v=T46n8rQapm8)


## Some random problems

Here are a few more problems, that might have shown up in an exam perhaps, or as HW, that you can take a look at.

- [Various Problems](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/hw-pdf/problems.pdf)

- [LaTeX source](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/hw-pdf/problems.tex)


## Reasoning about Knowledge using Modal Logic

This is something that I would love to cover in this class. It was a topic that I was going to throw in if we had time, or offer it as a possible final presentation option. 

Basically, instead of thinking about a transition in a transition system as leading to another "state", you can think of transitions as connecting "parallel worlds" that represent possible ways that things might actually be in the current world. Rather than thinking about temporality (time), we think about necessity and possibility, but using very similar reasoning to that of model checking. Roughly, instead of temporal logic, we use modal logic. 

Some of the funnest parts have to do with agents reasoning about what other agents know. This book has a logic for formalizing statements like 
["the don't know that we know they know!"](https://www.youtube.com/watch?v=wFmTEKnn64s)


Here are some chapters. The whole book is [available online from the Honnold Mudd Library](https://ccl.on.worldcat.org/oclc/63119524).

- [Chapter 0: Cover and TOC](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/hw-pdf/ch-00-front-matter.pdf) 

- [Chapter 1: Introduction](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/hw-pdf/ch-01-intro.pdf) 

- [Chapter 2: Model of Knowledge](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/hw-pdf/ch-02-model-knowledge.pdf) 

- [Chapter 3: Completeness and more](https://github.com/HMC-CS-181-Applied-Logic/materials/blob/master/hw-pdf/ch-03-meta-results.pdf) 
