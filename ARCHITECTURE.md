# Architecture Principles (Docs-Only Public Template)

This public repo does **not** include runnable code. Instead, it outlines principles:  

- Guardrails must be enforced in both **system prompts** and **middleware code**.  
- Course data (syllabi, rubrics, readings) should **never** be stored in Git. Use pre-signed URLs for uploads.  
- Logging should redact PII and avoid long-term storage.  
- Separation of concerns:  
  - Public repo → documents philosophy and structure  
  - Private repo → implements code and syllabus integration  
