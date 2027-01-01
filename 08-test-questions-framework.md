# Test Questions Framework

> Comprehensive framework for testing reasoning capabilities across 10 difficulty levels

This document provides a structured set of 50 test questions ordered by difficulty, designed to validate a reasoning system's capabilities from simple retrieval to complex counterfactual reasoning.

## Overview

The questions are based on the Alice in Wonderland scenario and test various reasoning capabilities:

- **Levels 1-2**: Basic retrieval and counting
- **Levels 3-5**: Spatial, temporal, and action understanding
- **Levels 6-7**: Causal and counterfactual reasoning
- **Levels 8-10**: Planning, multi-step reasoning, and complex scenarios

---

## **Level 1: Simple Retrieval** (Baseline)
*Answer: directly stated in the text*

1. What color are the rabbit's eyes?
2. What was Alice's sister doing?
3. What animal ran past Alice?
4. Who was sitting on the bank?
5. Was there a book mentioned in the story?

---

## **Level 2: Entity Counting & Tracking**
*Answer: requires counting or tracking entities*

6. How many people were on the bank initially?
7. How many females were on the bank?
8. How many entities moved locations?
9. Count the number of animals mentioned.
10. How many objects were stationary throughout the story?

---

## **Level 3: Spatial Reasoning**
*Answer: requires understanding spatial relationships*

11. Was Alice on the bank at the end of the story?
12. Did the rabbit stay in one location?
13. Was the sister ever on the field?
14. Which location had the most entities at any point?
15. Were Alice and her sister ever separated during the story?

---

## **Level 4: Temporal Reasoning**
*Answer: requires understanding sequence of events*

16. What did Alice do before chasing the rabbit?
17. Did Alice leave the bank before or after seeing the rabbit?
18. What was the last action Alice took?
19. In what order did the entities change locations?
20. Was the book on the bank at the moment Alice decided to chase the rabbit?

---

## **Level 5: Action Understanding**
*Answer: requires interpreting what actions mean*

21. Did Alice run at any point?
22. What type of movement did the rabbit perform?
23. Did anyone read anything?
24. Was there any movement between the bank and the rabbit hole?
25. Did the sister take any actions besides reading?

---

## **Level 6: Causal Reasoning**
*Answer: requires understanding cause → effect*

26. Why did Alice decide to follow the rabbit? *(Implication: boredom)*
27. What caused the rabbit to run to the rabbit hole?
28. If the book had pictures, would Alice have followed the rabbit?
29. What would have happened if Alice hadn't seen the rabbit?
30. Why was Alice sitting on the bank initially?

---

## **Level 7: Counterfactual Reasoning**
*Answer: requires "what if" scenarios*

31. What if Alice's sister hadn't been reading? Would Alice still chase the rabbit?
32. What if the rabbit hole was on the bank instead of in the field? Where would Alice be now?
33. What if Alice was afraid of rabbits? What would she have done?
34. If Alice had run away instead of toward the rabbit, where would she be?
35. What if there were two rabbits instead of one?

---

## **Level 8: Planning & Inference**
*Answer: requires backward reasoning*

36. How did Alice get to the field? (Reconstruct the journey)
37. What locations did Alice visit in order?
38. If Alice wanted to return to the bank, what would be the shortest path?
39. How could the sister follow Alice without leaving the bank?
40. What information would Alice need to find her way back?

---

## **Level 9: Multi-step Reasoning**
*Answer: requires combining multiple reasoning types*

41. After Alice chased the rabbit to the hole, describe the state of the bank in one sentence.
42. If you had to find Alice, where would you look first and why?
43. Did any entity end the story in the same location they started? Which ones?
44. What was the most important action in causing the story to unfold?
45. Create a timeline of all location changes.

---

## **Level 10: Complex Counterfactual + Causal**
*Answer: requires deep reasoning*

46. If Alice had focused on the book instead of the rabbit, how would the story change?
47. What chain of events had to happen for Alice to be at the rabbit hole?
48. If the sister had called out to Alice, would the story's ending be different? Why/why not?
49. Reverse the story: if Alice started at the rabbit hole, what would have to happen for her to end up on the bank?
50. What is the most surprising thing that happened, and why?

---

## 🎯 **Recommended Starting Point**

**Start with these 5 questions first:**

```
1. "How many people were on the bank?" → Level 2 (Easy, measurable)
2. "Was Alice on the bank at the end?" → Level 3 (Spatial, clear yes/no)
3. "What did Alice do before chasing the rabbit?" → Level 4 (Temporal, factual)
4. "Why did Alice decide to follow the rabbit?" → Level 6 (Causal, requires inference)
5. "If Alice had been reading instead, would she chase the rabbit?" → Level 7 (Counterfactual)
```

**Success metric:** 80%+ accuracy on all 5 questions = move to next batch

---

## 📊 How to Use This List

### **Phase 1 (Weeks 1-2):** Questions 1-10
- Build your baseline system
- Ensure it handles simple cases

### **Phase 2 (Weeks 3-4):** Questions 11-25
- Expand spatial and temporal reasoning
- Add more complex state tracking

### **Phase 3 (Weeks 5-6):** Questions 26-40
- Implement causal reasoning
- Test counterfactual logic

### **Phase 4 (Week 7+):** Questions 41-50
- Multi-step reasoning
- Deep understanding

---

## 💡 Pro Tips

1. **For each question, create 3-5 variants** with different names/objects:
   - Original: Alice, rabbit, sister, bank, field
   - Variant 1: John, fox, friend, forest, clearing
   - Variant 2: Maya, bird, colleague, office, rooftop

2. **Track which questions fail** — they'll show you what components need work

3. **Start with 10 examples per question**, not 1 — variations matter

4. **Use this format for ground truth:**
   ```
   Q: "How many people were on the bank?"
   Expected: 2 (Alice + sister)
   Reasoning: Both started on bank, neither left during the initial scene
   ```

---

## Related Documents

- See [tests-logic-questions.md](tests-logic-questions.md) for additional logic puzzles
- See [tests-hallucination-examples.md](tests-hallucination-examples.md) for examples of common AI failures
- See [05-reasoning-capability-framework.md](05-reasoning-capability-framework.md) for the theoretical framework behind these levels

