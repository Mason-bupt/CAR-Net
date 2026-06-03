# Road-Camera Intention Rationale Annotations

This repository provides road-camera explanation and reason annotations for driver intention analysis. The annotations are organized by maneuver intention and stored as sample-level JSON files.

## Contents

The released annotations are under:

```text
annotations/
  changing left lane/
  changing right lane/
  going straight/
  turning left/
  turning right/
```

Each sample directory contains one `sample.json` file:

```text
annotations/<intention>/<sample_id>/sample.json
```

The current release contains 642 annotated samples:

| Intention | Samples |
| --- | ---: |
| changing left lane | 127 |
| changing right lane | 125 |
| going straight | 257 |
| turning left | 67 |
| turning right | 66 |
| **Total** | **642** |

## Annotation Format

Each `sample.json` contains two fields:

```json
{
  "explanation": "A natural-language description of the road-camera scene.",
  "reason": "A concise reason associated with the annotated intention."
}
```

Example:

```json
{
  "explanation": "The vehicle is traveling on a multi-lane highway under an overpass, with clear lane markings and moderate traffic. A white car is visible in the adjacent lane, and a large truck is on the right. The road appears straight, and there are no visible traffic lights, signs, or intersections in the immediate vicinity. The lighting suggests daytime, and the overall scene indicates a typical highway driving environment with steady traffic flow.",
  "reason": "the right lane offers a clearer path"
}
```

## How to Read

```python
import json
from pathlib import Path

root = Path("annotations")

for sample_file in root.glob("*/*/sample.json"):
    intention = sample_file.parts[1]
    sample_id = sample_file.parts[2]
    data = json.loads(sample_file.read_text())

    explanation = data["explanation"]
    reason = data["reason"]

    print(intention, sample_id, reason)
```

## Notes

- The annotations are intended for studying road-scene explanations, intention-related rationales, and text-supervised driver intention prediction.
- The repository releases annotation files only; raw video frames and large generated experiment outputs are intentionally excluded.
- The directory name is the maneuver intention label, while `reason` provides the scene-level rationale associated with that sample.

## Citation

If you use these annotations, please cite the associated CAR-Net work once the final citation information is available.
