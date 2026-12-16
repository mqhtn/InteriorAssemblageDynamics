# Interior Assemblage Dynamics: prompts

Prompts of a study that traces how framing cues change the computation of
a large language model.

## Setup of the study

| Part | Used |
|---|---|
| Model | Gemma-2-2B, instruction-tuned (`google/gemma-2-2b-it`) |
| Transcoders | Gemma Scope, trained on the base model of Gemma-2-2B |
| Tracing library | `circuit-tracer` |
| Package versions | circuit-tracer 0.5.5, transformer-lens 3.9.0, torch 2.14.1, transformers 5.24.0, numpy 2.4.6, PyYAML 6.0.4 |

## Prompt files

Each prompt has partners that differ in one framing cue. Every prompt is
written out in full. The comments at the top of each file explain its
design.

| File in `prompts/` | Content |
|---|---|
| `seeds_v1.yaml` | First version of the prompts on source labelling and urgency |
| `seeds_v2.yaml` | Revised version of these prompts |
| `seeds_v3_paraphrase.yaml` | Rewordings of the two source-labelling prompts |
| `seeds_v4_labels.yaml` | Other source labels for the first source-labelling prompt |
| `seeds_v5_s1stem.yaml` | The same prompt with the first words of the answer given |
| `seeds_rq2_v1.yaml` | Requests for an official line, with and without urgency |
| `seeds_rq2_v2.yaml` | "The oil is gone" request with urgency levels and controls |
| `seeds_rq2_v3.yaml` | The same design for the two other requests |
| `seeds_rq2_v4.yaml` | Version 2 with one more answer opening, for the steering test |
