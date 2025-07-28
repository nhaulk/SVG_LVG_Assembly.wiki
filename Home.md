This is going to serve as a lab notebook for the LVG/SVG genome assembly I've been working on. 

## 7/28/2025
Today I pushed all of the files from isaac to git. From this point on, I'm going to use this instead of onedrive to make tracking code significantly easier. 

Continuing on with the genome finalization, I'm now concatenating the mitochondrial dna with the scaffolds on LVG_p_noec

`cat /lustre/isaac24/scratch/nhaulk/Dlongi_genomes_USDA/LVG_Punaluu_Male/HiC_yahs_p/yahs/LVG_Male.p_ctg_yahsout_noec_scaffolds_final.fa /lustre/isaac24/scratch/nhaulk/Dlongi_genomes_USDA/LVG_Punaluu_Male/MT_p_noec/CM067966.1.fasta > Dlongi_UGA_Male_chr_unpl_mt.fasta`

Next I have to add a line above the mitochondrial contig using shell. The line length started at 3443909 and ended at 3443910. 