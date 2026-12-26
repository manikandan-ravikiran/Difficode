# DIFFICODE

**A Dataset and Graph Spectral Framework for Programming MCQ Difficulty Estimation**

Manikandan Ravikiran, Rakesh Prakash, Arnav Bhavsar, and Rohit Saluja  
*IEEE Access*, Volume 14, pp. 35552–35569, 2026.

## Project website

Visit the **[DIFFICODE website](https://mmodmcqdataset.github.io/difficode.html)** for the dataset overview, methodology, resources, and citation.

## Dataset and implementation

**[Download the dataset and implementation from Google Drive](https://drive.google.com/drive/folders/1frNo0rR_RO1Bb7wwisRx7zU4XfDzvQYE?usp=sharing)**

DIFFICODE contains 2,637 programming multiple-choice questions annotated with Easy, Medium, and Hard difficulty labels. The accompanying Hierarchical Graph Spectral Aggregation (HGSA) framework models relationships among programs, question stems, and answer options to estimate difficulty.

## Paper

[Read the paper on IEEE Xplore](https://ieeexplore.ieee.org/document/11421337/)  
DOI: [10.1109/ACCESS.2026.3670106](https://doi.org/10.1109/ACCESS.2026.3670106)

## Citation

```bibtex
@article{ravikiran2026difficode,
  author  = {Ravikiran, Manikandan and Prakash, Rakesh and
             Bhavsar, Arnav and Saluja, Rohit},
  title   = {{DIFFICODE}: A Dataset and Graph Spectral Framework
             for Programming {MCQ} Difficulty Estimation},
  journal = {IEEE Access},
  year    = {2026},
  volume  = {14},
  pages   = {35552--35569},
  doi     = {10.1109/ACCESS.2026.3670106}
}
```

## Contact

[Manikandan Ravikiran](https://manikandan-ravikiran.github.io/)  
Email: manikandan.ravikiran@gmail.com


## Caveats and disclaimer

DIFFICODE is provided to support research in programming question difficulty estimation. Users should consider the following limitations:

- **Possible errors:** Questions, answer keys, difficulty labels, metadata, and implementation files may contain errors, omissions, or ambiguities despite review.
- **Subjective difficulty:** Difficulty labels reflect annotator judgments. Perceived difficulty may vary with a learner’s background, programming experience, and educational context.
- **Limited generalizability:** Results on DIFFICODE may not generalize to other programming languages, curricula, question formats, or learner populations.
- **Evaluation leakage:** When creating new splits or combining datasets, check for duplicate questions, shared code snippets, and overlap with training data.
- **Independent validation:** Verify relevant records and implementation behavior before drawing conclusions or using the dataset in educational decisions. Difficulty labels should not be treated as direct measurements of student ability.
- **Third-party material:** Consult the release documentation and applicable source licenses before reusing or redistributing any dataset components.

### Disclaimer of warranty and liability

The dataset and accompanying code are provided “as is” and “as available,” without warranties of accuracy, completeness, fitness for a particular purpose, or uninterrupted availability.

To the fullest extent permitted by applicable law, the authors and contributors disclaim liability for losses, damages, or other consequences arising from the use of, or reliance on, the dataset or code, including consequences resulting from errors, omissions, or incorrect annotations.
