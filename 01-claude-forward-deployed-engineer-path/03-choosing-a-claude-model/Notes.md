# Choosing a Claude Model for Work
 
**Track:** Claude Forward Deployed Engineer (FDE) Path | **Item:** 3 of the path (tutorial)
**Provider:** Claude Academy | **Source:** [Choosing a Claude model for work](https://academy.claude.com/tutorials/choosing-a-claude-model-for-work)
**Completed:** 14/12/26
 
---
 
## The Big Idea
 
> **Choosing a model is choosing how much capability you have to work with. Matching the model and the effort to the task is a skill.**
 
The tutorial gives a simple method: start at the default, then adjust one setting at a time, based on what you notice in the result.
 
---
 
## 1. The Four Claude Models
 
| Model | Best for |
|---|---|
| **Fable** | The toughest challenges: ambitious work with unclear goals and no clear correct output |
| **Opus** | The everyday go-to for complex coding and knowledge work. Anthropic recommends starting here, at the default effort |
| **Sonnet** | Efficient for simpler tasks such as making presentations, creating documents and summarizing |
| **Haiku** | The fastest, for quick answers |
 
A more capable model handles ambiguity better, and does better on long tasks where one wrong step affects everything after it. A less capable model answers faster and does its best work on specific, bounded tasks.
 
---
 
## 2. Two Settings You Can Adjust
 
| Setting | What it controls |
|---|---|
| **Model** | The level of capability: the knowledge, reasoning and judgment Claude brings to the task |
| **Effort** | How hard the model works. Higher effort means Claude thinks longer, makes more tool calls and checks more of its work. Lower effort means a quicker, more direct pass |
 
---
 
## 3. How to Adjust
 
Start at the default and see what comes back. If the result is not right, first check that the prompt and files gave Claude what it needed. Then **change one setting at a time, starting with effort**, so I can tell what made the difference.
 
```mermaid
flowchart TD
    S["Start with Opus at default effort"] --> R{"Is the result right?"}
    R -- "Yes" --> K["Keep going"]
    R -- "No, it misses the mark" --> E["Raise effort"]
    E --> R2{"Better?"}
    R2 -- "Yes" --> K
    R2 -- "No" --> M["Switch to a more capable model"]
    R -- "Getting more than I need" --> L["Lower effort"]
    L --> R3{"Fixed?"}
    R3 -- "Yes" --> K
    R3 -- "No" --> D["Try a less capable model and compare results"]
```
 
### When the result misses the mark
 
- **Raise effort** if instructions get missed, or long work wraps up before it is finished.
- **Switch to a larger model** if Claude has all the context, effort is already raised, and the quality is still not enough.
 
### When I am getting more than I need
 
- **Lower effort** if responses become verbose without improving quality, or the scope expands past what I asked for.
- **Try a less capable model** if the quality holds after lowering effort and I still want quicker responses. Compare the results before relying on it.
 
---
 
## 4. Cost: Per Task, Not Per Token
 
A more capable model costs more per token. But the cost that matters is the **cost per task**.
 
- A less capable model on a task with no clear output can take **2 to 5 iterations** to reach the result I want.
- A more capable model can often get there in **2 or fewer**.
 
So a more capable model can cost **less** than a less capable one on long or hard work. This is one of the main trade-offs, and one reason the tutorial recommends starting with Opus.
 
If I want to use less of my usage limit, **lower effort first**. Lowering effort keeps the model's judgment and reasoning intact, while switching to a less capable model changes both cost and capability.
 
---
 
## 5. Test It on My Own Work
 
Anthropic's suggestion is to test it instead of guessing:
 
1. Pick **two tasks**: one bounded, one long and multi-step.
2. Decide what a good result looks like before running anything.
3. Run both tasks on each model with the same prompt and files, at the default effort.
4. Count how many follow-up turns each one needs.
5. Compare the results.
 
If both models get there in about the same number of turns, keep the one I normally use. If one needs fewer turns, use that model for similar work.
 
---
 
## 6. Revisit Over Time
 
Models keep improving. When a new model arrives, I should re-run my go-to tasks across models. A more capable model at lower effort may now give the same results at lower cost, and tasks that hit a ceiling before may now be possible.
 
---
 
## Key Takeaways
 
- Four models: **Fable** (hardest, most ambiguous work), **Opus** (everyday default), **Sonnet** (simpler, bounded tasks), **Haiku** (fastest).
- Start with Opus at the default effort, then adjust.
- Change **one setting at a time, effort first**, so I know what made the difference.
- **Cost per task matters more than cost per token.** A more capable model can cost less overall.
- Test with two tasks, one bounded and one long, and compare turns taken.
- Revisit these choices whenever a new model is released.
 
