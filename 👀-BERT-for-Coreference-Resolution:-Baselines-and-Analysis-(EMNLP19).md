[BERT for Coreference Resolution: Baselines and Analysis](https://aclanthology.org/D19-1588/)
=========
## Contribution summary
- Joshi et al. proposed BERT-based CR method
- to employ BERT's ability of passage-level understanding
- and achieved SOTA on the GAP (+11.5 F1) and OntoNotes (+3.9 F1) benchmarks

## Authors
Mandar Joshi, Omer Levy, Daniel S. Weld, and Luke Zettlemoyer
(University of Washington, AI2, FAIR)

## Motivation
- BERT's major improvement is passage-level training, which allows it to better model longer sequences
- Can we apply it to CR task?

## Method
- Proposed BERT-based CR method.
- Two ways of extending the c2f-coref, ELMo-based CR model:
  - **The independent variant** uses non-overlapping segments each of which acts as an independent instance for BERT
  - **The overlap variant** splits the document into overlapping segments so as to provide the model with context beyond 512 tokens

## Results / Insight

**Results**
- Achieved SOTA on the GAP (+11.5 F1) and OntoNotes (+3.9 F1) benchmarks
- Room for improvement in modelling document-level context, **conversations**, and mention paraphrasing.

**Insight**
- BERT-large (unlike BERT-base) is remarkably better at distinguishing between related yet distinct entities or concepts (e.g., Repulse Bay and Victoria Harbor). 
- However, both models often struggle to resolve coreferences for cases that require world knowledge (e.g., the developing story and the scandal).