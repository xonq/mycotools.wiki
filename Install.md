# Install

## Via conda

This guide uses miniconda3 as the environment manager; please reference their
[install and initialization
instructions](https://docs.conda.io/projects/miniconda/en/latest/). Mycotools is
also available in PyPi via `pip`, though external dependencies then need to be
installed manually.

Configure the channels:

```bash
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict
```

Create and activate the environment:

```bash
conda create -n mycotools mycotools
conda activate mycotools
mtdb -v
```

## Via container

This installation uses Singularity as the container manager. Docker also works,
though Singularity is recommended for its simplified integration with file
systems and its compatibility with HPCs. Fetch the latest pull tag for Mycotools
[here](https://quay.io/biocontainers/mycotools), then pull and initialize the
container:

```bash
singularity pull mycotools.sif docker://quay.io/biocontainers/mycotools:<TAG>
./mycotools.sif
```

---

# Update

Mycotools is in an advanced beta state with frequent updates. If you are having
trouble with analyses, update within your conda environment:

```bash
conda update mycotools
```

<img align="right" src="https://raw.githubusercontent.com/xonq/mycotools/master/misc/ablogo.png">

<br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />
