Welcome to the deep-experiments wiki!

## Documents

* [Flow chart of classification approaches](https://whimsical.com/deepl-flow-WkBbeVddpVAfB4JKnbPJVh): A high-level overview of different use cases and different solutions we sketched based on text classification techniques.

## Glossary

### Data

* `Entry`: A text excerpt associated with some tags from analysis frameworks in the DEEP system.

* `Sector`: 

* `1D Tag`: 

* `2D Tag`: 

* `Secondary Tags`: 

### Tasks

* `On-entry` classification: Text classification over a (highlighted) text excerpt or an entry. 

* `Off-entry` classification: Text classification over a document without any supervised text localization information. A prominent example is `sentence-based` classification, where the document is tokenized w.r.t. sentences for the classification task.

* `Entry extraction`: Identification of the locations of entries within the document.

* On-to-off-entry `threshold calibration`: Finding working thresholds for *off-entry prediction* of a classifier trained on *on-entry dataset*. 

### Models

* `Gandalf` (binary filter):  A sentence-based filter network discarding sentences that do not contain any relevant information for entry formation.