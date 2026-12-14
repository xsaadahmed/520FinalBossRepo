# CS 520 Final Project — Replication Package

This repository will contain the code and supporting files for reproducing the UMass Amherst CS 520 final project's analyses of the SpecMine dataset. It is the source for the ZIP archive that the team will submit to the TA.

## Project layout

`rq1/` through `rq4/` hold the code and reproducibility notes for each research question. As you add an analysis, include a README in its directory with the required runtime and dependencies, how to obtain the inputs, the commands to run from a fresh checkout, and the expected output files.

Obtain the source data from the [official SpecMine repository](https://github.com/shyamagarwal13/specmine-official). Record the release or snapshot your analysis uses. Keep credentials, private artifacts, caches, and local dataset downloads out of the repository.

## Package for submission

After the team has merged the final code and verified the reproduction steps from a fresh checkout, run this from the repository root on the submission commit:

```sh
git archive --format=zip --prefix=cs520-final-project/ --output=cs520-final-project.zip HEAD
```

The archive contains the files tracked in that commit. Open the ZIP and confirm that it includes the scripts, dependency files, instructions, and any inputs or outputs required for grading.
