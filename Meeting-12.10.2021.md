## 1. Details

* **Date**: 12.10.2021
* **Time**: 10:00-13:00 CEST
* **Location**: ImpactHub Lausanne + Google Meet

### Participants

* Jean-Baptiste
* Abdullah
* Navid
* Nicolo
* Stefano
* Ewan
* Selim
* Oguz


## 2. Discussions

* Review of the labels and our classification approach
* Standard vs Parallel MLP vs hierarchy MLP
  * __Action__: prioritize standard setup, but test others
* Relation to deployment constraints
  * runtime, memory, and latency constraints
  * __Action__: test in a realistic setting with Lambda (delay, concurrent included)
  * __Action__: determine run-time constraints (length of text)
* Optimizing dataset, training procedure? (->Abdullah?)
* Error analysis
  * Per-framework performance (question: merge or split datasets?)
  * __Action__: train with different AFs and use the same test set
* Threshold analysis
  * Biased estimate using train/test split (good for now)
* Evaluation
  * Curation of train/test set: stratified split
  * Respect the ratio of negative samples in the test
  * Training set: use any ratio best for training
  * __Action__: prepare the new evaluation sets
  * __Action__: re-do any prior analysis
* Number-dependent tags
  * Data augmentation by changing the numbers
  * __Action__: change numbers and dates to meta-tags (special token)
  * __Action__: simple NER for numbers and dates
* Processing feedback of online testing env
  * Impact on people -> data-based solution?
  * Measure how much we are better than the first round?
  * National vs international vs local response
    * __Action__: Capacities & Response as a separate tag
    * UX-based solutions? (->JB?)