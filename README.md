# America.gov Chatbot QA Dataset

An English-language dataset for comparing reference answers with replies collected from the America.gov chatbot. It contains **1,604 question–answer records**, each with a reference answer and a collected reply. Use the records to study where the texts agree, differ, or leave part of a question unanswered.

## Data format

[`data.jsonl`](data.jsonl) stores the dataset in UTF-8 JSON Lines format, with one JSON object per line and four fields per record:

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | Integer | Sequential record identifier from `1` to `1604`. |
| `question` | String | English question text as asked. |
| `reference_answer` | String | Text provided as a point of comparison, not as official guidance. |
| `collected_answer` | String | Reply collected from the America.gov chatbot. |

Illustrative example (not an actual dataset record):

```json
{
  "id": 1,
  "question": "What is the capital of the United States?",
  "reference_answer": "Washington, D.C.",
  "collected_answer": "The capital is Washington, D.C."
}
```

## Quick start

Load [`data.jsonl`](data.jsonl) from the repository root with Python's standard library:

```python
import json
from pathlib import Path

with Path("data.jsonl").open(encoding="utf-8") as handle:
    records = [json.loads(line) for line in handle]

print(f"Loaded {len(records)} records")
```

## Scope

This is a historical snapshot of one chatbot. The reference answers are comparison texts and may need independent verification. The dataset does not measure current chatbot performance or represent typical user traffic.

Each row represents one question-and-answer turn. Some questions are follow-ups without their earlier context, and row IDs do not indicate collection or conversation order. The release includes the question and answer texts; it does not include correctness labels or scores.

## License

This release is licensed under [CC BY 4.0](LICENSE) for the dataset compilation and original material to the extent the publisher holds the rights to license them. The license does not grant rights in third-party material, including any third-party rights that may apply to collected replies. When sharing or adapting licensed material, credit the **America.gov Chatbot QA Dataset**, link to this repository and to [`LICENSE`](LICENSE), and indicate if changes were made.

## Publisher and contact

**Wiener Intelligence** publishes and maintains this dataset release. Direct questions or requests to remove potentially infringing content to [zhongwen@wiener.pro](mailto:zhongwen@wiener.pro). For a removal request, please include the relevant file or row ID and a brief description of the concern.
