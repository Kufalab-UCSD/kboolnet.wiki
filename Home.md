Welcome to the kboolnet wiki! You'll find documentation for the various scripts and functions of the Kufareva Lab's `rxncon` pipeline here.

# What is kboolnet?
kboolnet is an R package and set of associated R and Python scripts created for the automated verification, validation, and visualization (VVV) of [rxncon](https://rxncon.org/) models.

## What is rxncon?
The [rxncon](https://rxncon.org/) formalism, developed by Marcus Krantz and Edda Klipp at Humboldt University, represents a signaling network as a bipartite directed graph of nodes of two types, states and reactions. State nodes represent the state of proteins at the domain/residue level. These states are connected to each other by reaction nodes, which represent uni- or bi-molecular transformations which consume a state(s) and produce another state(s). State nodes are also connected to reaction nodes by contingency edges, which indicate how a particular state regulates a reaction.

![image](https://user-images.githubusercontent.com/5355463/234135890-239d327b-7e0d-45f5-97af-12fdac8f64d4.png)

A rxncon model's specification consists of a list of reactions, a list of contingencies upon these reactions, a list of reaction types, and a list of modification types. These are typically encoded as spreadsheets in the Microsoft XLS/XLSX format; a simplified example of such a spreadsheet may be downloaded [here](https://github.com/Kufalab-UCSD/kboolnet/blob/master/inst/scripts/examples/CXCR4_toy/CXCR4_toy.xlsx).

## Where does kboolnet come in?

Once written, a rxncon model can be converted into an executable Boolean network. The kboolnet toolkit can be used to verify, validate, and visualize the behavior of these Boolean networks and the associated rxncon model. The toolkit also provides an interface with Google Drive, allowing for the cloud storage and collaborative editing of rxncon models.

![image](https://user-images.githubusercontent.com/5355463/234134603-7ead19b9-3242-4fcb-bf0c-85fe4dc53737.png)

### Verification
Verification is the process of ensuring a model is internally consistent and is carried out by the [[VerifyModel.R]] script. [[VerifyModel.R]] formal verifies a model by measuring both its ability to respond to repeated rounds of ligand treatment and the consistency between Boolean steady states representing the same biological state. 

### Validation
Validation is the process

### Visualization


# How do I install and use kboolnet?

## Installation

## Usage

# Who developed kboolnet?

The kboolnet package and associated scripts were developed by Willow Carretero Chavez, Marcus Krantz, Edda Klipp, and Irina Kufareva. Many thanks are given to Alexis Llona and other members of the Kufareva Lab for assistance in testing kboolnet.