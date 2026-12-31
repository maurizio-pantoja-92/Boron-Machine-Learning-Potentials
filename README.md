# Potentials-B11-Active-Training-Final
The folder **pot18** contains a committee of 5 compiled NequIP models for B11 (boron 11), trained through active learning:
model123.nequip.pt2, 
model234.nequip.pt2, 
model345.nequip.pt2, 
model456.nequip.pt2, and 
model567.nequip.pt2

The final database from the active learning process is
**molecules.xyz**, which includes 6119 configurations.

The structures obtained by relaxing the geometries of 65 isomers of B11 using the potentials of the committee are stored in:
pot18-001-calc1.xyz, 
pot18-001-calc2.xyz, 
pot18-001-calc3.xyz, 
pot18-001-calc4.xyz, and
pot18-001-calc5.xyz. 
Each .xyz file contains 65 structures relaxed by a NequIP model of the committee.
