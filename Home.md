Welcome to the mean-mythic-ferrets wiki!

This site is a transfer and re-factoring of the initial Mean Mythic Ferrets project at [Google Code](https://code.google.com/p/mean-mythic-ferrets/)

### Mean Mythic Ferrets

A semantic frame network approach to curriculum representation and adaptive tutoring.

First of all, Mean Mythic Ferrets (MMF) provides a formal means for designing, managing, comparing and sharing curricula using semantic frames. The curricular knowledge is represented using a knowledge representation, reasoning and acting software system.

This _intelligent curriculum_ is allied to a novel frame-based approach to pedagogy which provides the basis for the construction of a cognitive agent capable of adapting teaching strategy according to the knowledge base of the learner.

The [FrameNet](https://framenet.icsi.berkeley.edu/fndrupal/home) project has created an English-language semantic frame network of approximately 1160 frames, information structures that describe concepts, events, processes, states of affairs and artifacts.

It provides an important tool for many tasks in linguistics and artificial intelligence.

This project uses FrameNet to model a semantic frame network representing an academic curriculum in terms of intended learning outcomes .

Furthermore, a semantic frame network is then expressed as a knowledge base using [Concurrent SNePS](https://github.com/SNePS/CSNePS) (CSNePS)---a knowledge representation, reasoning and acting software application. This allows a range of query and inference procedures to be carried out on the curricular knowledge base. 

The main deliverable of MMF is a teaching and learning application that can act as a curriculum modelling tool, an intelligent tutor or an adaptive learning system. The application is modelled as a cognitive agent capable of reasoning and acting using an implementation of the SNePS Modular Grounded Layered Architecture with Integrated Reasoning (MGLAIR) architecture. 

A sample application is provided based on the GCE A Level chemistry curriculum.

The project is written in Clojure, the language of CSNePS.
