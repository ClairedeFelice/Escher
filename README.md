# Escher
Escher: An interactive R Shiny web application for rapid drug combination synergy analysis and visualization (HSA, Bliss, Loewe models, etc.) from dose-response matrices. 

# Escher

**Escher: An interactive R Shiny web application for rapid drug combination synergy analysis and visualization (HSA, Bliss, Loewe models, etc.) from dose-response matrices.**

## Overview

**Escher** is an open-source, user-friendly R Shiny application designed for the rapid evaluation and visualization of drug combination synergy. By simply copying and pasting raw experimental dose-response data (typically expressed as percentage of control) directly into the interface, researchers can immediately compute, customize, and export synergy landscapes without coding skills or complex file reformatting.

### Key Features
* **Zero-code workflow:** Direct copy-paste input from spreadsheet software (e.g., Excel, GraphPad Prism), currently supporting 9×9 dose-response matrices.
* **Custom experimental metadata:** Easily specify the names of both tested compounds and define the concentration ranges across the entire matrix.
* **Dose-response visualization:** Automated single-agent dose-response curves for both compounds alongside color-coded combination response matrices.
* **Multi-model synergy scoring:** Automated calculation and interactive matrix visualization of **Highest Single Agent (HSA)**, **Bliss independence**, and **Loewe additivity** scores.
* **Built-in "Design" tab:** Customize plot aesthetics, color palettes, labels, and formatting directly inside the interface before exporting.
* **Publication-ready export:** Download high-resolution figures directly in **`.png`** and **`.jpg`** formats.

## Installation

### Prerequisites
Ensure you have **R** (version >= 4.0.0) installed on your system. You can download it from [CRAN](https://r-project.org).

### Dependencies
Open an R console (or RStudio) and install the required packages:

```r
install.packages(c("shiny","synergyfinder", "ggplot2", "dplyr","htmlwidgets", "plotly","stringr")) 
```

### Download Escher
Clone this repository or download it as a ZIP file:

```bash
git clone https://github.com
cd Escher
```

## Usage

1. Open R or RStudio and set your working directory to the `Escher` folder.
2. Launch the Shiny application (it will open directly into your navigator) :

```r
shiny::runApp()
```

3. **Configure compounds & concentrations:** Enter the names of **Drug 1** and **Drug 2**, and specify the tested concentrations for each axis of the 9×9 matrix.
4. **Input your data:** Copy your 9×9 dose-response matrix (percentage of control viability) from Excel or Prism and paste it directly into the Escher input box.
5. **Analyze synergy:** Select your reference model (**HSA**, **Bliss**, or **Loewe**) to compute synergy scores and view interactive landscapes.
6. **Customize in the "Design" tab:** Switch to the **Design** tab to adjust plot formatting, visual parameters, and styling.
7. **Export figures:** Download your customized plots directly in **`.png`** or **`.jpg`** format.

## Example Data

**Escher** comes with a pre-loaded example dataset (including compound names, concentration series, and a 9×9 viability matrix) directly built into the application. 

Upon launching the app, all outputs—single-agent dose-response curves, combination response matrices, and synergy landscapes (HSA, Bliss, and Loewe)—are immediately computed and displayed. Users can explore the **Design** tab and test figure exports right away, or simply overwrite the pre-filled fields with your own experimental values.


## Roadmap
* Support for arbitrary dose-response matrix dimensions (e.g., 6×6, 8×8, 10×10).
* Integration of the **Zero Interaction Potency (ZIP)** synergy model.

## Citation
If you use **Escher** in your research, please cite:
> [Claire de Félice], (2026). Escher: An interactive R Shiny web application for rapid drug combination synergy analysis and visualization. *bioRxiv*. [Lien DOI à ajouter après dépôt]

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
