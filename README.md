------------------------------------------------------------------------

editor_options: markdown: wrap: 72 ---

# Evolutionary rescue under the influence of habitat fragmentation

## THEE Research Practical 2026

**Authors:** Jan Leuenberger & Safeeya Ramis\
**Date:** November 06, 2026

### Overview

This project analyzes the probability of evolutionary rescue under habitat fragmentation and was conducted as part of the Theoretical Research Practical at the University of Bern.

In this scenario, the main habitat, containing a population with wild-type allele and a beneficial mutant allele will be divided into two separate habitats at a certain time point. The simulations are then used to assess whether the populations in the new habitats will experience evolutionary rescue, and also whether only one or both of the habitats will be rescued.

The Base code for this project was provided by the [banklab](https://github.com/banklab/THEErp2025).

### Main Questions

The main questions we want to answer regarding evolutionary rescue under habitat fragmentation are:

- Is evolutionary rescue possible in fragmented habitats if the habitats are separated at a certain time point after the ER processes have already begun?

  - How does the timing of habitat fragmentation affect evolutionary rescue?

  - How does the size of the habitats affect evolutionary rescue?

  - What impact does the distribution of individuals across habitats have on evolutionary rescue?

  - What would happen if migration between the isolated fragmented habitats were possible?

### Variables & Parameters

Following you will find a table containing the most important variables and parameters used in our model:

**Taken from the base model:**

| Name | Meaning |
|------------------------------------|------------------------------------|
| `N_a`, `N_A` | current size of the wild-type / mutant population (change over time) |
| `N_init_a`, `N_init_A` | initial sizes of wild type (positive integer) and mutant (non-negative integer) |
| `decay_rate` | detrimental effect of the environment on the wild type (\> 0 so that extinction is possible) |
| `sel_coeff` | selective advantage of the mutant (should be \> `decay_rate` to allow rescue) |
| `mut_rate` | mutation rate from wild type to mutant (\> 0 and small) |
| `t_max` | maximum number of generations simulated (a setting, not a model parameter) |

**Added to expand the model:**

| Name | Meaning |
|------------------------------------|------------------------------------|
| `split_time` | generation at which the fragmentation happens (integer \> 0) |
| `habitat_prop` | defining size of the new habitat B and therefore also it's carrying capacity (between 0 and 1); habitat C gets `1 - habitat_prop` |
| `split_ratio` | probability with which each individual is assigned to habitat B at the split (between 0 and 1): habitat C gets `1 - split_ratio` |
| `K` | carrying capacity of the original (unsplit) habitat; limits growth and is divided among B and C in the same proportions as the habitat size |
| `migrate` | migration rate: (between 0 and 1) with which each individual moves to the other habitat in every generation after the split. |

### Packages needed...
To run the code, the following packages are required.

\- ggplot2

\- tidyr

\- dplyr

If they have not been installed yet, you can do this as follows by using the command `install.packages(...)`:

\- `install.packages("ggplot2")`

\- `install.packages("tidyr")`

\- `install.packages("dplyr")`

## ...to create a pdf

Our Markdown is theoretically intended to be knitted in the HTML version. However, if you still want the report to be displayed in PDF format, you'll need to install the LaTeX version as well.
You can do this by installing package tinitex:

\- `install.packages("tinytex")`

Please note that this project was created with the R version 4.5.2 (2025-10-31 ucrt), which might be needed to run the code properly.

### Files and functions
To provide an overview of the various files in the repository, they are briefly listed and explained below:

| Name | Meaning |
|------------------------------------|------------------------------------|
| `.gitignore` | Files which are not needed and not important for the project, they can be ignored. |
| `.Rhistory` | Files which are needed for RStudio, but they can be ignored, because they don't have report relevant informations in it. |
| `Base Model.Rmd` | Base model provided from the [banklab](https://github.com/banklab/THEErp2025) which can be knitted to get an .html or .pdf format of it. |
| `README.md` | Md file creating this explanation for the repository. |
| `THEE_fragmentation.Rmd` | The report notebook of our project which runs the simulations and include the actual code used for the project. |
| `THEE_fragmentation.pdf` | The knitted pdf version of our report. |
| `THEE_fragmentation.html` | The knitted html version of our report. |
| `AI promts.docx` | This file should give transparency of the use of AI during our project, showing all the AI prompts. |
| `Habitat fragmentation.pptx` | Might be not uploaded yet, but will show the final presentation for the project. |

### Structure overview of the code

The report notebook is broadly organized into the following sections:

- Title
- Authors
- Abstract
- Introduction
- Model & Methods
- Results
- Discussion
- Appendix
- References

The actual code can be found in the Model & Methods section and contains five code sections:

1\. Reproducibility & Libraries (one chunk)

2.\ Calculations for one generation of the population (one chunk)

3\. Trajectory of the population over time (one chunk)

4\. Plots showing the trajectory of the population (two separate chunks)

5\. Analysis with varying model parameters (seven separate chunks)

#### Note that we use code folding in our Markdown! To see the code in the html, please press "Show".

### Help

For further questions and explanations you are welcome to contact the authors via e-mail:

- [safeeya.mohamedramis\@students.unibe.ch](mailto:safeeya.mohamedramis@students.unibe.ch){.email}
- [jan.leuenberger1\@students.unibe.ch](mailto:jan.leuenberger1@students.unibe.ch){.email}
