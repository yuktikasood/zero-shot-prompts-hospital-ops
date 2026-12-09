# Zero-shot Prompts for Hospital Operations
**Course:** Prompt Engineering, AI & ML | MBA Healthcare, Chitkara Business School
| Day 1
**Author:** Yuktika Sood
## The idea
A zero-shot prompt gives the AI no examples, so the instructions must be very
clear. I used the R-T-C-F-C pattern: Role, Task, Context, Format, Constraints.
## The five tasks
| Task | Weak score | Strong score |
|---|---|---|
| Explain bed occupancy rate to front-desk staff | 2/5 | 5/5 |
| Summarise a NABH news paragraph | 2/5 | 5/5 |
| Classify a patient complaint | 2/5 | 5/5 |
| Translate a fasting instruction to Hindi or Punjabi | 3/5 | 5/5 |
| Email a TPA about a delayed claim | 2/5 |  5/5 |
## Best prompt (example)
> Role: Act as an experienced hospital operations manager.

Task: Explain the meaning of Bed Occupancy Rate (BOR) to a newly recruited hospital front-desk employee.

Context: The hospital has 300 available inpatient beds. The employee has basic knowledge of hospital operations but is new to healthcare terminology.

Format: Explain in simple English using 5 bullet points. Include the formula, one numerical example and why BOR is important for hospital management.

Constraints: Avoid complex medical terminology. Do not confuse occupied beds with total patient admissions. Clearly explain the difference between available beds and occupied beds.
## What I learned
A weak prompt gives the AI very little direction. A strong prompt tells the AI its role, task, context, expected format and limitations, producing a more relevant and useful response.
## Files
- `prompts.md` - all five strong prompts, ready to reuse
- `Zero_Shot_Prompt_Log.xlsx` - weak vs strong prompt log
## Skills shown
Zero-shot prompting | R-T-C-F-C prompt design | Prompt logging | CLO02
## AI use
Outputs were generated with [ChatGPT or Claude]. Prompts and scores are my own.
