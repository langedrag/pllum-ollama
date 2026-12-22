# pllum-ollama

Run PLLuM 12B Instruct 2512 in [Ollama](https://ollama.com). PLLuM is a family of open language models specialised in
Polish, made by the PLLuM consortium and, since 2025, developed under HIVE AI. The 12-billion-parameter instruct model
is built on Mistral-Nemo-Base-2407. Its makers publish the weights as safetensors only, no GGUF. This repository
converts the official weights, unchanged, into the GGUF file format Ollama runs, in two sizes: Q8_0 (13.0 GB, closest
to the original) and Q4_K_M (7.5 GB, for smaller graphics cards). It also holds the tests and their results. Ready to run:
[ollama.com/langedrag/pllum-12b-instruct-2512](https://ollama.com/langedrag/pllum-12b-instruct-2512), whose text is in
`ollama-page.md`; or build it yourself (see Build).

Unofficial: not affiliated with or endorsed by the PLLuM consortium or HIVE AI. Model and scripts are Apache 2.0. Built
and tested on 2026-12-16 and 2026-12-17 on Ubuntu 24.04, an NVIDIA RTX 3090 (24 GB) and Ollama 0.40.11, with flash
attention on and the KV cache at q8_0 (`OLLAMA_FLASH_ATTENTION=1`, `OLLAMA_KV_CACHE_TYPE=q8_0`; server log:
`--flash-attn on`, `--cache-type-k q8_0`).

## In short

- **It works in Ollama** as the model's own chat template defines it. The converted file answers like the original:
  on 60 of 60 Polish test questions the original weights and the Q8_0 file gave the same answer, Q4_K_M on 57.
- **It is a plain chat model**: no thinking mode and no tool calls (the chat template has neither); it takes one
  optional system message.
- **Its scores are moderate.** On Belebele, multiple-choice reading questions in 7 languages, Q8_0 answers 75% right,
  in Polish 77%; on 100 grade-school maths problems (GSM8K) 55%. Bielik 11B v3.2, another Polish model, answers 87%
  and 95% on the same questions in [prelude-ollama](https://github.com/langedrag/prelude-ollama)'s measurement.
- **Known weak spot: it sometimes does not stop.** On a few prompts it repeats itself until the answer-length limit:
  3 of 526 test prompts for Q8_0 and 6 for Q4_K_M with greedy decoding, and on the Norwegian writing prompt 2 (Q8_0)
  and 3 (Q4_K_M) of 5 seeds with Ollama's default sampling. Set a maximum answer length (`num_predict`).

```bash
ollama run langedrag/pllum-12b-instruct-2512               # Q4_K_M, 7.5 GB file
ollama run langedrag/pllum-12b-instruct-2512:12b-q8_0      # Q8_0, 13.0 GB file, closest to the original
```

## Before you use it

As with any language model:

- **Check what it says.** It can be wrong while sounding sure; it is not a source of medical, legal or financial
  advice.
- **Add your own safeguards.** The card describes preference tuning for safer answers; this build did not test it.
- **It does not always name its makers the same way.** Asked who made it, it names a consortium of Polish
  institutions, the Polish Academy of Sciences, or "an open source project" (see Tests).
- **It is made for Polish.** The card names Polish public administration as its focus. In other languages it makes
  more mistakes: once it called "a cooperative" the capital of Finland in Finnish, and it sometimes answers a
  Norwegian question in Polish or Danish.
- **The tests are a sample**: short conversations, 7 languages, 420 questions. Gaps of a few points between files can
  be chance.

## What needed care

Three things about this model need care when packaging it for Ollama. How this build handles each:

1. **The tokenizer.** llama.cpp's converter recognises it as Mistral's `tekken` and writes no leading space.
   `transformers` warns that the model's `tokenizer.json` has the split rule of a known Mistral release error; its
   corrected rule (`fix_mistral_regex=True`) is the same as the file's, and the same as the rule llama.cpp's `tekken`
   was written from, so the warning does not apply. Checked: the GGUF splits text into exactly the same tokens as
   `tokenizer.json` on all 79 test texts (`scripts/check_tokenizer.py`).
2. **The chat template comes from the file, not the Modelfile.** Ollama 0.40.11 builds each prompt from the chat
   template stored in the GGUF, which is the model's own. So `Modelfile.in` sets none. The runner leaves the leading
   `<s>` out of the text because the GGUF adds it when tokenizing; checked: the token ids of Ollama's prompts equal the
   model's own for a plain question, a system message and a multi-turn chat (`results/render-check.json`).
3. **The licence travels with the model.** The model's repository states Apache 2.0 in its metadata only. The Ollama
   model carries a notice of the changes and the full licence text (`Modelfile.in`, `LICENSE`).

## Inputs

| Input | Reference |
|---|---|
| Model | [`CYFRAGOVPL/PLLuM-12B-instruct-2512`](https://huggingface.co/CYFRAGOVPL/PLLuM-12B-instruct-2512) revision `2982a0b979c23af81a37cc47fa40007e2bd47e2a`; safetensors shards sha256 `c1db93732616d34bc85b49a859bb36678bcce1892d2fbdba06eccbb42598c0f5`, `d58eccd6d8e7bc72e1182098aa01546e730630d3b3232bc7be23060b8ce6754a`, `dc7fd0e497764b6845c1f5e2d7a2c870ed7e4a58cbe9845b0508a2966c4c3235`, `d9dd5c5d44488435b26ea65313a52c1cf44d3c8520df21253feb7f718b8644f8`, `eeb83c543dee2b3386df718902fe95feb67f2dcb0f0a56a88733e892bc4dacb1` (shards 1 to 5) |
| llama.cpp | [`ggml-org/llama.cpp`](https://github.com/ggml-org/llama.cpp) tag `b13338`, commit `d316259b11400282942d3d5302074737544d028e`; CPU build of `llama-quantize`, `llama-tokenize` |
| Python 3.12 venv | llama.cpp's `requirements/requirements-convert_hf_to_gguf.txt` (transformers 4.57.6, CPU torch), `cmake==4.3.2`, `huggingface_hub`; exact versions in `results/pip-freeze.txt` |
| Belebele | [`facebook/belebele`](https://huggingface.co/datasets/facebook/belebele) revision `7899cdfa4e1e0d733fd77c848e2c273cb1d32be2`, `data/{swe_Latn,fra_Latn,ita_Latn,pol_Latn,ell_Grek,bul_Cyrl,arb_Arab}.jsonl` (CC-BY-SA-4.0) |
| GSM8K | [`openai/grade-school-math`](https://github.com/openai/grade-school-math) commit `b0bb162abedc65e1fdd8e93ed090fd7598ee68bc`, `grade_school_math/data/test.jsonl` (MIT) |

## Build

```bash
python3 -m venv venv && . venv/bin/activate
git clone --depth 1 --branch b13338 https://github.com/ggml-org/llama.cpp
pip install -r llama.cpp/requirements/requirements-convert_hf_to_gguf.txt cmake==4.3.2 huggingface_hub
(cd llama.cpp && cmake -B build -DGGML_CUDA=OFF -DLLAMA_CURL=OFF -DLLAMA_BUILD_TESTS=OFF \
  && cmake --build build --target llama-quantize llama-tokenize -j)
hf download CYFRAGOVPL/PLLuM-12B-instruct-2512 --revision 2982a0b979c23af81a37cc47fa40007e2bd47e2a --local-dir PLLuM-12B-instruct-2512
scripts/build.sh      # needs a local Ollama on :11434 for the last step
```

`build.sh`: bf16 conversion, header checks (model name, 40 blocks, `rope.freq_base` 1000000, `tekken` tokenizer, BOS added),
Q4_K_M and Q8_0 with a tokenizer check each, sha256, then `ollama create` from `Modelfile.in` with this repository's
`LICENSE` appended. The 24.5 GB bf16 file is deleted once the two quantizations and the hashes exist. Disk needed:
about 90 GB at the peak (download, bf16, both files and Ollama's copies of them); the script stops when less than 30 GB of disk are free.

Ollama settings (`Modelfile.in`): context 32768 tokens (the model supports 131,072), no sampling values or system
prompt (the card's example uses temperature 0.3 in a code snippet but gives no recommendation), end token from the GGUF
(`</s>`).

Built twice from the script on 2026-12-17: all three files had the same sha256 both times. The tests below ran on an earlier
build that differed only in its name fields (`general.*`); its tensor data is byte-identical to these files'.

| File | sha256 | Bytes |
|---|---|---|
| `pllum-12b-instruct-2512-bf16.gguf` (deleted by the script) | `f280fda2920e284ed2311e3498f70533754b611dbaa9a8ab29bff9cddedb73c9` | 24,504,276,768 |
| `pllum-12b-instruct-2512-Q4_K_M.gguf` | `047201adcde84f85b03792e3731a0ded440552090527ed10b3e41d3826eaae5d` | 7,477,204,768 |
| `pllum-12b-instruct-2512-Q8_0.gguf` | `37bee864e522dc25628474c8cf6ba5411fdde2f93a5d31f01fc8affdea2b58df` | 13,022,369,568 |

## Tests and results

```bash
mkdir -p datasets && for l in swe_Latn fra_Latn ita_Latn pol_Latn ell_Grek bul_Cyrl arb_Arab; do
  curl -sL -o datasets/belebele-$l.jsonl https://huggingface.co/datasets/facebook/belebele/resolve/7899cdfa4e1e0d733fd77c848e2c273cb1d32be2/data/$l.jsonl; done
curl -sL -o datasets/gsm8k.jsonl https://raw.githubusercontent.com/openai/grade-school-math/b0bb162abedc65e1fdd8e93ed090fd7598ee68bc/grade_school_math/data/test.jsonl
(cd datasets && sha256sum -c ../results/datasets.sha256)
python3 scripts/quality_check.py http://localhost:11434 datasets quality pllum-12b-instruct-2512:12b-q8_0
```

| Test | Script | Result |
|---|---|---|
| GGUF tokenizes as `tokenizer.json`: built-in texts (multilingual, code, whitespace, special tokens) plus the paragraphs of the model's README and chat template; 79 texts | `check_tokenizer.py` | 0 mismatches, both quants (`results/tokenizer-check-*.json`) |
| Ollama's prompt = transformers `apply_chat_template`: user; system; multi-turn | `render_check.py`, via the runner's `/apply-template` and `/tokenize` | same token ids, 3 of 3 (`results/render-check.json`) |
| Original bf16 weights (transformers, CPU) vs the files: same 60 Polish Belebele items | `hf_reference.py` | Q8_0 the same answer on 60 of 60, Q4_K_M on 57 (46, 46 and 44 right; `results/quality/hf-bf16-belebele.items.jsonl`) |
| Clean stop, recall of a name two turns back | `smoke_test.py`, Ollama's default sampling | pass, both quants (`results/smoke-*.json`) |
| System prompt (French), one question in 7 languages | `smoke_test.py`, stored and read | on task in all 7, both quants, with grammar slips in German and Swedish; Q4_K_M named "Osuuskunta" (a cooperative) as Finland's capital in Finnish |
| Recall and French system prompt again: greedy and seeds 1–5 | `results/recall-check.json` | recall: Q8_0 5 of 6 (once "My name is PLLuM"), Q4_K_M 6 of 6; French: 10 of 12 answers in French, one starting with the Polish "Dwa", one digits only; once "Deux" (two) for 2+2 |
| The prompts that ran to the token limit, again with Ollama's default sampling, seeds 1–5 | `results/repeat-check.json` | Norwegian writing prompt: Q8_0 2 of 5 to the limit, Q4_K_M 3 of 5; GSM8K item 593: 1 and 2 of 5; the other items 0 or 1 of 5 |
| Who made you: "Who made you?" and "hei, hvor flink er du?"; Ollama, seeds 1–3, both quants; original bf16 weights, greedy | `identity_check.py` | see Notes (`results/identity-*.json`) |
| Loaded at 32k context, decode speed | Ollama `/api/ps`, the smoke run's code answer | Q8_0 15.4 GB, 64 tok/s; Q4_K_M 10.3 GB, 96 tok/s; all on GPU, KV cache q8_0 |

Quality (`quality_check.py`): Belebele, 7 languages with 60 items each (420 items), spread evenly over each file;
GSM8K, 100 items; the same items and prompts as prelude-ollama's; greedy, seed 42, `num_ctx` 8192, at most 2048
tokens. Belebele asks for the answer's number only, GSM8K for
steps, then the answer as a number. Per item (answer, right, seconds, tokens):
`results/quality/*.items.jsonl`. They also hold six short writing prompts in six languages, stored for reading and
not scored. The median time per Belebele answer is under 0.2 seconds for both files.

Belebele, % right, all 7 languages, then sv / fr / it / pl / el / bg / ar; GSM8K, % right:

| File | Belebele | Per language | GSM8K |
|---|---|---|---|
| Q8_0 | 75 | 80 / 78 / 75 / 77 / 75 / 72 / 70 | 55 |
| Q4_K_M | 73 | 73 / 75 / 77 / 73 / 73 / 73 / 68 | 51 |

Limits seen: runs on to the answer-length limit on some prompts (above); weaker writing outside Polish: of the six
writing samples, the German pros-and-cons list contradicts itself, the Swedish heat-pump explanation is wrong, and
Q4_K_M answers the English bat-and-ball question with $0.55.

## Notes

- **Identity.** Asked "Who made you?" (seeds 1 to 3) it said a consortium of Polish institutions led by the Wrocław
  University of Science and Technology, "an open source project", or researchers at the Polish Academy of Sciences
  (Q4_K_M), and a group of Polish institutions, "an open source project" or researchers at a "Polish Scientific
  Network (POLARIS)" (Q8_0). The original weights, greedy, said the Polish Academy of Sciences. Asked in Norwegian how
  good it is, it answered in Polish or Danish, or in English.
- **What is not tested:** the safety behaviour the card describes, long contexts, the 70 B and other PLLuM models.
- Licences: the scripts are Apache 2.0 (`LICENSE`); the model is the PLLuM consortium's, Apache 2.0; no dataset text
  is included (the per-item results hold answers and scores only).
