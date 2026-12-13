# April Thomas

I consider myself a mathematician first, but would be best categorized as a general researcher. I believe I can apply the skills I’ve developed in mathematics to many important questions in various fields of science. So far, that’s given me the opportunity to work on problems ranging from techniques in number theory, simplicial complexes, and homotopy theory to more applied work such as classifying and identifying false signals for the FermiLab-Argonne-Kstate Mu2e project.

I am graduating from Kansas State University in the spring of 2027 with B.S. degrees in Pure Mathematics, Applied Mathematics, and General Physics. I also work in the KONCORDANT Lab at K-State. I am currently looking for a position at a research lab and am applying to graduate programs in mathematics.

## Mathematics

I am particularly interested in number theory and the questions that come up in algebra, analysis, and topology. I’ve really enjoyed being able to explore both sides of theory and hand-on work, and my recent work has been much more computational and experimental in nature.

My primary research focus over the past year has been the family of trinomials $z^n + z^k - 1$, where $1 \leq k < n$. Given just $n$ and $k$, can we determine how many roots lie inside and outside the unit circle without computing the roots individually?

In our paper *Interior Roots of Families of Trinomials*, which is currently under review, we obtained a closed-form expression for these counts. This work has led to several additional questions that I have been investigating with Dr. Klinger-Logan.

- If we replace the coefficient of $z^k$ with a parameter $a$, how do the symmetries and the distribution of the roots change as we vary $a$?
- How quickly do the inner and outer radii of the annulus containing the roots approach 1? I have been working on asymptotic expansions for these radii using the Lambert $W$ function.
- What can the curve traced out by the values of $a$ for which a root lies on the unit circle tell us about how the root count changes?

## Experimental physics and quantum computing

During the summers of 2025 and 2026, I worked on the Mu2e experiment under the K-State, Argonne, and Fermilab collaboration. I wrote Python code for signal processing and detector testing. One problem I worked on was how to exclude portions of a signal contaminated by false detections while preserving as much of the usable data as possible. I additionally spent time in the cleanroom testing and assembling detector components.

I worked with Dr. Amit Chakrabarti on the curriculum for K-State’s applied quantum computing course, including developing programming material in Qiskit. As part of this project, I visited NIST and CU Boulder to meet with researchers working in quantum computing and quantum education.

[My Qiskit repository](https://github.com/At11243/qiskit-things) contains eight experiments which include a sample of some of the circuits and concepts that were developed for the computational side of the course. Two that I found particularly interesting were [comparing Bell and GHZ measurements under simulated noise](https://github.com/At11243/qiskit-things/blob/main/bell_ghz_project.py) and [looking at how much the optimization level affects a Grover circuit](https://github.com/At11243/qiskit-things/blob/main/transpilation_metrics.py). In the latter, level 1 actually produced a smaller circuit by operation count than either level 2 or 3 in my Windows run.

## What I’m working on

### Historical maps

If a road runs off the edge of one map, where should it pick back up on the next one? I have been working on a tool for comparing neighboring historical USGS maps. In one test I shifted a copy of a map of Harrisburg by about 65 meters. Nineteen apparent matches suggested a shift in the opposite direction. I would like to see whether a convolutional neural network can improve how the program identifies roads and streams before it tries to match them.

### GTNH Companion

A project I am planning to revisit is a bot I have been developing for GregTech: New Horizons. A surprisingly involved part of teaching it to craft an item is determining whether it can actually use a recipe with the tools, materials, and crafting grid it has available. I have been working on a simulator that lets me test crafting decisions without having to play through each step in real time. Eventually I would like the bot to be able to plan and carry out much longer sequences of tasks alongside a player.



## Teaching and interests

I was a teaching assistant for Linear Algebra and Introduction to Proofs at Baker University. At Baker and K-State, I have tutored students in subjects ranging from introductory algebra and physics through real analysis. One of the things I enjoy about teaching is finding another way to explain a problem when the approach that made sense to me doesn’t quite click for someone else.

I work primarily with Python, Qiskit, Mathematica, and LaTeX. Long term, I would like to pursue a research career in academia, at a national laboratory, or in industry.

