Welcome to the deep-experiments wiki!

## Documents

* [Flow chart of classification approaches](https://whimsical.com/deepl-flow-WkBbeVddpVAfB4JKnbPJVh): A high-level overview of different use cases and different solutions we sketched based on text classification techniques.

## Glossary

## Data
### 1) General informations:
* The training data is data collected from tags retrieved from the DEEP platform. Overall, we have ... entries, fetched from .... analysis frameworks.  

* We work with 8 tags overall:  
&emsp; - 3 primary tags: `sectors`, `subpillars_2d`, `subppillars_1d`  
&emsp; - 5 secondary tags: `affected_groups`, `demographic_groups`, `specific_needs_groups`, `severity`, `geolocation`

* We give some short definitions of each tag:  
&emsp; - `sectors`:  
&emsp; - `subpillars_2d`:  
&emsp; - `subppillars_1d`:  
&emsp; - `affected_groups`:  
&emsp; - `demographic_groups`:  
&emsp; - `specific_needs_groups`:  
&emsp; - `severity`:  
&emsp; - `geolocation`: 

* Each tag is treated alone. One model is 
### 2) Words definition used later:
* `tag`: different sections taggers work on: 8 listed above
* `subtag`: all the possible items a tagger can select inside a specific tag

* `positive examples`: entries where taggers chose at least one subtag for a specific tag. **One entry can be considered as a positive example for one tag but not for another one**
* `negative examples`: entries where the tagger did not choose any subtag and that belong to a lead where there is at least one positive tag (leads not tagged at all for a specific tag are not considered to be negative entries). Just like for `positive examples`, **one entry can be considered as a negative example for one tag but not for another one**
## Modelling
### 1) General strategies
* Overall, we have two different classification strategies depending on the tags:  
&emsp; i) (multi-label or single-label) classification using deep pretrained transformer: `sectors`, `subpillars_2d`, `subppillars_1d`, `affected_groups`, `demographic_groups`, `specific_needs_groups`, `severity`.  
&emsp; ii) Named Entity Recognition to detect specific words (location names) in entry: `geolocation`

### 2) Modelling using deep pretrained transformers:
#### i) Preliminary work:
Before using transformers, we tried to train models using fastext or NER models (for example for `demoraphic_groups`: detecting key words then classifying according to them yielded bad results)
#### ii) Models architecture:
* **Transformer choosing process**: The transformer had to fulfill some criteria:  
&emsp; - <ins>multilingual</ins>: it needs to work for different languages  
&emsp; - <ins>good performance</ins>: in order for it to be useful, the model needs to be performant  
&emsp; - <ins>fast predictions</ins>: the main goal of the modelling is to give live predictions to taggers while they are working on tagging. Speed is critical in this case and the faster the model the better.  
* We chose the transformer `microsoft/xtremedistil-l6-h256-uncased`. Here is the model architecture:
#### iii) Models staging and deployment:

The models are staged in MLflow and stored in Amazon Web Services (AWS). Two flavors were possible to use while staging: the `pytorch flavor` or the `pyfunc flavor`. We kept the pytorch flavor since it allowed us to deploy models using CPU.

### 3) Modelling for gelocation:

For this task, we do two steps:  
&emsp; i) Detect geolocations using the spacy pretrained model `xx_ent_wiki_sm`. It has tow advantages:  
&emsp; &emsp; - It is multilingual, so it has the advantage of detecting places names in different languages.  
&emsp; &emsp; - The model is small, so it yields predictions in an acceptable time.  
&emsp; ii) post-process predictions: We only keep the locations present in the DEEP database.