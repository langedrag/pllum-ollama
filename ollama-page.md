<!-- The text of ollama.com/langedrag/pllum-12b-instruct-2512: the description field, then the readme, pasted as is. -->

## Short description (one line)

Unofficial package of PLLuM 12B Instruct 2512: a 12B open model for Polish from the PLLuM consortium, built on Mistral Nemo.

## Readme

**Unofficial.** This is an Ollama package of the PLLuM consortium's [PLLuM 12B Instruct 2512](https://huggingface.co/CYFRAGOVPL/PLLuM-12B-instruct-2512). It is not made or endorsed by the PLLuM consortium or HIVE AI. If they publish an official Ollama version, this page will point to it.

PLLuM is a family of open language models made for Polish, with a focus on Polish public administration. This 12-billion-parameter model is built on Mistral-Nemo-Base-2407.

```
ollama run langedrag/pllum-12b-instruct-2512                  # Q4_K_M, 7.5 GB file
ollama run langedrag/pllum-12b-instruct-2512:12b-q8_0         # Q8_0, 13.0 GB file, closest to the original
```

### What this package is

- **Source:** the official weights, `CYFRAGOVPL/PLLuM-12B-instruct-2512` revision `2982a0b9`. Licence: Apache 2.0, with the full text included.
- **Changed:** the weights were converted to GGUF and quantized to Q4_K_M and Q8_0. The result was checked to split text exactly like the original tokenizer.
- **Not changed:** there was no extra training. The chat template is the model's own. It is a plain chat model: no thinking mode and no tool calls, one optional system message.
- **Settings:** context 32,768 tokens. There are no sampling values and no system prompt, because the model card recommends none. The page lists 128K context because that is the model's maximum; using more context needs much more memory.

### Tests

Tested on 2026-12-16 and 2026-12-17 with Ollama 0.40.11 on an RTX 3090 (24 GB).

- On 60 Polish test questions, the original weights and the Q8_0 file gave the same answer on all 60, the Q4_K_M file on 57.
- On Belebele (reading questions in 7 languages, 420 items), Q8_0 got 75% right, 77% in Polish; Q4_K_M 73%. On 100 grade-school maths problems (GSM8K): 55% and 51%.
- Memory at 32K context, measured with the KV cache at q8_0: 10.3 GB (Q4_K_M) and 15.4 GB (Q8_0). Ollama's default settings need more.

The method, scripts and every result are at [github.com/langedrag/pllum-ollama](https://github.com/langedrag/pllum-ollama).

### Before you use it

As with any language model:

- **It sometimes does not stop.** On a few prompts it repeats itself until the answer-length limit. Set a maximum answer length (`num_predict`) in your requests.
- **It is made for Polish.** In other languages it makes more mistakes, and it sometimes answers a Norwegian question in Polish or Danish.
- **Check what it says.** It can be wrong while sounding sure. It is not a source of medical, legal or financial advice.
- **Add your own safeguards.** The model card describes tuning for safer answers; this package did not test it.
- **It names its makers in different ways.** Asked who made it, it names a consortium of Polish institutions, the Polish Academy of Sciences, or "an open source project".

Questions or problems: [GitHub issues](https://github.com/langedrag/pllum-ollama/issues).
