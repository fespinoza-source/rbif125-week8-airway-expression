# Tobacco exposure and airway gene expression after quitting

Fernando Espinoza · RBIF 125 · Week 8

How does lifetime smoking exposure relate to gene expression in the airways of former smokers? I expected people with more pack-years of exposure to have expression patterns closer to those of current smokers, even after accounting for age and time since quitting.

## Data and analysis

The notebook downloads the processed [GSE7895 series matrix](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE7895) from NCBI GEO. It contains 22,283 microarray probe sets from 104 bronchial samples. The original study is [Beane et al., Genome Biology (2007)](https://doi.org/10.1186/gb-2007-8-9-r201).

I used 52 current smokers and 21 never-smokers to select probe sets after adjusting for age. I kept those with a Benjamini–Hochberg adjusted p-value below 0.05 and at least a 1.5-fold expression difference. I standardized each selected probe set against these 73 samples and aligned the signs so higher scores indicate greater similarity to current smokers.

I used the remaining 31 former smokers to test the association between this score and pack-years, adjusting for age and log months since quitting. I used HC3 robust standard errors to calculate 95% confidence intervals. I repeated the model leaving out one participant at a time. Additional sensitivity checks examined the influence of low inter-array correlations and recent smoking cessation.

## Run the notebook

Download and extract this repository or clone it. From the directory containing this README, run the following commands with Conda installed.

```bash
conda env create -f environment.yml
conda activate rbif125-airway
python -m jupyterlab RBIF125_Week8_Final_Project.ipynb
```

Select the Python kernel for the environment and run all cells in order. A CPU is sufficient. The first run needs internet access. The notebook checks the cached file in `data/` on every run and downloads a replacement if needed. It stops if the new file fails the SHA256 check. The expected digest is shown below.

```
3192d4c72488c2f5fb93d9d1411f8d6745d0e063553a32f71cd81717b2b4d5d7
```

## Outputs and interpretation

The notebook writes two figures and six CSV files to `results/`. These include sample metadata, array quality checks, probe-level comparisons, participant scores, regression estimates and leave-one-out estimates.

I selected 183 probe sets. Among former smokers, the estimated score difference per 10 additional pack-years was −0.0345 (95% CI −0.0980 to 0.0291, p = 0.2756). The data did not support my predicted positive association. The interval allows for effects in either direction. Each person contributed one sample, so these results cannot establish how an individual’s gene expression changes after quitting.
