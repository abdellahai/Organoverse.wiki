# Project Summary
The project aims to develop an AI-assisted workbench for plant mitochondrial and chloroplast genome assembly. It will utilize short-read sequencing data to perform quality assessments, identify closely related species from GenBank, and assemble genomes using advanced AI techniques. The tool will initially function as a command-line interface (CLI) application, structured into defined modules to facilitate testing and validation across various plant species.

# Project Module Description
1. **Quality Assessment Module**: Utilizes AI and k-mers for quality evaluation of short-read libraries.
2. **Reference Species Identification**: Retrieves and identifies closely related species from GenBank/RefSeq.
3. **K-mer Based Read Extraction and Assembly**: Extracts reads and assembles genomes using k-mer methods.
4. **AI-Powered Assembly Completion**: Polishes and completes genome assemblies using AI techniques.
5. **Evaluation and Comparison Module**: Compares assembled genomes against reference structures and sizes.

# Directory Tree
```
/workspace
├── uploads
│   ├── Author guidelines _ Bioinformatics _ Oxford Academic (1).pdf
│   ├── Author guidelines _ Bioinformatics _ Oxford Academic.pdf
│   ├── organoverse-project-recommendations (1).pdf
│   └── organoverse-project-recommendations.pdf
├── project_analysis.md
└── system_design.md
```

# File Description Inventory
- **Author guidelines _ Bioinformatics _ Oxford Academic (1).pdf**: Guidelines for manuscript preparation for publication.
- **organoverse-project-recommendations (1).pdf**: Recommendations for building the AI-assisted workbench.
- **project_analysis.md**: Structured report analyzing project requirements and constraints.
- **system_design.md**: Document detailing the software architecture and modular framework of the workbench.

# Technology Stack
- AI/ML/DL frameworks (specifics to be determined)
- Bioinformatics tools for genome assembly
- Programming languages (to be specified)

# Usage
1. **Install Dependencies**: Use package managers to install required libraries and frameworks.
2. **Build Project**: Compile the project using the appropriate build commands.
3. **Run CLI Tool**: Execute the command-line interface with specified parameters for species and read libraries.