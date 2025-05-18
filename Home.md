# Welcome to the ViralQuest wiki!

ViralQuest is a pipeline for viral identification and characterization in DNA and RNA samples, it uses a FASTA file of input (not FASTQ) and returns all the information about viral sequences in it. 

## Some of basiscs steps in ViralQuest

### Select viral sequences
You can use an FASTA file of an assembled sample of DNA or RNA and align all the sequences at once, but this step takes a lot of time, energy and computer processing. ViralQuest uses some strategies to select possible viral sequences in a sample to reduce time and increase efficiency in the process. This strategies are based in:

1) Sequence align - It's possible to align sequences with an small databases of viral proteins, like `RefSeq Viral Release`, to select all sequences with some similarity with viral proteins via BLASTx algothm;

2) Hidden Markov Models - Viral clusters that contain protein information of viral conserved regions. They are pre-created models that can be compared with aminoacid data to search some similiraty throught HMMER algorithm;

In summary, ViralQuest align the sequences to a minor database of viral characterized proteins and predict the possible Open Reading Frames (ORFs) and compare with HMM models that contain viral conserved regions. This two results combined can increase the efficient search of viral elements in a FASTA file. 