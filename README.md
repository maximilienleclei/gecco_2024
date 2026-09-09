# Generational Information Transfer with Neuroevolution on Control Tasks

This repository packages the GECCO 2024 paper **Generational Information Transfer with Neuroevolution on Control Tasks**, its LaTeX source, and metadata for the preserved experiment container.

The implementation is in the [`gen_transfer` branch of Cneuromax](https://codeberg.org/maximilienleclei/cneuromax/src/branch/gen_transfer).

## Contents

- [`document.pdf`](document.pdf): the paper built from the bundled source.
- [`document_source/`](document_source/): the paper's TeX source, bibliography, results figure, and required ACM class and bibliography style. Unused Overleaf template files have been omitted.
- [`containers/cneuromax-gen_transfer.json`](containers/cneuromax-gen_transfer.json): the saved Podman image metadata, including the image ID, registry digest, configuration, and platform.
- [`containers/cneuromax-gen_transfer.tar.gz.sha256`](containers/cneuromax-gen_transfer.tar.gz.sha256): the SHA-256 checksum for the preserved container archive.

## Preserved container

The archive `containers/cneuromax-gen_transfer.tar.gz` contains the `docker.io/cneuromod/cneuromax:gen_transfer` image in Docker archive format, compressed with gzip level 9. It is **11,100,087,698 bytes** (about 11.1 GB), for **Linux x86-64 (`linux/amd64`)**.

The archive is stored separately on Dropbox and is ignored by Git. Cloning this repository does not download it. [Download the container archive from Dropbox](https://www.dropbox.com/scl/fi/l1z6uhokrpflhq2tjx6wv/cneuromax-gen_transfer.tar.gz?rlkey=40tptoucdirg8d58nyzt8k0sd&st=za7ggvfa&dl=1).

Place the downloaded archive in `containers/`, then verify and load it:

```bash
cd containers
sha256sum -c cneuromax-gen_transfer.tar.gz.sha256
podman load -i cneuromax-gen_transfer.tar.gz
```

The archive can also be loaded using `docker load -i cneuromax-gen_transfer.tar.gz`.

Recorded image identity:

- Registry digest: `sha256:b31d3572e1a67c5c5f45bed4fc10297519fa7ee7f94b400a1528f1d2555f8248`
- Image ID: `sha256:68ab797982a9ca8f5a4fa6b1ccf351efc988a7ac2e4d02485f248179f08bf02e`
- Archive SHA-256: `cae3b7445fb0ebfd4f6c996f661707e714f3b50c9cd5579d4077deac4d347cc3`

For experiment setup and execution, see the [Cneuromax `gen_transfer` source](https://codeberg.org/maximilienleclei/cneuromax/src/branch/gen_transfer).

## Building the paper

With a LaTeX installation providing the ACM class dependencies, run from this repository:

```bash
cd document_source
pdflatex paper.tex
bibtex paper
pdflatex paper.tex
pdflatex paper.tex
cp paper.pdf ../document.pdf
```

The bundled ACM class loads `hyperref` before `hyperxmp` for compatibility with current TeX installations. The paper explicitly selects the `sigconf` layout and T1 font encoding. The prebuilt PDF uses the local TeX installation's fallback fonts; install the Libertine, Inconsolata, and New TX font packages to reproduce the original ACM fonts.
