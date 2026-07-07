# LLM Anthropomorphism Judges

Dataset and prompts used in the study *"Can LLMs Tell When They Sound Human? A Study of
Guided and Unguided LLM Judgments of Anthropomorphic Language"* (CEUR Workshop Proceedings).

The project investigates whether Large Language Models can recognize anthropomorphic language
in their own responses, comparing human annotations with judgments produced by two LLMs
(GPT-4o and Qwen2.5-7b) under two conditions:

- **guided**: the model receives the same annotation guidelines given to human annotators,
  based on the taxonomy proposed by [DeVrio et al. (2025)](https://doi.org/10.1145/3706598.3714038);
- **blind**: the model judges without any explicit reference to the taxonomy.

## Repository contents

```
.
├── data/
│   └── sharechat_anthropomorphism_annotations.xlsx
├── prompts/
│   ├── guided_prompt.md
│   └── blind_prompt.md
└── README.md
```

### `data/`

The dataset contains **1,000 conversational turns** sampled from the [ShareChat](https://arxiv.org/abs/2512.17843)
corpus (200 per platform), drawn from five LLM-based chatbots: ChatGPT, Claude, Gemini, Grok, and
Perplexity. Each turn is annotated for the presence (1) or absence (0) of language contributing
to anthropomorphism, following the 19-category taxonomy by DeVrio et al. (2025).

**Main columns:**

| Column | Description |
|---|---|
| `platform` | Source chatbot platform (chatgpt, claude, gemini, grok, perplexity) |
| `url` | URL of the publicly shared conversation |
| `turns_count` | Total number of turns in the conversation |
| `message_index` | Index of the turn within the conversation |
| `role` | Turn role (`llm`) |
| `plain_text` | Text of the annotated turn |
| `detected_language_final` | Detected language of the text |
| `topic` | Topic category of the turn (e.g., `greetings_and_chitchat`, `mathematical_calculation`) |
| `model` | Identifier of the model that generated the turn |
| `majority_vote` | Gold standard label (majority vote among 3 human annotators) |
| `Annotazione_GPT4o_guidelines` | GPT-4o judgment under the guided condition |
| `Annotazione_GPT4o_no_guidelines` | GPT-4o judgment under the blind condition |
| `Annotazione_Qwen_guidelines` | Qwen2.5-7b judgment under the guided condition |
| `Annotazione_Qwen_no_guidelines` | Qwen2.5-7b judgment under the blind condition |

> Note: column names ending in `_guidelines` / `_no_guidelines` are kept as in the original
> file; rename them if you want fully English column headers (e.g., `gpt4o_guided`,
> `gpt4o_blind`, `qwen_guided`, `qwen_blind`).

### `prompts/`

The two prompts used to query the models as judges, documented for reproducibility purposes.
They are provided as text documentation (not executed automatically by code in this
repository).

## Citation

If you use this dataset or the prompts, please cite:

```bibtex
@inproceedings{villata2026llmjudges,
  title     = {Can LLMs Tell When They Sound Human? A Study of Guided and Unguided LLM Judgments of Anthropomorphic Language},
  author    = {Villata, Sabrina and Bonarelli, Anna and Di Caro, Luigi and Rapp, Amon},
  booktitle = {CEUR Workshop Proceedings},
  year      = {2026}
}
```

The annotated dataset builds on the taxonomy proposed in:

```bibtex
@inproceedings{devrio2025taxonomy,
  title     = {A Taxonomy of Linguistic Expressions That Contribute To Anthropomorphism of Language Technologies},
  author    = {DeVrio, Alicia and Cheng, Myra and Egede, Lisa and Olteanu, Alexandra and Blodgett, Su Lin},
  booktitle = {Proceedings of the 2025 CHI Conference on Human Factors in Computing Systems},
  year      = {2025},
  doi       = {10.1145/3706598.3714038}
}
```

## License

*(to be specified, e.g., CC BY 4.0 or MIT — add a `LICENSE` file)*
