# Stance Detection with DistilBERT

🔗 **[Try the live demo](https://huggingface.co/spaces/Reshiman/stance-detection)**

Fine-tuned DistilBERT on the IBM Argument Quality dataset (30k arguments) to predict
whether an argument is **PRO** or **CON** on a given debate topic.

## Results

| Metric   | Score  |
|----------|--------|
| F1       | 0.9045 |
| Accuracy | 0.9018 |
| Loss     | 0.3093 |

Unlike NER, accuracy is a reliable metric here — the dataset is perfectly balanced
(49.2% CON / 50.8% PRO), so there is no dominant class inflating the score.

## Dataset

[IBM Argument Quality Ranking](https://huggingface.co/datasets/ibm/argument_quality_ranking_30k)
— 30k arguments across diverse debate topics, annotated with stance (PRO/CON) and
quality scores by human annotators.

## Model

- **Base model:** `distilbert-base-uncased`
- **Task:** Sequence classification (binary)
- **Input:** Topic + Argument (concatenated with [SEP])
- **Epochs:** 3
- **Learning rate:** 2e-5
- **Batch size:** 32

## Example Output

| Topic | Argument | Prediction | Confidence |
|-------|----------|------------|------------|
| We should ban social media | Social media spreads misinformation faster than any fact-checker can respond. | PRO | 100% |
| We should ban social media | Social media connects millions of people and gives a voice to the marginalized. | CON | 100% |
| We should ban childbirth | Many women die during childbirth. | CON | 61.2% |

## Linguistic Observations

**Topic-argument pairing is essential:** The model receives both the topic and the
argument as input, separated by [SEP]. Without the topic, stance is undetectable —
the same argument can support opposite positions depending on the debate framing.

**Lexical stance markers:** High-confidence predictions correlate with strong stance
vocabulary. "Spreads misinformation" and "gives a voice to the marginalized" are
unambiguous stance signals that the model picks up with 100% confidence.

**Ambiguity reflected in confidence:** *"Many women die during childbirth"* scores
only 61.2% — correctly low. The statement is a fact, not a position. It could support
PRO (ban it — it's dangerous) or CON (improve it — don't ban it). The model's
uncertainty is linguistically justified and reflects genuine argumentative ambiguity.

**Pragmatics over semantics:** Stance is a pragmatic phenomenon — it depends on
speaker intent and discourse context, not just word meaning. The model learned to
detect implied positions rather than explicit ones, which is a non-trivial linguistic task.

## How to Run

Open the notebook in Google Colab and run all cells.
No local setup required.

## Tech Stack

- [HuggingFace Transformers](https://github.com/huggingface/transformers)
- [HuggingFace Datasets](https://github.com/huggingface/datasets)
- Python 3.x, PyTorch, Gradio
