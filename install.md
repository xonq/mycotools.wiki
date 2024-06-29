# INSTALL

The installation guide will use miniconda3 as the environment manager. Please
reference their [install and initialization
instructions](https://docs.conda.io/projects/miniconda/en/latest/). Mycotools
is also available in PyPi via `pip`, though
external dependencies need to be installed manually.

```bash
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict
```

```bash
conda create -n mycotools mycotools
conda activate mycotools
mtdb -d
```

# UPDATE
Mycotools is currently in an advanced beta state with frequent updates. It is
recommended to run the following in your conda environment if you are having
trouble with analyses:

```bash
conda update mycotools
```

<br /><br /><br />

<img align="right" src="https://gitlab.com/xonq/mycotools/-/raw/master/misc/ablogo.png">

<br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />
