# G.E.N.E.S.I.S.

Garage for Engineering, Nucleotides, Experiments, Sequences, Intelligence & Science.

A small "garage" of building blocks for biology. The first pipeline takes a DNA sequence and runs: validate → find ORFs → BLAST → UniProt/AlphaFold lookup → AI explanation (Gemini) → review. Built with Python, Biopython and Streamlit.

## Setup (Mac)

```
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Put your Gemini key in a file called `.env` (it is never uploaded):

```
GEMINI_API_KEY=your-key-here
```
