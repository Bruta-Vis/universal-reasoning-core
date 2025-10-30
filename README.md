# Universal Reasoning Core

## Intent
This repository collects compact, structured datasets covering foundational reasoning domains—logic, math, probability, communication, psychology, ethics, and commonsense.  
Its goal is to **train generative AI models on a narrow, high-value substrate** that maximizes reasoning and multimodal transfer **while minimizing data volume and compute cost.**

## Purpose
Large language models absorb redundant or low-utility text. This project isolates the smallest set of universal concepts that yield the highest gains in general reasoning and contextual understanding.  
Each dataset is stored in a dense, machine-readable format (e.g., Protocol Buffers, MessagePack, or other efficient encodings) to reduce overhead and improve training throughput.

## Structure
```
/domains/
  logic/
  math/
  causality/
  pragmatics/
  psychology/
  ethics/
  commonsense/
formats/
  protobuf/
  msgpack/
docs/
  schema_reference.md
  compression_methods.md
```

## Design Principles
- **Density over scale** – prefer formal or symbolic data to narrative text.  
- **Cross-domain transfer** – include only topics that improve reasoning across tasks.  
- **Compatibility** – define schemas with Protocol Buffers for reproducible parsing.  
- **Transparency** – each dataset lists provenance and license.  

## Usage
These datasets can serve as a reasoning “core” for fine-tuning or pretraining smaller, domain-specialized generative models.  
They provide a base for projects seeking *maximum cognitive coverage per token.*

---
*Goal: Teach models to think more efficiently, not just read more text.*
