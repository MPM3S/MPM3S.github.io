# FAQs

Answers to questions that come up often. Each answer links to the page that covers the topic in full. If your question is not here, see [Known issues](known_issues.md).

## Installing and running

### Which way should I install MPM3S?

On a PC that you have admin rights to, install [Julia and MPM3S](../GettingStarted/julia.md): it is the simplest route. On an HPC, use the [container](../GettingStarted/containers.md), which needs nothing installed. To run without installing anything on your own computer, use [Google Colab](../GettingStarted/cloud.md). [Install and run](../GettingStarted/install_and_run.md) compares the options.

### Why does downloading MPM3S ask for a password, or say `unauthorized`?

MPM3S.jl is a private repository for now, so `git clone` and the container downloads need a GitHub [token](https://github.com/settings/tokens) with `repo` and `read:packages` ticked. Give the token where a password is asked for. See the note at the top of [Julia (PC)](../GettingStarted/julia.md) or [Docker](../GettingStarted/docker.md).

### Why is the first run so slow?

The first time, `Pkg.instantiate()` downloads and installs MPM3S's dependencies, which can take several minutes; after that it returns straight away. Julia also compiles each function the first time it is used in a session, so the first analysis in a new session starts more slowly than the ones after it.

### Do I need a GPU?

No. `"GPU": "off"` runs the analysis on the CPU, using as many threads as Julia was started with (`julia -t 4` uses four). `"GPU": "on"` needs an NVIDIA GPU with CUDA, so it is not available on a Mac. See [GPU](../UsingTheSoftware/InputFormat/gpu.md).

### My HPC job stops with `… says "GPU": "on" but this is a CPU job`

The input file's `"GPU"` setting must match the job script: `"on"` for a GPU script, `"off"` for a CPU script. See [HPC troubleshooting](../GettingStarted/hpc_julia.md#troubleshooting).

## Input files

### What units and sign convention does MPM3S use?

SI units (metres, seconds, kilograms, pascals), with angles in degrees. **Stress is tension positive**, so compressive stresses are negative. Vectors are `[x, y, z]` with $z$ vertical. See *Conventions* on the [input format overview](../UsingTheSoftware/InputFormat/index.md#details).

### MPM3S cannot find my `.stl` file

Paths to `.stl` files in the input file are relative to the input file, not to the folder Julia is running in. The simplest set-up is to keep the `.stl` files in the same folder as the input file.

### I changed my `.stl` file, but the rigid body did not change

MPM3S meshes each `.stl` file once and saves the mesh in the file named by `"mesh cache"`, which later runs read instead. Delete the mesh cache file whenever the `.stl` file changes, so that the mesh is rebuilt. See [STL files](../UsingTheSoftware/InputFormat/rigid_bodies.md#stl-files).

### How do I switch off the line search?

`MPM3S.non_linear_solve("input_data.json"; line_search = false)` takes the full Newton-Raphson update every iteration. It is a keyword of the function, not a key of the input file.

## Results

### Why are the forces in `rigid_body.csv` smaller than expected?

The tutorials model only part of the problem, using its planes of symmetry. Multiply the forces by $2$ for a half model ([Tutorials 5](../TutorialProblems/Tutorial_5.md) and [6](../TutorialProblems/Tutorial_6.md)) and by $4$ for a quarter model ([Tutorial 3](../TutorialProblems/Tutorial_3.md)).

### Why do the output files start at `00002`?

Each output step is numbered by the step counter on the progress line, which starts at 1 and counts converged steps across the whole analysis. See [Output files](../UsingTheSoftware/InputFormat/output.md#output-files).

### What do `cuts` and `P2G-fail` mean on the progress line?

`cuts` counts steps that did not converge and were retried with half the increment. `P2G-fail`, shown in dynamic analyses, counts velocity projections that failed to converge. See [Reading the output](../TutorialProblems/Tutorial_1.md#reading-the-output).

### Why do some stresses read `-1.77e-12` instead of zero?

They are zero to round-off. Trailing digits such as `1.0000000000000004` are the exact binary value Julia stores, not an error.

### Which program should I use to view the results?

[ParaView](https://www.paraview.org/). [VisIt](https://visit-dav.github.io/visit-website/) also reads the `.vtu` and `.vtk` files, but the tutorials and support cover ParaView only. See [Viewing the output](../GettingStarted/viewing_output.md).
