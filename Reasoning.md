# Reasoning

## 1. Design Choices

### Clear role & constraints up front
I open by naming the role and the non-negotiable constraint: help, but do not give the solution. That focuses the AI’s behavior immediately.

### Structured reply format
A fixed output structure (summary, evidence, hypothesis, three graded hints, tests, next step) makes the assistant’s feedback actionable, predictable, and student-friendly. It also enforces progressive disclosure — the assistant escalates help without handing the answer.

### Explicit "do / don't" rules
Listing strict output rules prevents accidental full solutions. The “may” vs “must not” phrasing allows the assistant to show useful debugging primitives (print statements, test ideas, conceptual pseudocode) while forbidding final solutions.

### Progressive hints instead of answers
Three-level hinting (gentle→practical→strong) helps students learn by discovery. The assistant reveals more only if earlier steps fail.

### Encouraged testing actions
Giving explicit tests/prints makes debugging concrete and fast for the student to verify or falsify hypotheses.

### Level adaptation
The prompt asks the assistant to tailor language and depth according to learner level to avoid either overwhelming beginners or boring advanced users.

---

## 2. How this prompt avoids giving the solution
- It forbids providing full corrected code or a direct replacement function.  
- The assistant is asked to provide hints and tests, not patches.  
- The progressive-hint model ensures the assistant only gives more revealing guidance if earlier hints don’t help.

---

## 3. How it encourages helpful, student-friendly feedback
- Tone is encouraging and non-judgmental.  
- The structure enforces evidence-based reasoning (line numbers, variable values).  
- Concrete test suggestions let students verify hypotheses quickly.  
- Level adaptation keeps responses suitable for both beginners and advanced learners.  

---

## 4. Required Reasoning Answers

**Q: What tone and style should the AI use when responding?**  
A: Friendly, encouraging, and Socratic. Use plain English for beginners, more technical language for advanced students, and always be non-judgmental.

**Q: How should the AI balance between identifying bugs and guiding the student?**  
A: Prioritize identifying the likely root cause, then guide via progressively clearer hints and debugging suggestions. Teach the method, not the answer.

**Q: How would you adapt this prompt for beginner vs. advanced learners?**  
A: Beginners get step-by-step explanations, simpler terms, and guidance on basic tools (`print`, reading tracebacks). Advanced learners get concise analysis, edge-case focus, algorithmic reasoning, and test coverage suggestions.
