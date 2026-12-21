# Daphne Zeng

**Organizational communication · Employee voice · Human–AI collaboration**

I’m a USC Price graduate with a background in HR and social science research. I’m interested in what happens between the moment an employee speaks up and the moment a manager responds.

## Feeling Heard on AI-Enabled Workplace Platforms

*Research proposal*

> “Could we get two days’ notice before a shift change? I need time to arrange childcare.”

Imagine a meeting summary that keeps the request but drops the reason. If the manager offers a specific next step, will the employee still feel heard?

My proposed experiment compares human notes and AI summaries, each paired with either a general acknowledgment or a concrete next step. I would ask two separate questions. How heard did the employee feel? Would they raise another concern?

### A closer look at the summary

A label tells us who wrote the summary. It tells us very little about what survived the edit. For a follow-up comparison, I keep the AI label fixed and vary whether the reason appears and how the manager replies.

<details>
<summary>Generate the four example conversations in Python</summary>

The messages below are fictional. The script generates study materials and contains no participant data.

```python
from itertools import product

request = "The employee asked for two days’ notice before shift changes"
endings = [".", " to arrange childcare."]
replies = [
    "Thanks for raising this. I’ll give your suggestion some thought.",
    "Thanks for raising this. I’ll check with scheduling and update you on Friday.",
]

for i, (ending, reply) in enumerate(product(endings, replies), start=1):
    print(f"Scenario {i} | AI summary: {request}{ending}")
    print(f"Manager: {reply}\n")
```

Both replies avoid mentioning childcare so the response does not reveal what the summary left out.

</details>

## Methods I use

- **Interviews and surveys** to compare how people describe their experiences with how they answer structured questions.
- **Python and NetworkX** to examine who responds to whom in teams.
- **Stata and GIS** for statistical analysis and mapping, including a USC project on weather stations in Los Angeles.
