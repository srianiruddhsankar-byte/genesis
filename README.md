# G.E.N.E.S.I.S. 🧬

**Garage for Engineering, Nucleotides, Experiments, Sequences, Intelligence & Science**

A growing "garage" of building blocks for biology. The first pipeline takes a raw DNA sequence and turns it into an explained protein-level result.

> 🚧 **Status:** in active development. The pipeline code is being pushed in stages.

## Pipeline

```
DNA sequence
   │
   ├─ 1. Validate      check it's a clean A/T/G/C sequence
   ├─ 2. Find ORFs     locate open reading frames (possible genes)
   ├─ 3. BLAST         search NCBI for similar sequences
   ├─ 4. Look up       protein info from UniProt, structure from AlphaFold DB
   ├─ 5. Explain       plain-language summary with Gemini
   └─ 6. Review        a human checks the result before it's trusted
```

## Tech

Python · Biopython · Streamlit · NCBI BLAST · UniProt REST API · AlphaFold DB · Google Gemini API

## Setup (Mac)

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Put your Gemini key in a file called `.env` (it is never uploaded):

```
GEMINI_API_KEY=your-key-here
```
