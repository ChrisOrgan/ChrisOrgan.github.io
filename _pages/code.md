---
title: "Deep Time Biology Lab: Code"
layout: textlay
excerpt: "Deep Time Biology Lab: Code"
sitemap: false
permalink: /code/
---

# Code

We host our code on GitHub [here](https://github.com/ChrisOrgan). Code under active develop are in private repos, but please drop us an <a href="mailto:organ@montana.edu">email</a> if you are interested in testing or collaborating.

### Sci-Phy (Science with Phylogenies)

![]({{ site.url }}{{ site.baseurl }}/images/respic/sciphyMCMC.gif){: style="width: 400px; float: left; border: 20px"}

Sci-Phy is a python library for phylogenetic comparative analysis. Sci-Phy can read in standard phylogenetic formats like nexus and Newick, as well as strings and sets. The library can be used to manipulate sets of trees (e.g., a Bayesian posterior samples) and comparative data, conduct simulations, and create evolutionary models for categorical and numeric (continuous) data. It uses standard data science Python resources, like Pandas and NumPy, which can be scaled for high performance computing clusters using Dask. We are designing SciPhy to be developed by the computational biology community managed through GitHub under an MIT license. Sci-Phy is being developed in collaboration with [Andrew Meade](http://www.reading.ac.uk/biologicalsciences/about/staff/a-meade.aspx).

*The Sci-Phy logo to the left demonstrates a Bayesian MCMC sampler using [PyMC3](https://docs.pymc.io/) and [imcmc](https://github.com/ColCarroll/imcmc) (5 chains -- each chain is a different color, 8000 iterations).*

### Canopy

![]({{ site.url }}{{ site.baseurl }}/images/respic/Canopy.png){: style="width: 500px; float: right; border: 20px"}

[Canopy](https://github.com/ChrisOrgan/Canopy) is a desktop app for viewing, editing and publishing evolutionary trees. It opens the common tree formats (Newick, NEXUS and phyloXML) and lets you build a figure layer by layer. You can add tip labels, support values, clade highlights, heatmaps of trait data, a geologic timescale, or animal silhouettes fetched automatically from PhyloPic. You edit the tree by clicking and dragging: reroot it, rotate or collapse clades, move a clade by dropping it on another branch, or copy a clade from one tree to another. For Bayesian or bootstrap analyses, Canopy can step through every tree in a sample, overlay them as a DensiTree, and build consensus or maximum clade credibility trees with their support values. Clicking any node shows its species and their data, along with tree-shape measures such as the Colless index and γ. When the figure is ready, it exports at publication quality as TIFF, PNG, SVG or PDF, sized for journal columns. Canopy runs on Windows, macOS and Linux and was built in Rust with the help of Claude Code.

### Phloem

![]({{ site.url }}{{ site.baseurl }}/images/respic/Phloem.png){: style="width: 250px; float: left; border: 20px"}

[Phloem](https://github.com/ChrisOrgan/Phloem) is a fast, plain-text editor for comparative biological data, built in Rust with Claude Code, that runs on Windows, macOS and Linux and opens multi-gigabyte files in about a second or less. It shows a file either as text or as an alignment with one row per sequence, and changes in one view appear in the other. The text view offers tabs, find and replace across files, line and column editing, spell check, encoding conversion and syntax colors. The alignment view lets you edit, sort, rename, trim, and filter sequences. Phloem also has extensive support for NEXUS files and morphological data, including building matrices from scratch, labeling and recoding characters, annotating cells and managing sections such as SETS, TREES and MRBAYES. For analysis, it aligns sequences with Clustal Omega or PRANK, builds and displays neighbor-joining trees with DecentTree, and searches NCBI with BLAST. It also checks files for mistakes as you edit (linting) and converts among FASTA, FASTQ, PHYLIP, NEXUS, Clustal and GenBank.


