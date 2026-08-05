# chemflow-scperturb

A conditional generative model that predicts how a population of cells will respond (transcriptionally) to a small molecule it has never seen, using a pretrained chemical language model to represent the compound.


## The data

Primary: sci-Plex 3 (Srivatsan et al., Science 2020)

Three cancer cell lines: A549 (lung), K562 (CML), MCF7 (breast)
188 compounds × 4 doses (10 nM → 10 µM), plus vehicle controls
~650k cells total, single-cell RNA-seq, nuclear hashing multiplexed
I am getting the harmonized .h5ad from scPerturb (Peidli et al.) rather than raw GEO for ease of analysis.




## initialise repo
uv python install 3.13
uv venv --python 3.13
. .venv/bin/activate
uv sync --all-extras
pre-commit install --install-hooks -t pre-commit -t commit-msg


