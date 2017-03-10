**RelTextRank** is a flexible Java pipeline for converting pairs of raw texts into structured representations and enriching them with semantic information about the relations between the two pieces of text (e.g., lexical exact match). 
The pipeline takes a pair of texts as input and produces their structural representations with the relational markup. 
For example, the proposed pipeline can represent an input question and answer sentence pairs as syntactico-semantic structures, enriching them with relational information,  e.g., links between question class, focus and named entities, and serializes them as training and test files for the tree kernel-based reranking framework. The pipeline generates a number of dependency and shallow chunk-based representations shown to achieve competitive results in previous work. It also enable easy evaluation of the models thanks to cross-validation facilities.

The pipeline is based on the [[Apache UIMA technology|https://uima.apache.org/]], which allows for the creation of highly modular applications and analysis of a large volume of unstructured information.

#Quick start#
To launch the pipeline you need to run one of the System Java classes described in [[System|System-module]]. 


#High-level pipeline description#
The overall schema of the pipeline is presented below
![Pipeline schema](https://github.com/iKernels/RelationalTextRanking/blob/acl2017demo/schema.jpg?raw=true)

A basic unit of input to ***RelTextRank*** is a text *Text<sub>i</sub>*, and a list of **n** texts, **Text<sub>i1</sub>,...,Text<sub>in</sub>**, that should be classified or reranked as relevant or not for **Text<sub>i</sub>**. For example, in the question answering setting **Text<sub>i</sub>** would be a question and **Text<sub>ij</sub>**, **j=1,...,n** would be a list of **n** candidate answer passages.
The output of the system is a file in the [SVMLight-TK](http://disi.unitn.it/moschitti/Tree-Kernel.htm) format containing the relational structures and feature vectors generated from the **<Text<sub>i</sub>, (Text<sub>i1</sub>,...,Text<sub>in</sub>)>** tuples.



When launched, the **RelTextRank** [[System|System-module]] module first initializes the other modules, such as the [[UIMA text analysis pipeline|UIMA-Annotators-available]] responsible for linguistic annotation of input texts, the [[Experiment|Experiment-module]] module responsible for generating the structural representations enriched with the relational labels, and, finally, the **OutputWriter** module which generates the output in the SVMLight-TK format.

At runtime, when presented with a **< Text<sub>i</sub>, (Text<sub>i1</sub>,...,Text<sub>in</sub>) >** tuple, ***RelTextRank*** generates **(Text<sub>i</sub>,Text<sub>ij</sub>)** pairs, and performs the following steps for each pair.

###Step 1. Linguistic annotation.###
 First, we perform linguistic analysis of the input texts using the [[UIMA pipeline|UIMA-Annotators-Available]]. This subsystem runs a pipeline of UIMA Analysis Engines (AEs), which wrap linguistic annotators, e.g. Sentence Splitters, Tokenizers, Syntactic parsers, thus converting input text pairs  **(Text<sub>i</sub>,Text<sub>ij</sub>)** into UIMA Common Analysis Structures or CASes,  **(CAS<sub>i</sub>,CAS<sub>ij</sub>)**. CASes contain the original texts and all the linguistic annotations produced by the AEs. AEs produce linguistic annotations defined by a UIMA Type System. In addition, there is an option to persist the produced CASes, and not to rerun the annotators when re-processing a specific document. 




###Step 2. Generation of structural representations and feature vectors.###
The [[Experiment|Experiment-module]] module is the core architectural component of the system which generates the relational structures from **(CAS_<sub>i</sub>,CAS<sub>ij</sub>)**, **RelStruct<sub>i</sub>** and **RelStruct<sub>ij</sub>** and the feature vector representation for the input text pair, **FV<sub>i,ij</sub>**. 
Here, the **Projector** module generates **(RelStruct<sub>i</sub>, RelStruct<sub>ij</sub>)** and the [[VectorFeatureExtractor|VectorFeatureExtractor]] module generates  **FV<sub>i,ij</sub>**.

See [[Experiment|Experiment-module]] for the list of Experiment modules and the descriptions of the representations they generate.

See [[VectorFeatureExtractor|VectorFeatureExtractor]] for the list of feature extractors that can be used for **FV<sub>i,ij</sub>** generation.



###Step 3. Generation of the output files.###
 Once, all the pairs generated from the **< Text<sub>i</sub>, (Text<sub>i1</sub>,...,Text<sub>in</sub>) >** tuple have been processed, the **OutputWriter** module writes them into training/test files. 
Output strategies with examples are described in [[System|System-module]]


##References##
The proposed system was used as a component in a number of research works, including:

* K. Tymoshenko, D. Bonadiman, and A. Moschitti. 2016a. [Convolutional Neural Networks vs. Convolution Kernels:
Feature Engineering for Answer Sentence Reranking.](https://pdfs.semanticscholar.org/25ac/694fa23f733679496a139e9168472e267865.pdf) In Proceedings of NAACL-HLT. ACL.
* K. Tymoshenko, D. Bonadiman, and A. Moschitti. 2016b. [Learning to rank non-factoid answers: Comment selection in web forums.](http://dl.acm.org/citation.cfm?id=2983906) In Proceedings of CIKM. ACM, CIKM ’16.
* K. Tymoshenko and A. Moschitti. 2015. [Assessing the impact of syntactic and semantic structures for answer passages reranking.](http://dl.acm.org/citation.cfm?id=2806490) In CIKM. ACM.
