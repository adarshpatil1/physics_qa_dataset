# Physics & Electronics Q&A Dataset

A structured dataset of 25 question-answer pairs covering core topics in electronics, electromagnetism, optics, semiconductor physics, and circuit simulation.

## Purpose

Built to explore the structure of technical knowledge bases that can be used to fine-tune or prompt Large Language Models (LLMs) for domain-specific technical support applications.

## Schema

Each entry contains:

| Field | Type | Description |
|-------|------|-------------|
| `id` | int | Unique identifier |
| `domain` | string | Topic area (e.g., Circuit Theory, Semiconductor Physics) |
| `question` | string | A clear, standalone technical question |
| `answer` | string | A concise, accurate explanation — written for a graduate-level audience |
| `tags` | list[str] | Keywords for filtering, retrieval, and RAG indexing |

## Domains Covered

- Circuit Theory (impedance, Thevenin/Norton, capacitors, inductors)
- Semiconductor Physics (p-n junction, BJT, MOSFET, doping)
- Optics & Waves (interference, TIR, coherence)
- Electromagnetism (Gauss's law, skin effect, shielding)
- Digital Electronics (logic, flip-flops, timing)
- Measurement & Signals (Fourier Transform, aliasing, accuracy)
- Power Electronics (rectifiers, regulators)
- Simulation Concepts (SPICE, transient vs AC analysis)

## Design Decisions

**Why JSON?**
JSON is directly ingestible by LLM fine-tuning pipelines, vector databases (Pinecone, Chroma), and RAG frameworks. Each entry is self-contained — no external references needed.

**Why tags?**
Tags enable semantic filtering during retrieval. In a RAG pipeline, a customer query about "why my simulation shows wrong impedance" can be matched against entries tagged `["impedance", "simulation"]` before passing to the LLM — reducing hallucination and improving specificity.

**Answer style**
Answers are written at M.Sc./graduate level — technically accurate but accessible. Jargon is introduced with brief definitions. This mirrors the style needed for technical support documentation: precise enough for engineers, clear enough to resolve confusion quickly.

## Usage Example

```python
import json

with open("dataset.json") as f:
    data = json.load(f)

# Filter by domain
circuit_qa = [d for d in data if d["domain"] == "Circuit Theory"]

# Search by tag
impedance_qa = [d for d in data if "impedance" in d["tags"]]

# Print a Q&A pair
print(data[0]["question"])
print(data[0]["answer"])
```

## Potential Extensions

- Add difficulty ratings (basic / intermediate / advanced)
- Add common misconceptions per question
- Expand to 200+ entries across more simulation-specific topics (HFSS parameters, mesh convergence, boundary conditions)
- Convert to JSONL format for direct LLM fine-tuning
- Add source references for each answer

## Author

Adarsh Patil — [github.com/adarshpatil1](https://github.com/adarshpatil1)
