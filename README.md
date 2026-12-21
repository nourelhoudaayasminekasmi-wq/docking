# Docking du larotrectinib et de ses analogues sur TRKA (fusion LMNA-NTRK1)

Projet universitaire : évaluation in silico de quatre analogues du larotrectinib sur TRKA (PDB 4AOJ).

## Logiciels
SwissDock (AutoDock Vina), UCSF ChimeraX, SwissADME.DockRMSD 

## Paramètres de docking
Boîte centrée en (90,58 ; 56,18 ; 25,89), taille 20 x 20 x 20 Å, exhaustivité 16.

## Dossiers
- TRKA_larotrectinib : docking de la référence
- analogue1_Nh2 : analogue 1 (OH remplacé par NH2)
- analogue2_Ch2OH : analogue 2 (OH remplacé par CH2OH)
- analogue4_Nh2_coeur : analogue 4 (NH2 sur le noyau pyrazolo-pyrimidine)
- analogue_methyl_difluorophenyl : analogue 5 (méthyle sur le noyau difluorophényle)
- AZ23_redocking : validation du protocole (redocking d’AZ-23, RMSD 0,697 Å)
- captures : captures d’écran

## Fichiers
- 4AOJ.pdb, TRKA_ORIGINAL.pdb : structures de départ
- TRKA_clean.pdb : cible préparée (chaîne A)
- AZ23.pdb, AZ23.mol2, V4Z_cristal.mol2, lig.mol2, pose1.* : fichiers du redocking
- swissadme.csv : prédictions pharmacocinétiques
- session_docking.cxs, session_analogue4.cxs : sessions ChimeraX

## SMILES

Larotrectinib (référence)
O[C@H]1CCN(C1)C(=O)Nc1cnn2c1nc(cc2)N1CCC[C@@H]1c1cc(F)ccc1F

Analogue 1 (OH remplacé par NH2)
N[C@H]1CCN(C1)C(=O)Nc1cnn2c1nc(cc2)N1CCC[C@@H]1c1cc(F)ccc1F

Analogue 2 (OH -> CH2OH)
OC[C@H]1CCN(C1)C(=O)Nc1cnn2c1nc(cc2)N1CCC[C@@H]1c1cc(F)ccc1F

Analogue 4 (NH2 sur le noyau pyrazolo-pyrimidine)
O[C@H]1CCN(C1)C(=O)Nc1c(N)nn2c1nc(cc2)N1CCC[C@@H]1c1cc(F)ccc1F

Analogue 5 (méthyle sur le noyau difluorophényle)
O[C@H]1CCN(C1)C(=O)Nc1cnn2c1nc(cc2)N1CCC[C@@H]1c1cc(F)c(C)cc1F


L’analogue 3 (diol) était prévu mais n’a pas été docké.
