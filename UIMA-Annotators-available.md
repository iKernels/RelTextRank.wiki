Currently all the [[Experiment modules|Experiment-module]] employ the preprocessing pipeline based on [Stanford CoreNLP](http://stanfordnlp.github.io/CoreNLP/index.html) toolkit and [Illinois chunker](https://cogcomp.cs.illinois.edu/page/software_view/Chunker).

Currently, we use a custom type system defined for our pipeline (see ```desc/PipelineTypeSystem.xml``` in the distribution folder), however, in future we plan to use the type systems employed in other publicly available and widely used UIMA pipelines, e.g. [DKPro](https://dkpro.github.io/).

Additionally, we provide two annotators specifically for question answering.

##Question classifier##
Currently the system employs question classifiers trained using SVMLight-TK implementation of the SST-bow kernel (see [Learning Adaptable Patterns for Passage Reranking](https://pdfs.semanticscholar.org/ab6a/6f4f7dff3c24b498b43a55213ed27458cf21.pdf) for details) on the [UIUC question classification dataset](http://cogcomp.cs.illinois.edu/Data/QA/QC/).

We provide two sets of question classifiers:

* ***Coarse-grained question classifiers***. It assigns the following question classes: HUMan, LOCation, DESCription, ENTitY, ABBReviation, NUMber. Its accuracy on the UIUC test data is **87.20%**.

* ***Coarse-grained question classifiers***. It assigns the following question classes, but NUMber is split into QUANTITY, PERCENT, DATE, DURATION. Its accuracy on the UIUC test data is **85.60%**.

##Question focus annotator##
Predicts one word to be question focus.

