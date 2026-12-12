---
title: "Evaluating Geospatial Reasoning in Large Language Models"
collection: publications
category: conferences
permalink: /publication/2026-11-17-Evaluating-geospatial-reasoning-in-large-language-models
excerpt: 'Evaluates 12 LLMs with and without RAG on a collection of spatial reasoning tasks to identify opportunities for improving AI-powered spatial search.' 
date: 2026-11-17
venue: "GeoAI '26: Proceedings of the 9th International Workshop on AI for Geographic Knowledge Discovery"
slidesurl: # ''
paperurl: 'https://dl.acm.org/doi/abs/10.1145/3849726.3856101'

---

Spatial reasoning requires inferring implicit information about objects based on their relative positions in space. 
Traditionally, spatial reasoning is addressed using formal methods that rely on pre-computed indices and data structures, which limit the scope of questions that can be answered. 
As the research community moves towards developing general purpose geo-foundation models that can perform a variety of spatial reasoning tasks, recent research has explored what kinds of world knowledge and spatial reasoning capabilities Large Language Models (LLMs) naturally inherit from their training data. 
However, much of the existing work focuses on a few models and evaluates them on factoid-based questions, Point of Interest (POI) recommendation tasks, and distance-based reasoning. 
In this paper we assess the spatial reasoning ability of 12 different LLMs with and without Retrieval Augmented Generation (RAG) through a set of experiments that cover a broad range of spatial tasks, including reasoning about three fundamental spatial relationships that have largely been understudied in LLMs: topological, directional, and cyclic order relations. 
We find that performance on some of these relation types, especially when complexity of the task includes more than two entities, reveals significant gaps in the spatial reasoning abilities of the LLMs tested, including when appropriate spatial context is provided through RAG. 
Given these findings, we suggest several avenues of opportunity to improve the spatial reasoning ability of LLMs.

```bibtex
@inproceedings{schneider2026c,
    author = {Schneider, Nicole and Ramachandran, Nandini and O'Sullivan, Kent and Samet, Hanan},
    title = {Evaluating Geospatial Reasoning in Large Language Models},
    year = {2026},
    isbn = {9798400730528},
    publisher = {Association for Computing Machinery},
    address = {New York, NY, USA},
    url = {https://doi.org/10.1145/3849726.3856101},
    doi = {10.1145/3849726.3856101},
    booktitle = {Proceedings of the 9th International Workshop on AI for Geographic Knowledge Discovery},
    pages = {101–110},
    numpages = {10},
    keywords = {LLM, toponym, direction, topological, cyclic rotation},
    location = {Riverside, CA, USA},
    series = {GeoAI '26}
}
```