# CAR-Net

**CAR-Net: Efficient Contextual Rationale Distillation via Hierarchical Cross-Modal Fusion for Driver Intention Prediction**

Jun Ma, Jinpeng Chen, Pei Zhang, Tong Lin, Xidian Wang, and Huan Li

Accepted at the 41st AAAI Conference on Artificial Intelligence (AAAI-27).

This supplementary release contains road-view rationale annotations, structured
visual facts, and machine-readable verification results for 642 samples across
five driver maneuver categories.

## Contents

```text
annotations/
  <intention>/<sample_id>/sample.json

visual_facts/
  <sample_id>/facts.json

reason_validation/
  <intention>/<sample_id>/validation.json
```

The five intention labels are:

- `changing left lane`
- `changing right lane`
- `going straight`
- `turning left`
- `turning right`

Each `sample_id` identifies the same video sample across the three directories.
The `facts_path` field in a validation file also points to its corresponding
visual-fact file.

## Annotation Files

Each `sample.json` contains a road-scene description and a concise rationale
associated with the maneuver label:

```json
{
  "explanation": "A natural-language description of the road-camera scene.",
  "reason": "the right lane is clear"
}
```

## Visual-Fact Files

Each `facts.json` records the observable road evidence used during rationale
verification. Its top-level fields are:

- `schema_version`: visual-fact schema version
- `sample_id`: sample identifier
- `facts`: structured observations, each represented by a `value` and `note`
- `normalization_changes`: any normalization applied while constructing the file
- `status`: `complete` or `invalid`

The facts cover road geometry, lane visibility, lane occupancy and traffic
density, traffic-control signals, exits, vehicle motion, and related
road-scene evidence.

## Verification Files

Each `validation.json` compares the annotated rationale with the corresponding
visual facts. Important fields include:

- `verdict`: `pass`, `fail`, or `abstain`
- `code`: machine-readable explanation of the verdict
- `original_reason`: rationale text supplied for verification
- `reason`: normalized rationale text when verification can proceed
- `mode`: `direct_visual` or `observable_proxy`
- `audit`: evaluated contradictions and required conditions for determinate cases
- `validation_errors` and `fact_errors`: diagnostics for invalid fact documents
- `sample_id` and `category`: sample identity within this release
- `facts_path`: relative path to the corresponding `facts.json`

A `pass` means that the configured evidence signature is satisfied by the
structured visual facts. A `fail` means that an observed required condition is
not satisfied or an explicit contradiction is present. An `abstain` means that
the available fact document is invalid or insufficient for a determinate
verdict. These verdicts measure evidence consistency under the verification
protocol; they should not be interpreted as causal proof.

## Release Summary

| Item | Count |
|---|---:|
| Rationale annotations | 642 |
| Visual-fact files | 642 |
| Verification files | 642 |
| Complete visual-fact files | 634 |
| Invalid visual-fact files | 8 |
| Pass verdicts | 485 |
| Fail verdicts | 147 |
| Abstain verdicts | 10 |
| Direct-visual evaluations | 570 |
| Observable-proxy evaluations | 72 |

## Reading Matched Records

```python
import json
from pathlib import Path

for annotation_path in Path("annotations").glob("*/*/sample.json"):
    category = annotation_path.parents[1].name
    sample_id = annotation_path.parent.name

    annotation = json.loads(annotation_path.read_text())
    validation_path = (
        Path("reason_validation") / category / sample_id / "validation.json"
    )
    validation = json.loads(validation_path.read_text())
    visual_facts = json.loads(Path(validation["facts_path"]).read_text())

    print(
        category,
        sample_id,
        annotation["reason"],
        validation["verdict"],
        visual_facts["status"],
    )
```

## Notes

- Raw video frames are intentionally excluded from this repository.
- The files are organized for sample-level inspection and automated parsing.
- Validation operates on structured visual evidence and does not establish
  causal explanations for driver behavior.
- Keep directory names and `sample_id` values unchanged when joining records.

## License

The CAR-Net annotations, structured visual facts, and verification results in
`annotations/`, `visual_facts/`, and `reason_validation/` are licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE) to the
extent that the CAR-Net authors hold the rights to license them. Third-party
datasets remain subject to their original terms.

When reusing this material, credit the CAR-Net authors, provide a link to the
[license](https://creativecommons.org/licenses/by/4.0/), and indicate any
changes. See [Citation](#citation) for the paper reference.

## Citation

If you use these annotations, please cite the CAR-Net paper.

```bibtex
@inproceedings{ma2027carnet,
  title     = {{CAR-Net}: Efficient Contextual Rationale Distillation via Hierarchical Cross-Modal Fusion for Driver Intention Prediction},
  author    = {Ma, Jun and Chen, Jinpeng and Zhang, Pei and Lin, Tong and Wang, Xidian and Li, Huan},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```
