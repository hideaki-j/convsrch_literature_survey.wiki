[Coreference Resolution without Span Representations (ACL21)](https://aclanthology.org/2021.acl-short.3/)
===============

## Contribution summary
- Kirstain et al. proposed s2e (start-to-end) coref model, a simple and efficient transformer-based coref model, 
- to mitigate large memory footprint 
- and achieved three times more memory efficiency.

## Authors
Yuval Kirstain, Ori Ram, and Omer Levy (Tel Aviv University)

## Motivation
- The previous method uses span representation to perform coref, which requires O(n<sup>2</sup>d) space and much GPU memory.

## Method
- The proposed method uses only span boundaries (ie, its start and end tokens); here there is no representation for each span (but just for boundaries), leading smaller space.

![Screen Shot 2021-09-02 at 11 12 40 AM](https://user-images.githubusercontent.com/29606948/131829092-0965ed5d-1bb6-4c9c-b70f-96a2eba30517.png)

## Results / Insight
- Three times more (GPU) memory efficient, without deteriorating the performance.

<!--
## 日本語
- Transformerによるシンプルなcorefモデル、s2e（start-to-end）を提案。従来は各spanにrepresentationを割り当てていたが、これにはO(n^2d)のspaceが必要であり、GPUメモリの面で問題。そこで、spanのboundaries（its start and end tokens）のみを使う手法を提案。3倍memory efficientに。
-->