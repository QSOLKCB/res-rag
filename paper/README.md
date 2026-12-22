# Formalization build and review

## v1.1.0 preprint

[RES=RAG and the Coherent State Network Protocol: A Formal Architecture for Endogenous Stability in Human-Machine Systems](https://doi.org/10.6084/m9.figshare.35459704.v1)

The [Markdown manuscript](RES_RAG_CSNP_Formalization_v1.1.0.md) and
[bibliography](references.bib) belong to release `v1.1.0`. Figshare's `.v1`
identifies the first published version of the preprint on that platform.
See [the citation record](../CITATION.cff) for author order and the paper DOI.

## v1.0.0 archive

The archival source is
`RES_RAG_CSNP_Formalization_v1.0.0.tex`. The GitHub-readable edition is
`RES_RAG_CSNP_Formalization_v1.0.0.md`.

### Build

From this directory:

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error \
  RES_RAG_CSNP_Formalization_v1.0.0.tex
```

The build requires a standard TeX Live installation with `latexmk`, `bibtex`,
and the packages declared in the preamble.

## Protocol checks

The [companion software on Figshare](https://doi.org/10.6084/m9.figshare.35459848.v1)
includes the two verifiers, tests, schemas and example receipts.

From the repository root:

```sh
node --test protocol/tests/verify_receipt.test.mjs protocol/tests/verify_receipt_v1_1.test.mjs
node protocol/tools/verify_receipt.mjs \
  protocol/examples/csnp-receipt.example.json
node protocol/tools/verify_receipt_v1_1.mjs \
  protocol/examples/csnp-receipt-v1.1.0.example.json
```

## Archival review

Before a DOI deposit:

1. preserve the complete nine-person citation team recorded in
   `CONTRIBUTIONS.md` and `../CITATION.cff`;
2. add confirmed affiliations and ORCIDs without removing contributors whose
   identifiers are unavailable;
3. confirm author spelling and ordering, version, release date, and licenses;
4. the PDF is rebuilt from the tagged source;
5. the receipt example and tamper tests pass at the tag;
6. repository and archival checksums are recorded; and
7. a DOI is added to `CITATION.cff` only after it resolves.
