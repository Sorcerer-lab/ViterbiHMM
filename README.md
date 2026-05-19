# HMM Gene Structure Prediction using the Viterbi Algorithm

Implements a Hidden Markov Model (HMM) to predict gene structure (exons and introns) from a DNA sequence using the Viterbi algorithm.

---

## What It Does

1. Defines **5 hidden states**: Start (`s`), Exon (`E`), 5′ Splice Site (`5`), Intron (`I`), End (`e`)
2. Sets up **transition** and **emission** probability matrices
3. Runs the **Viterbi algorithm** on a query DNA sequence to find the most likely state path
4. **Traces back** through the DP matrix to decode the predicted gene structure
5. **Visualizes** the Viterbi DP matrix as a heatmap

---

## Hidden States

 State | Meaning 
-------|---------
 `s` | Start 
 `E` | Exon 
 `5` | 5′ Splice Site 
 `I` | Intron 
 `e` | End 

---

## Requirements

- Python 3
- Google Colab (or any Jupyter environment)
- Libraries: `numpy`, `pandas`, `matplotlib` (all pre-installed in Colab)

---

## How to Run

1. Open the notebook in **Google Colab**
2. Run all cells in order
3. The output heatmap is saved as `heatmap.png`

---

## Output

| File | Description |
|------|-------------|
| `heatmap.png` | Viterbi DP matrix heatmap (log probability per state per position) |