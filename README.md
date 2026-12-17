# Lauching_CardamomOT

Contains the files needed to excecute CardamomOT on a distant Computing Centre

See https://cardamomot.readthedocs.io/en/latest/index.html to get the required CardamomOT scripts

The launch_cardaOT.sh script can be executed with "sbatch launch_cardaOT.sh" slurm command.

To simulate the KO of genes TCF4 and PLK1, execute with sbatch launch_cardaOT.sh TCF4 PLK1 (with perturb=1 in the CardaOT.py script)

The CardaOT.py script has to be carefully reviewed before use. It will execute the specified CardamomOT scripts, with the specified parameters.

Both scripts should be copied out of the Launching_Cardamom directory, since the CardaOT.py script will create dedicated folders in which to execute the specified CardamomOT scripts and store their results.
