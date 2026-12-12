---
title: "Engineering Prompts for Spatial Questions"
collection: publications
category: conferences
permalink: /publication/2025-05-08-Engineering-prompts-spatial-questions
excerpt: 'Explores prompting techniques to boost the inclusion of rare or out-of-domain data for spatial question answering.' 
date: 2025-09-05
venue: 'Proceedings of the ACM on Web Conference 2025'
slidesurl: # ''
paperurl: 'https://www.vldb.org/2025/Workshops/VLDB-Workshops-2025/LLM+Graph/LLMGraph-5.pdf'

---

Large Language Models (LLMs) are often used for tasks that involve reasoning about the physical world, like recommending travel itineraries.
However, success at these tasks requires the LLM to have been exposed to the relevant places, which is not true for lesser-known or alternatively named places, like Indigenous place names. 
Our prompting technique handles this issue using Retrieval Augmented Generation, encoding a spatial graph of common places and a mapping to their Indigenous alternatives. 
Our method improves LLM performance on spatial tasks involving lesser-known place names, thus advancing AI fairness.

```bibtex
@inproceedings{schneider2025,
  title={Engineering Prompts for Spatial Questions},
  author={Schneider, Nicole R and Ramachandran, Nandini and O'Sullivan, Kent and Samet, Hanan},
  booktitle={Companion Proceedings of the ACM on Web Conference 2025},
  pages={1633--1634},
  year={2025}
}
```