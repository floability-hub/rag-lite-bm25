# RAG-Lite with BM25

## Overview

This Floability backpack demonstrates a lightweight retrieval-augmented
generation (RAG) pipeline without an LLM or embedding model. TaskVine workers
clean and split four public-domain books in parallel, then LangChain's BM25
retriever selects relevant passages and constructs example prompts. Floability
downloads the source texts from Project Gutenberg and stages them under
`workflow/data/`.

## Install Floability

Install and activate Floability by following the
[official installation instructions](https://floability.readthedocs.io/en/stable/getting-started/installation/).
Verify the installation before running the backpack:

```bash
floability --version
```

## Run the Backpack

Run these commands from the repository root. Floability prepares the software
environment, stages the Gutenberg texts, launches TaskVine workers, and starts
JupyterLab. Open the URL printed in the terminal and run the notebook cells in
order. Save the notebook, then press `Ctrl+C` in the Floability terminal to
stop the run and clean up its processes.

### Local workers

Omit `--batch-type` to launch workers on the current machine:

```bash
floability run --backpack .
```

### HTCondor workers

```bash
floability run --backpack . --batch-type condor
```

### Slurm workers

```bash
floability run --backpack . --batch-type slurm
```

The selected batch system must already be installed and configured at the
execution site.

### Non-interactive execution

The notebook can also run from beginning to end without a browser. Request the
generated corpus explicitly because new workflow files are not copied back by
default:

```bash
floability execute --backpack . --sync-path gutenberg_corpus.json
```

Add `--batch-type condor` or `--batch-type slurm` to use an HPC batch system.

## What the Workflow Does

1. Floability stages *Alice's Adventures in Wonderland*, *Frankenstein*, *The
   Great Gatsby*, and the complete works of Shakespeare.
2. The notebook submits one TaskVine Python task per book. Each worker removes
   Project Gutenberg boilerplate, normalizes the text, and creates overlapping
   chunks.
3. The manager combines the chunks and writes `workflow/gutenberg_corpus.json`.
4. LangChain builds an in-memory BM25 index and retrieves four passages for
   each sample literature question.
5. The notebook assembles the retrieved passages into an example prompt. It
   does not call an external LLM or require credentials.

A successful run completes four TaskVine tasks, reports the chunk count for
each book, creates the JSON corpus, and prints retrieved passages for the Alice
and Hamlet queries.

## Common Options

HPC home directories often have limited quotas. Put reusable environments,
instances, and input data on suitable project or scratch storage:

```bash
floability run --backpack . \
  --batch-type slurm \
  --base-dir "$SCRATCH/floability" \
  --data-cache-dir "$PROJECT/floability-data-cache" \
  --manager-ports 9123:9150 \
  --worker-transfer-ports 10000:11000
```

Replace `$SCRATCH` and `$PROJECT` with high-capacity locations available at
your site.

- `--base-dir PATH` changes the root for instances, prepared environments,
  packed archives, logs, and the default data cache. Without it, Floability
  uses `~/floability-base-dir`.
- `--data-cache-dir PATH` places reusable input data on a separate filesystem.
- `--manager-ports START:END` restricts the manager to ports that workers are
  permitted to reach through the site's firewall.
- `--worker-transfer-ports START:END` restricts ports used for direct
  worker-to-worker transfers.
- `--sync-path PATH` copies an additional generated path back from
  `workflow/`; repeat it to select multiple outputs.

Worker counts and resource requests belong in `compute/compute.yml` so the
backpack remains portable between execution sites.

## Backpack Contents

- `workflow/rag-lite-bm25.ipynb` — distributed text preprocessing, BM25
  retrieval, and example prompt construction.
- `data/data.yml` — Project Gutenberg URLs, checksums, and staging paths.
- `software/environment.yml` — pinned TaskVine and LangChain dependencies.
- `compute/compute.yml` — TaskVine worker limits and resource requests.
