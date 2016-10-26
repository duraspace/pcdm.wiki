## Introduction
This model describes a dissertation or thesis object that is comprised of a single file (pdf) and no additional data or components.

## Model Diagram
![](https://docs.google.com/drawings/d/1Gw5KrOjfSsPoerSJZSEu9bP_J9A3Y_-pG2LmRL07HnI/pub?w=644&h=483)

## Submitter: 
Steve Van Tuyl - @vantuyls - Oregon State University

---
title: Single File Dissertations or Theses
author: Steve Van Tuyl
date: 2016-10-26
profile:
    organization: Oregon State University
    project: 
    namespaces:
        
---

# Single File Dissertations and Theses

## Introduction

This model describes a dissertation or thesis object that is comprised of a single file (pdf) and no additional data or components.

**NOTES:**

* Multi-file dissertation and thesis model should be referenced when more appropriate

## Use Cases

* Describing the structure of a dissertation or thesis object that contains only one file

## Model

![](https://docs.google.com/drawings/d/1Gw5KrOjfSsPoerSJZSEu9bP_J9A3Y_-pG2LmRL07HnI/pub?w=644&h=483)


### `ex:Widget < pcdm:Object`

Entailment with `owl:Thing` (from `ex:bogusPredicate`). 

```turtle
ex:Widget a rdfs:Class ; 
    owl:equivalentClass <http://purl.org/NET/raul#Widget> . 
```

| Field            | Predicate                | Recommendation | Expected Value        | Obligation |
| ---------------- | ------------------------ | -------------- | --------------------- | ---------- |
| *bogosity*       | `ex:bogusPredicate`      | MUST           | Literal               | {0,n}      |



### `ex:WidgetCollection < pcdm:Collection`

| Field            | Predicate                | Recommendation | Expected Value | Obligation |
| ---------------- | ------------------------ | -------------- | -------------- | ---------- |
| *part of*        | `pcdm:hasRelatedObject`  | SHOULD NOT     |                | {0,0}      |

## Usage






