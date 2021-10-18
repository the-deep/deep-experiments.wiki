Welcome to the deep-experiments wiki!

## Documents

* [Flow chart of classification approaches](https://whimsical.com/deepl-flow-WkBbeVddpVAfB4JKnbPJVh): A high-level overview of different use cases and different solutions we sketched based on text classification techniques.

## Glossary

## Data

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
## Modelling
### 1) General strategies
* Overall, we have two different classification strategies depending on the tags:  
&emsp; i) (multi-label or single-label) classification using deep pretrained transformer: `sectors`, `subpillars_2d`, `subppillars_1d`, `affected_groups`, `demographic_groups`, `specific_needs_groups`, `severity`.  
&emsp; ii) Named Entity Recognition to detect specfic words (location names) in entry: `geolocation`
### 2) Modelling using deep pretrained transformers:

### 3) Modelling for gelocation:

For this task, we do two steps:  
&emsp; i) Detect geolocations using the spacy pretrained model `xx_ent_wiki_sm`. It has tow advantages:  
&emsp; &emsp; - It is multilingual, so it has the advantage of detecting places names in different languages.  
&emsp; &emsp; - The model is small, so it yields predictions in an acceptable time.  
&emsp; ii) post-process predictions: We only keep the locations present in the DEEP database.