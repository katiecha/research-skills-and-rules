# Research Skills for Claude Code

A collection of skills for reading and analyzing research papers using Claude Code.

## Skills

### User-facing

| Skill | Purpose |
|-------|---------|
| **task-router** | Entry point — routes your request to the right skill automatically |
| **read-paper** | Read and analyze a paper using Keshav's three-pass method (defaults to Pass 2) |
| **gather-context** | Gather background on a topic or paper before reading |
| **review-conversation** | Analyze past conversations to find failure patterns and improve the skill system |

### Internal helpers (invoked automatically)

| Skill | Purpose |
|-------|---------|
| **check-format** | Verify `read-paper` output has all required sections |
| **check-evidence** | Label claims as verified / inference / unable to verify |
| **fallback-handler** | Handle failed retrievals or tool errors gracefully |

## Usage

The recommended entry point is `task-router` — it will figure out which skill to call.

### Depth levels for `read-paper`

| Pass | Time equivalent | Use when |
|------|----------------|----------|
| **Pass 1** | 5–10 min | Screening papers or unfamiliar territory |
| **Pass 2** *(default)* | ~1 hour | Papers of interest but not core research |
| **Pass 3** | 4–5 hours | Papers you need to reproduce, review, or build on |

Passes run sequentially — Pass 2 always starts with Pass 1 first.

### Examples

```
Read this paper: https://arxiv.org/abs/2301.00001
```

```
Survey the literature on transformer architectures
```

```
Do a pass 3 analysis on this PDF: /path/to/paper.pdf
```

## Evals

The `evals/` directory contains test runs showing the skills in action.

| Test | Paper | Pass | Notes |
|------|-------|------|-------|
| `evals/test1/` | "The Case for Learned Index Structures" — Kraska et al., SIGMOD 2018 | 2 | Learned indexes (B-Trees, hash maps, Bloom filters) replaced with ML models; covers RMI architecture and evidence assessment |
| `evals/test2/` | "ComplianceNLP" — Guo et al., arXiv 2026 | 2 | Production NLP system for financial regulatory compliance; covers KG-augmented RAG, multi-task extraction, and critical evaluation of deployment metrics |

## Reference

Based on [Keshav's "How to Read a Paper"](https://web.stanford.edu/class/cs114/reading-keshav.pdf)
