# Welcome to the PxlSkimmer wiki!

## using the skimmer

### Preparing your skimlist
The basic starting point for each skim is a simple text file with one datasetpath. You may find
your samples using the [CMS Data Aggregation Service](https://cmsweb.cern.ch/das/).

The next step is to prepare your list using the script parseSampleList, which is located in the TAPAS/tools3a repository.

**Example:**

Suppose you want to skim a list of datasetpaths for 50ns data using the config file mc_SP14_miniAOD_cfg.py for 13TeV and add a 50ns tag to the output file names.

`parseSampleList.py firstSkim50ns.txt -c mc_SP14_miniAOD_cfg.py -e 13 -t -p 50ns`

### Submitting jobs to the GRID with music_crab3

