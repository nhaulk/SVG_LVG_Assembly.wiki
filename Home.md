This is going to serve as a lab notebook for the LVG/SVG genome assembly I've been working on. 

## 7/28/2025
Today I pushed all of the files from ISAAC to git. From this point on, I'm going to use this instead of onedrive to make tracking code significantly easier. 

Continuing on with the genome finalization, I'm now concatenating the mitochondrial dna with the scaffolds on LVG_p_noec

`cat /lustre/isaac24/scratch/nhaulk/Dlongi_genomes_USDA/LVG_Punaluu_Male/HiC_yahs_p/yahs/LVG_Male.p_ctg_yahsout_noec_scaffolds_final.fa /lustre/isaac24/scratch/nhaulk/Dlongi_genomes_USDA/LVG_Punaluu_Male/MT_p_noec/CM067966.1.fasta > Dlongi_UGA_Male_chr_unpl_mt.fasta`

Next I have to add a line above the mitochondrial contig using shell and the sed command to add a space after its name. The line length started at 3443909 and ended at 3443910. 

See commit 68e373f

## 7/30/2025

The first step is to compile the mitochondrial DNA contigs into a list and then remove any From what I can tell, the contig IDs file was already made and put into the mitochondrial DNA folder in raw data, called "contigs_ids.txt" so I'm sticking with that. I then created the files that contain the trash contigs which include the non-anthropoda contigs. 

Next I downloaded Fastaparser from https://github.com/sheinasim-USDA/FastaParser/blob/master/fastaparser.py (will need to be updated with my file paths tomorrow)

## 9/8/2025

I finally ran fastaparser and got this error: 

`Traceback (most recent call last):
  File "/lustre/isaac24/scratch/nhaulk/software/FastaParser/fastaparser.py", line 12, in <module>
    input_file = open(args.records, "r")
FileNotFoundError: [Errno 2] No such file or directory: '_mt_contigs.txt'`

I've changed the file paths to this: `python $SOFTWARE/FastaParser/fastaparser.py ${RAWDATA}.fasta ${RAWDATA}_trash.txt` and got `FileNotFoundError: [Errno 2] No such file or directory: '/lustre/isaac24/scratch/nhaulk/Dlongi_genomes_USDA/LVG_Punaluu_Male.fasta'`.

I think everything is now up to date but I'll have to connfirm tomorrow. 

See commit 236c4f6

## 9/16/2025 

debris.txt ends up empty which is slightly concerning but oh well. next I've added: 

`cat ${PREFIX}_trash_remaining.lengths >chr.lengths

cat ${PREFIX}_trash_remaining.lengths >unpl.lengths

cat ${PREFIX}_trash_remaining.lengths >mt.length`

to start creating a bed file for the eventual submission of chromosomes, the unplaced contigs, and the mitochondrial genome.

Kelsey chose to manually edit these file down ("which we will selectively delete rows in each to only contain chromosome contigs (chr.lengths), unplaced contigs (unpl.lengths), and the mitochondrial genome (mt.length)") which I don't like doing for reproducibility but I don't think I have much choice. That being said, I'm not sure what even needs to be changed or removed. I think we're going to have to pick a genome before we commit to doing the rest of these analysis. 

## 9/22/2025

Zane recommended using ragtag to organzie my genomes. I must've deleted the assembly to fasta format so I remade a chunk of code that doesn't convert them to dot in the process and then ran the conversion for each genome:

LVG_p_noec: 

`sbatch JuicetoDot.sh /lustre/isaac24/proj/UTK0312/nathaniel.haulk/Dlongi_genomes/LVGandSVG_Juicebox/LVG_juicebox_p/LVG_Male.p_ctg_noec.review_kac_07-11-25.assembly.assembly /lustre/isaac24/scratch/nhaulk/Dlongi_genomes_USDA/LVG_Punaluu_Male/HiC_yahs_p/LVG_Male.p_ctg_noec_converted.fasta LVG.p_noec.vs_NCBI

LVG_purged_noec: 

`sbatch JuicetoDot.sh /lustre/isaac24/proj/UTK0312/nathaniel.haulk/Dlongi_genomes/LVGandSVG_Juicebox/LVG_juicebox_files_purged/LVG_Male_primary_purged_noec.review_kac_07-10-25.assembly /lustre/isaac24/scratch/nhaulk/Dlongi_genomes_USDA/LVG_Punaluu_Male/HiC_yahs_purged/LVG_Male_primary_purged_noec_converted.fasta LVG.purged_noec.vs_NCBI`

SVG_p_noec: 

`sbatch JuicetoDot.sh /lustre/isaac24/proj/UTK0312/nathaniel.haulk/Dlongi_genomes/LVGandSVG_Juicebox/SVG_juicebox_p/SVG_Male.p_ctg_noec.review_kac_07-11-25.assembly.assembly /lustre/isaac24/scratch/nhaulk/Dlongi_genomes_USDA/SVG_Onekahakaha_Male/HiC_yahs_p/SVG_Male.p_ctg_noec_converted.fasta SVG.p_noec.vs_NCBI`

SVG_purged_noec: 

`sbatch JuicetoDot.sh /lustre/isaac24/proj/UTK0312/nathaniel.haulk/Dlongi_genomes/LVGandSVG_Juicebox/SVG_juicebox_purged/SVG_Male_primary_purged_noec.review_kac_07-10-25.assembly /lustre/isaac24/scratch/nhaulk/Dlongi_genomes_USDA/SVG_Onekahakaha_Male/HiC_yahs_purged/SVG_Male_primary_purged_noec_converted.fasta SVG.purged_noec.vs_NCBI`
