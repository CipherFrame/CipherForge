# CipherForge

Payload Foundry for recursive blob decoding, normalization, and analyst-ready output.

## Overview

CipherForge is a universal workbench for suspicious encoded text, scripts, registry blobs, HTML, JavaScript, PowerShell, and binary fragments. The product takes messy or layered payload content and turns it into a reproducible decode chain with ranked outputs, extracted indicators, and practical exports for detection engineering and incident response.

The repo name reflects the idea of forging raw material into something usable while staying aligned with the existing `Cipher...` convention.

## Problem It Solves

Analysts constantly receive partial payloads that require repetitive manual decoding across several utilities. CipherForge automates those layers without hiding the transformation steps, preserving raw, intermediate, and final outputs so the result stays defensible and reproducible.

## Target Tooling

- `base64dump.py`
- `re-search.py`
- `xorsearch.py`
- `strings.py`
- `file-magic.py`
- `myjson-filter.py`
- `process-binary-file.py`

## Core Workflows

- Accept pasted text or uploaded files containing suspicious blobs.
- Attempt layered decoding including base64, hex, XOR, compression, and common text transforms.
- Rank candidate outputs using file type hints, entropy shifts, IOC density, script markers, and executable indicators.
- Preserve the exact decode chain for reporting and reproducibility.
- Export findings as YARA seeds, Sigma ideas, Splunk searches, IOC lists, or analyst notes.

## Key Features

- Side-by-side raw, intermediate, and final views
- Reproducible decode chain with evidence provenance
- Automatic extraction of URLs, domains, hashes, tokens, and suspicious strings
- Ranking engine to surface the most useful decoded content first
- Practical outputs for detection and hunt workflows

## Example Use Cases

- Peel apart a hostile PowerShell blob from an alert.
- Decode payload material from a registry key or scheduled task.
- Extract hunt-ready indicators from noisy web or script content.
- Recursively decode mixed text and binary layers during malware triage.
- Convert decoded results into signatures or analyst notes quickly.

## Proposed Architecture

```text
Input paste or upload
  -> transform and decode pipeline
  -> ranking and normalization layer
  -> IOC and signal extraction
  -> evidence viewer and export engine
```

## Initial Deliverables

- Decoder pipeline with common transformation modules
- Ranking model for candidate outputs
- Evidence views showing raw and transformed content
- Export paths for detection and hunting artifacts
- Reproducibility metadata for every decode step

## Roadmap

1. Build the transformation pipeline and normalized evidence model.
2. Add ranking, IOC extraction, and side-by-side views.
3. Introduce export helpers for YARA, Sigma, and Splunk workflows.
4. Expand decoder coverage and binary fragment support.

## Status

Scaffold repository for the initial product definition and implementation planning.
