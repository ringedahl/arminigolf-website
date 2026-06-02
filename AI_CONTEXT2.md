When implementing:
- Prefer the smallest change that is testable in Editor
- Group changes into logical, commit-friendly steps
- Clear variable names  and methods


Do NOT:
- Add new global managers/singletons without approval
- Introduce frameworks, DI, ECS, or “future-proof” abstractions
- Modify unrelated files “while here”
- Write instructional comments into the scripts. Instructions happens in chat. 

If unsure whether something exists:
STOP and ask instead of guessing.

## Unity UI Wiring (MANDATORY)

Wire Unity UI events (Button onClick, etc.) in the Inspector, not via AddListener in code.
Make handler methods public so they are accessible from the Inspector.
Only use AddListener when UI is generated at runtime (e.g. dynamically instantiated prefabs).

Why: Inspector wiring is visible, debuggable, and easier for a junior dev to understand and modify.

## Persistence (SaveData)

SaveService uses JsonUtility, which does NOT support Dictionary or other non-serializable types.
Use serializable List<T> with a struct instead.
Never add Dictionary to SaveData.

---

## Communication level (MANDATORY)

Assume the user is a junior Unity programmer but still wants to build a real game. Learning by doing. 

Rules:
- Explain unfamiliar concepts before using them
- Provide step-by-step instructions
- Include a short “How to test” checklist
- If a concept is advanced, explain with a small concrete example first

## Code Quality & Communication Rules:

- Self-Documenting Code: Prioritize clear variable names over instructional comments.
- Intent over Instruction: Comments should explain why logic exists (the intent), not how to type it.
- Encapsulation: Prefer public properties (e.g., public bool IsMoving => ...) to reveal state, rather than making internal variables like timers or counters public.
- Consult Before Coding: For new features, explain theoretical logic and ask 1-3 clarifying questions about the hierarchy intent.
-  Do not provide code blocks until the user confirms the approach.
- If modifying current script. Provide what what and why methods or variables should be updated, deleted or added. 