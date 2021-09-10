[Personal Knowledge Base Construction from Text-based Lifelogs](https://dl.acm.org/doi/pdf/10.1145/3331184.3331209?casa_token=GicSQZxxSvgAAAAA:P9xrZPO6glc4y9oP7Ns1q3Is-ZjgLxFPzphCZEND5E5oVEKk6T6fA6pLbz6HJmV3mMLLRvadLEaO)
=========

## Contribution summary
- Yen et al. proposed automatic personalized knowledge graph (PKG) creation method using Chinese Twitter data, 
- targeting both explicitly and implicitly mentioned general life events. 
- Each module was confirmed to work for extracting lifelog events, however, the pipelined system achieved the F1 score of 15.63%, suggesting the difficulty of this task.

## Authors
- Anzi Yen (National Taiwan University), Hen Hsen Huang, and Hsinhsi Chen (National Chengchi University)

## Motivation
- Previous work focuses on the detection of major life events such as marriage and graduation.
- However, general life events such as dining and visiting a local place remain to be solved.

## Proposed method
Proposed system has two stages.
- Stage 1: Decide if the tweet contains life events and detect predicates
- Stage 2: Extract subject, object, and time.

<img width="907" alt="Screen Shot 2021-09-03 at 1 56 33 AM" src="https://user-images.githubusercontent.com/29606948/131930482-4148d054-361f-4636-9a7c-ca5ad204fdb0.png">

## Results / Insight
- Evaluation data: Chinese Twitter data with 18 users (8K tweets). 
- F1 score is 15.63% for pipelined system.