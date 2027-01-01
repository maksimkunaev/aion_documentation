# Experiment: can an LLM build a spatial world model?

## Goal
Test whether an LLM can build an **internal spatial model of the world** (a 2D map with objects) **end to end**, from a text description alone, with no hand-written parsing.

## Ways to build a world model

### By completeness

1. **Incomplete model** (how LLMs work now)
   - Knows only what the **text states explicitly**
   - **Assumes** the rest from language patterns
   - Example: "Alice was sitting on the bank next to her sister" → we know only about Alice and her sister

2. **Complete model** (physical simulation)
   - Every object has **exact coordinates, shape and properties**
   - Relations between **any** objects on the map can be found
   - Problem: for the real world, **the full data will never exist**

3. **Hybrid model** (how a person works)
   - Does not keep every object in memory
   - Can **build a local map** of 2–3 objects when needed
   - Problem: **where does the data come from**, and **how is it trained**?

### By level of abstraction

1. **Low level** (physical): track all coordinates
2. **High level** (language): semantic facts only
3. **Intermediate** (hybrid): a simplified symbolic model with coordinates

## Experiments

### Experiment 1: parsing into structured data
**Approach:** text → entities, properties, relations, actions → [State1, State2, State3]

**Result: failed**
- Parsing the world into structured data is **too complex**
- Far from every sentence can be parsed
- There is no good training data

### Experiment 2: text → 2D grid
**Approach:** entities, properties, relations, actions → LLM → 2D spatial grid → absolute coordinates

**Setup:**
- 3 objects (Alice, Rabbit, House)
- 10x10 grid
- Letters in place of empty cells (A, R, H)

**Result: partial success**
- The model **learned to generate all the points**
- But it found a **shortcut** (it overfitted to a pattern)

### Experiment 3: text → coordinates directly
**Approach:** entities, properties, relations, actions → LLM → list of objects with absolute coordinates

**Results:**
- Training: Llama-3.2-1B, LoRA, 3 epochs, 1,000 examples
- **But the predictions are poor:**
  - For "A above B", **only 6 of 10 were correct**
  - The other 4 of 10 put A **below** B (the opposite)

## Analysis

### Problems with the approach

1. **LLMs handle numbers poorly**
   - Coordinates are numbers, and an LLM is not built for exact maths
   - Intermediate representations are needed

2. **An incomplete picture of the world**
   - Text holds only part of the information
   - The LLM has to fill in the missing details
   - Result: **inaccurate predictions**

3. **Scaling**
   - Every object and action has to be written by hand
   - Not suitable for real tasks

4. **Shortcuts**
   - The model finds ways to "cheat" the loss down
   - It does not build a real spatial model

### Why it does not work

1. **Not enough good data**
   - There are no large "text → spatial map" datasets
   - Creating such data by hand does not scale

2. **Architecture limits**
   - Transformers are not designed for spatial thinking
   - Specialised architectures are needed

3. **A basic mismatch**
   - Language is **linear**, space is **2D/3D**
   - Translating between the two is hard

## Conclusions

### Status: the approach does not work

Training an LLM to build spatial models from text **failed**, for these reasons:

1. **Prediction quality is too low** (6 of 10 correct)
2. **The model does not understand spatial relations**; it memorises patterns
3. **There is no path to scale** without very large amounts of good data

### Alternatives to try

1. **Video generation models**
   - Video generation already contains spatial logic
   - Spatial representations could be extracted from it

2. **Physical simulations**
   - Use physics engines (Unity, Unreal)
   - Train on simulated data

3. **Object tracking**
   - Computer vision to track objects
   - Build trajectories and maps

4. **Analysis of simulations over time**
   - Analyse how the state of the world changes
   - Predict future states

5. **Multimodal approaches**
   - Combine text, images and video
   - Train on several modalities at once

## Summary

**Building a spatial world model with an LLM alone does not look viable at the moment.** Alternatives based on other modalities and specialised architectures need to be explored.

---

*Run on Llama-3.2-1B with LoRA fine-tuning. Dataset: 1,000 examples, 3 epochs.*
