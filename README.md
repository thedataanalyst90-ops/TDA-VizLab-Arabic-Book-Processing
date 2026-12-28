# TDA VizLab — Arabic Book Processing

This is the new private repository for the TDA VizLab Arabic book-processing project.

## Complete project package

Download **TDA_VizLab_Repository_Package_V2.zip** from this repository and extract it. The archive contains the project source tree, Production Engine V1, tests, V1.2 templates, the active V4.1 skill, setup notes, and QA references.

The archive intentionally excludes customer books, customer Word deliverables, OCR dumps, customer-specific correction evidence, credentials, model weights, and local runtime data.

## Verified baseline

- Production Engine V1
- 428 automated tests passed in the packaging workspace
- Python 3.13.5 was used for that verification; Python 3.12 is the target runtime.
- Direct PDF Production V1 requires a usable PDF text layer and does not perform OCR.

## Integrity

SHA-256 of the package archive:

`609f0e4388464679857949c9dec9e0d1a0ed927fd410a12a512d4e959e140bc3`

The archive also contains `PACKAGE_MANIFEST.sha256` for file-level verification.

## First setup

See `docs/NEW_MACHINE_SETUP.md` inside the extracted package. Start with:

```bash
python setup-cloud.py core --test
python -m pytest -q
```

Do not modify the frozen Production Engine V1 in place. Follow `AGENTS.md` and the active project skill.
