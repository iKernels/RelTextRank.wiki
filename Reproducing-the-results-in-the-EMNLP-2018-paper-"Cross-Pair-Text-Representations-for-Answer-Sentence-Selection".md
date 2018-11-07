# Install the software
Follow the [instructions](https://github.com/iKernels/RelTextRank) on the main page of the project.

# Download the corpora and convert them to the RelTextRank format.

## WikiQA
Download the WikiQA data from https://www.microsoft.com/en-us/download/details.aspx?id=52419. 
Run the following commands from the root of the RelTextRank distribution.
```bash
export wikiqa_location=<folder to which you unpacked the WikiQa distribution>
mkdir data/wikiQA
python scripts/converters/wikiqa_convert.py ${wikiqa_location}/WikiQA-train.tsv data/wikiQA/WikiQA-train.questions.txt  data/wikiQA/WikiQA-train.tsv.resultset
python scripts/converters/wikiqa_convert.py ${wikiqa_location}/WikiQA-test.tsv data/wikiQA/WikiQA-test.questions.txt  data/wikiQA/WikiQA-test.tsv.resultset
python scripts/converters/wikiqa_convert.py ${wikiqa_location}/WikiQA-dev.tsv data/wikiQA/WikiQA-dev.questions.txt  data/wikiQA/WikiQA-dev.tsv.resultset
```
## TREC13
Download the original version of the corpus from https://code.google.com/archive/p/jacana/, namely: [http://www.cs.jhu.edu/~xuchen/packages/jacana.20141029.tar.bz2](http://www.cs.jhu.edu/~xuchen/packages/jacana.20141029.tar.bz2).

Run:
```bash
export RELTEXTRANK_HOME=<root folder of your RelTextRank distribution>
export BASEFOLDER=<folder which contains the jacana.20141029.tar.bz2 archive>

cd $BASEFOLDER

tar -xvf jacana.20141029.tar.bz2 jacana/tree-edit-data/answerSelectionExperiments/answer/train2393.cleanup.xml.gz jacana/tree-edit-data/answerSelectionExperiments/answer/dev-less-than-40.manual-edit.xml jacana/tree-edit-data/answerSelectionExperiments/answer/test-less-than-40.manual-edit.xml

gunzip jacana/tree-edit-data/answerSelectionExperiments/answer/train2393.cleanup.xml.gz

cd $RELTEXTRANK_HOME
```

The data you need are in the ```${BASEFOLDER}/jacana/tree-edit-data/answerSelectionExperiments/answer``` folder.

Run the conversion script to convert the input data to the format required by the RelationalTextRanking tool.
```
mkdir data/trec13
python scripts/converters/trec13_convert.py ${BASEFOLDER}/jacana/tree-edit-data/answerSelectionExperiments/answer data/trec13
```
## Semeval 2016
At the moment, we do not provide the converter for the Semeval dataset, but you can download the Semeval data from the [official web-site](http://alt.qcri.org/semeval2016/task3/). Please, use the English data for TaskA.

In order to run all the commands below without modifying the predefined configuration files, please write the train/test/dev questions and comments into:
* Questions: data/semeval2016/```MODE```-questions.txt
* Comments: data/semeval2016/```MODE```-candidates.txt

Here, ```MODE``` stands for train, test or dev.

The format should be as follows:
* **```MODE```-questions.txt**:
  * ```QUESTION_ID SPACE QUESTION_TEXT```
  * E.g.: *Q1_R1 massage oil is there any place i can find scented massage oils in qatar?*
* **```MODE```-candidates.txt**:
  * ```QUESTION_ID SPACE CANDIDATE_ID SPACE QUESTION_TEXT SPACE CANDIDATE_RANK SPACE CANDIDATE_SCORE SPACE LABEL SPACE CANDIDATE TEXT```
      * ```CANDIDATE_RANK``` and ```CANDIDATE_SCORE``` are not used by any of the EMNLP-2018 scripts and can be set to any number. Some RelTextRank configurations use the rank and the baseline score of the candidate with respect to the question (e.g. score assigned by the search engine) as a feature and read this column. 
      * ```LABEL``` should be ```true``` if the comment is relevant wrt questions or ```false``` otherwise.
  * E.g.: *Q1_R1 Q1_R1_C1 1 1.0 true Yes. It is right behind Kahrama in the National area.*

# Download the pre-trained embeddings and update the configuration file

We extract embedding based features from three pre-trained embedding models, namely:

(*Note: you need to unpack all the data from their archives after downloading*) 
* Word2Vec pre-trained on Google News: [https://drive.google.com/file/d/0B7XkCwpI5KDYNlNUTTlSS21pQmM/edit?usp=sharing](https://drive.google.com/file/d/0B7XkCwpI5KDYNlNUTTlSS21pQmM/edit?usp=sharing)
* Word2Vec pre-trained on the combination of the Aquaint corpus and Wikipedia: [https://drive.google.com/open?id=0B-yipfgecoSBb1dTcW5MdVhGNkE](https://drive.google.com/open?id=0B-yipfgecoSBb1dTcW5MdVhGNkE)
* GloVe pre-trained on the Common Crawl data: [http://nlp.stanford.edu/data/glove.42B.300d.zip](http://nlp.stanford.edu/data/glove.42B.300d.zip)
  * Convert them to the w2v format:
    ```python -m gensim.scripts.glove2word2vec --input glove.42B.300d.txt --output glove.42B.300d.txt.w2v```

In order to run the EMNLP 2018 experimental scripts, you need to edit the paths to these models in the ```scripts/configs/embeddings.json``` configuration file.

# Run EMNLP-specific preprocessing
Execute the following command:
```bash
export PYTHONPATH=${PYTHONPATH}:scripts/eval
```

Provided that you placed all the corpora into the folders foreseen by the automatic preprocessing script and updated the embeddings configurations file, you only need to run the following commands:

* WikiQA: ```sh scripts/emnlp2018/end_to_end_emnlp2018_corpora_preprocessing.sh wikiqa wikiqa```
* Trec13: ```sh scripts/emnlp2018/end_to_end_emnlp2018_corpora_preprocessing.sh trec13 trec13```
* Semeval-2016: ```sh sh scripts/emnlp2018/end_to_end_emnlp2018_corpora_preprocessing.sh semeval semeval```

All the commands above are computationally heavy and may run for a long time.
They extract all the features needed to run the experiments.

# Run the experiments
Set the ```CORPUS_NAME``` environment variable to your corpus of choice, namely *wikiqa*, *trec13* or *semeval*.

The run the following command tor reproduce the experimental results in the Table 4 of the paper:
```bash 
python scripts/emnlp2018/run_experiments.py -s  scripts/emnlp2018/corpus_configs/${CORPUS_NAME}.json -c ${CORPUS_NAME} -m scripts/emnlp2018/corpus_configs/${CORPUS_NAME}_matrices.json  -k  scripts/emnlp2018/experiment_configs/emnlp2018_table4_kernels.json -o data/results/emnlp2018/${CORPUS_NAME}
```

The script will output the results after it is done. Additionally, you may find the predictions made by the systems in the ```data/results/emnlp2018/${CORPUS_NAME}``` folder. They are aligned line-by-line with the reference files in the RelTextRank format (```data/wikiQA/*.resultset``` for wikiQA, ```data/trec13/*.resultset``` for trec13 ```data/semeval2016/*-candidates.txt``` for Semeval).

You can use either our evaluation scripts on each of them, e.g.:
```bash
python scripts/eval/ev.py --ignore_noanswer --ignore_allanswer data/wikiQA/WikiQA-test.tsv.resultset data/results/emnlp2018/wikiqa/PTK-test.txt 
```
or convert them to use your scorer of choice.