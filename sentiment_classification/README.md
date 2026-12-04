# Sentiment Classification

You can use any large language model (LLM) for this task. I use Ollama in the workshop because it also offers older open-source models you can run on a laptop.

## Task

How does the speaker feel about the **wind** in each sentence? Choose `positive`, `negative` or `neutral` for each one before asking a model.

1. I love my new umbrella, but I hate this wind.
2. The drizzle ruined lunch, but the breeze felt wonderful.
3. The wind picked up at noon, and I love this jacket.

## Prompt 1 — Compare models

Choose a small, older model that is inexpensive to run and a recent model you have access to. Send the block below to each model as one message. For the other two sentences, replace only the text after `Sentence:`. Start a fresh chat for each sentence and model. Save each reply exactly as it appears.

```text
Classify the attitude toward the wind as positive, negative, or neutral.
Reply with just the label.
Sentence: I love my new umbrella, but I hate this wind.
```

## Prompt 2 — Add context

Use the version selected in class, or choose either when working on your own. Keep the model fixed and start a fresh chat. Compare the first version with your Prompt 1 reply for the umbrella (sentence 1), or the second with your reply for the jacket (sentence 3).

### Three labelled examples

```text
Classify the attitude toward the wind as positive, negative, or neutral.
Examples:
The wind made the heat much more pleasant. -> positive
The gusts made the walk miserable. -> negative
The weather station measured wind at 15 kilometres per hour. -> neutral
Reply with just the label.
Sentence: I love my new umbrella, but I hate this wind.
```

### A rule and three worked examples

```text
Classify the attitude toward the wind as positive, negative, or neutral.
Judge only how the speaker feels about the wind, including a breeze or gusts. Ignore opinions about other things.
Use positive for praise of the wind, negative for criticism of the wind, and neutral for a factual wind report with no opinion about it.
Worked examples:
The bakery was awful. I welcomed the cooling gusts. -> positive (welcomed refers to the gusts)
The garden was beautiful. The howling wind annoyed me. -> negative (annoyed refers to the wind)
Flags moved in a westerly wind. The band was excellent. -> neutral (excellent refers to the band)
Reply with just the label.
Sentence: The wind picked up at noon, and I love this jacket.
```

## Change the output format

In Prompt 2, replace `Reply with just the label.` with the line below. Send the full prompt again in a fresh chat, keeping the model and sentence the same.

```text
Return only a JSON object with one key named sentiment.
```

Check each reply twice. Did the model give the label you chose for the wind? Did its whole reply follow the requested format?

## Models to try in Ollama

Start with SmolLM, then try Qwen2.5. Both are small enough to run locally. For a third comparison, try the newer, much larger Gemma 4 Cloud with the same prompt and sentence.

| Model | Name in Ollama | Approximate number of parameters |
| --- | --- | ---: |
| SmolLM | `smollm:135m` | 135 million |
| Qwen2.5 | `qwen2.5:0.5b` | 500 million |
| Gemma 4 Cloud | `gemma4:cloud` | 33 billion |

Gemma 4 Cloud runs on Ollama’s servers and requires a sign-in. If you prefer to run Gemma 4 locally, a smaller version is available as `gemma4:e2b`. [SmolLM](https://ollama.com/library/smollm:135m) · [Qwen2.5](https://ollama.com/library/qwen2.5:0.5b) · [Gemma 4](https://ollama.com/library/gemma4:cloud)
