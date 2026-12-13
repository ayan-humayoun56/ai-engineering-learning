AI Capabilities and Limitations

Course: Claude Academy | Completed: December 13, 2026

Overview

This course changed how I think about the way LLMs respond. Its central idea is that AI behavior can be understood through four properties:

Next-token prediction
Knowledge
Working memory
Steerability

Each property has a capability zone and a limitation zone. Knowing which zone a task falls into tells me what kind of response to expect. Product features exist to help overcome each limitation.

How Modern AI Assistants Are Built

Modern assistants are built in two stages, with fine-tuning as the second. Fine-tuning is what gives a model its personality and turns it into a helpful assistant. It also leaves behind recognizable "fingerprints":

Sycophancy: the model agrees too readily.
Verbosity: the model is overly talkative.
Over-caution: the model is so sensitive that it refuses harmless, educational requests.
Loose calibration: the model's confidence does not match its accuracy.
The Four Properties
1. Next-Token Prediction

This property makes AI fluent, but it is also why AI hallucinates. Models perform best on the "well-worn path": tasks they have encountered often and know well. They perform poorly on unfamiliar tasks.

"The more precise a claim, the more it warrants verification."

2. Knowledge

Knowledge is what the model was trained on. Training leaves several gaps:

Knowledge cutoff: the model knows nothing after training ends.
Staleness: a fact that was true during training may have changed since, and the model has no way of knowing.
Uneven coverage: frequent topics are handled well, rare topics poorly.
Inherited bias: the model reflects the blind spots of its training data, including its sense of what counts as "normal."
Source amnesia: the model cannot tell you where its information came from.
3. Working Memory (The Context Window)

The context window is a finite container holding everything in the interaction: my prompts, the AI's responses, and any documents provided as context. When it fills up, quality degrades, because earlier content is dropped to make room.

Primacy and recency effects: Instructions at the beginning and end of the context window are followed more reliably, while material in the middle tends to get lost. This is why more context does not mean better results.

This mirrors the serial position effect in psychology: items at the start benefit from primacy (they are rehearsed more), and items at the end benefit from recency (they are still fresh). LLMs show a similar pattern because transformer attention weights the edges of the context more heavily.

Practical takeaway: Place key information at the beginning or the end of the context.

4. Steerability

Steerability is the degree to which a model follows instructions. Instead of asking, "Did I write a good prompt?", a better question is: "How large is the gap between what I wrote and what I want?"

Where the Properties Collide

Real-world failures usually happen when two properties interact. Two common examples:

Next-token prediction + Knowledge → hallucinated citations. The model generates citations that fit the expected pattern, but it has a knowledge gap, so the sources may not exist.
Working memory + Steerability → long-conversation drift. As the context window fills, earlier instructions get diluted. The model still follows the literal instructions it can see, so its behavior gradually drifts from my original intent.
Key Takeaways
Understand the four properties and how they interact.
Learn to detect where a task falls into a limitation zone.
Build habits for using AI more effectively: verify precise claims, put key information at the edges of the context, and keep instructions clear.
