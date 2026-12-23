# UCLA Biostat 203B Introduction to Data Science in R, Winter 2027

Course webpage for UCLA Biostat 203B (Intro. to Data Science in R)  
<https://ucla-biostat-203b.github.io/2027winter/>

[Syllabus](syllabus/syllabus.md) · [Lec 1 schedule](schedule/schedule-lec1.md) · [Lec 82 schedule](schedule/schedule-lec82.md)

## Reproduce the course materials

Brief instructions for reproducing the course materials are given below. For more detailed instructions, see [lab 1](https://ucla-biostat-203b.github.io/2027winter/labs/lab01/lab01.html).

To render the lecture materials (`qmd` files),  

1. Install R/RStudio, Quarto, Python, and Julia. 

2. Install the R packages required for the course. 

    ```r
    # in R terminal
    install.packages(read.csv("Docker/r_pkgs.txt", header = F)[[1]], repos = "https://cran.rstudio.com")
    ```
    
3. (Optional) Install the Python packages required for the course. More often than not, you have multiple versions of Python installed on your machine. Make sure you install the packages for the Python version that you use for this course. In RStudio, choose the Python version at `Tools` -> `Global Options` -> `Python`. 

    ```bash
    # in Bash terminal
    python -m pip install -r Docker/python_pkgs.txt
    ```

4. (Optional) Install the Julia packages required for the course. 

    ```julia
    # in Julia terminal
    using Pkg
    Pkg.add.(readlines("Docker/julia_pkgs.txt"));
    ```

## Local teaching data

The rendered lectures work without local datasets. To run the examples, download the sample files you need from the archived course materials. Save each in the location shown below. Create the subdirectories first if needed.

- [`slides/05-tidy/heights.csv`](https://raw.githubusercontent.com/ucla-biostat-203b/2026winter/3ea535a12e6e4278c64072f3161ad4918126f923/slides/05-tidy/heights.csv)
- [`slides/05-tidy/datasets.xls`](https://raw.githubusercontent.com/ucla-biostat-203b/2026winter/3ea535a12e6e4278c64072f3161ad4918126f923/slides/05-tidy/datasets.xls)
- [`slides/05-tidy/datasets.xlsx`](https://raw.githubusercontent.com/ucla-biostat-203b/2026winter/3ea535a12e6e4278c64072f3161ad4918126f923/slides/05-tidy/datasets.xlsx)
- [`slides/11-shiny/census-app/data/counties.rds`](https://raw.githubusercontent.com/ucla-biostat-203b/2026winter/3ea535a12e6e4278c64072f3161ad4918126f923/slides/11-shiny/census-app/data/counties.rds)
- [`slides/18-tidymodels/Heart.csv`](https://raw.githubusercontent.com/ucla-biostat-203b/2026winter/3ea535a12e6e4278c64072f3161ad4918126f923/slides/18-tidymodels/Heart.csv)

For the older neural network examples, also save `Heart.csv` in `slides/data/`. Keep credentialed MIMIC files outside the repository. Check rendered pages for personal paths, records, screenshots and credentials before publishing. Git ignore rules only apply to untracked files.

## Docker

Alternatively, you can use Docker to reproduce the course materials.

1. Install Docker Desktop.

2. In the `Docker` directory, create a local `.env` file and set `RSTUDIO_PASSWORD`. See [Run image](Docker/README.md#run-image) for optional local mounts.

3. Once the course image is available on Docker Hub, run the following commands. To build the image locally, follow the [Docker instructions](Docker/README.md) and use the tag `huazhou/ucla-biostat-203b-2027w`.

    ```bash
    docker pull huazhou/ucla-biostat-203b-2027w
    docker compose up
    ```

4. Open <http://localhost:8787> to use RStudio.
