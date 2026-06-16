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

`sbatch JtF.sh /lustre/isaac24/proj/UTK0312/nathaniel.haulk/projects/Dlongi_genomes/LVGandSVG_Juicebox/LVG_juicebox_p/LVG_Male.p_ctg_noec.review_kac_07-11-25.assembly.assembly /lustre/isaac24/scratch/nhaulk/Dlongi_genomes_USDA/LVG_Punaluu_Male/HiC_yahs_p/LVG_Male.p_ctg_noec_converted.fasta LVG.p_noec`

LVG_purged_noec: 

`sbatch JtF.sh /lustre/isaac24/proj/UTK0312/nathaniel.haulk/projects/Dlongi_genomes/LVGandSVG_Juicebox/LVG_juicebox_files_purged/LVG_Male_primary_purged_noec.review_kac_07-10-25.assembly /lustre/isaac24/scratch/nhaulk/Dlongi_genomes_USDA/LVG_Punaluu_Male/HiC_yahs_purged/LVG_Male_primary_purged_noec_converted.fasta LVG.purged_noec`

SVG_p_noec: 

`sbatch JtF.sh /lustre/isaac24/proj/UTK0312/nathaniel.haulk/projects/Dlongi_genomes/LVGandSVG_Juicebox/SVG_juicebox_p/SVG_Male.p_ctg_noec.review_kac_07-11-25.assembly.assembly /lustre/isaac24/scratch/nhaulk/Dlongi_genomes_USDA/SVG_Onekahakaha_Male/HiC_yahs_p/SVG_Male.p_ctg_noec_converted.fasta SVG.p_noec`

SVG_purged_noec: 

`sbatch JtF.sh /lustre/isaac24/proj/UTK0312/nathaniel.haulk/projects/Dlongi_genomes/LVGandSVG_Juicebox/SVG_juicebox_purged/SVG_Male_primary_purged_noec.review_kac_07-10-25.assembly /lustre/isaac24/scratch/nhaulk/Dlongi_genomes_USDA/SVG_Onekahakaha_Male/HiC_yahs_purged/SVG_Male_primary_purged_noec_converted.fasta SVG.purged_noec`

I then made ragtag.sh that runs ragtag on each converted fasta file using the NCBI genome as a reference. 

`sbatch ragtag.sh /lustre/isaac24/proj/UTK0312/nathaniel.haulk/projects/Dlongi_genomes/LVGandSVG_Juicebox/GCF_034640455.1_iyDiaLong2_genomic.fna /lustre/isaac24/proj/UTK0312/nathaniel.haulk/projects/Dlongi_genomes/JtoF_fasta/LVG.purged_noec.fasta`

and no fasta file was produced so I ran this using the original file:

LVG.purged_noec_ragtag

`sbatch ragtag.sh /lustre/isaac24/scratch/nhaulk/Dlongi_genomes_USDA/LVG_Punaluu_Male/HiC_yahs_purged/LVG_Male_primary_purged_noec_converted.fasta /lustre/isaac24/proj/UTK0312/nathaniel.haulk/projects/Dlongi_genomes/JtoF_fasta/LVG.purged_noec.fasta LVG.purged_noec_ragtag` 

and it worked. I then did the same for the rest of the files:

LVG.p:

`sbatch ragtag.sh /lustre/isaac24/scratch/nhaulk/Dlongi_genomes_USDA/LVG_Punaluu_Male/HiC_yahs_p/LVG_Male.p_ctg_noec_converted.fasta LVG.p_noec /lustre/isaac24/proj/UTK0312/nathaniel.haulk/projects/Dlongi_genomes/JtoF_fasta/LVG.p_noec.fasta LVG.p_noec_ragtag`

For whatever reason this one didnt work. 

SVG_purged: 

`sbatch ragtag.sh /lustre/isaac24/scratch/nhaulk/Dlongi_genomes_USDA/SVG_Onekahakaha_Male/HiC_yahs_purged/SVG_Male_primary_purged_noec_converted.fasta /lustre/isaac24/proj/UTK0312/nathaniel.haulk/projects/Dlongi_genomes/JtoF_fasta/SVG.purged_noec.fasta SVG.purged_noec_ragtag`

SVG_p

`sbatch ragtag.sh /lustre/isaac24/scratch/nhaulk/Dlongi_genomes_USDA/SVG_Onekahakaha_Male/HiC_yahs_p/SVG_Male.p_ctg_noec_converted.fasta SVG.p_noec /lustre/isaac24/proj/UTK0312/nathaniel.haulk/projects/Dlongi_genomes/JtoF_fasta/SVG.p_noec.fasta SVG.p_noec_ragtag`

And same thing this didn't work.

Ragtag may have been a bust tbh. It doesn't seem like it aligned things correctly since half of the files didn't work. it seems like its aligning our chunks with whatevers available in the file and since we can't compare to the ncbi file, idk what to compare. Here's the error: `RuntimeError: There are no useful alignments. Check output alignment files.`

## 9/30/2025

After talking with Sheina, she provided the code to arrange the bed files. I used:

`cat $OUTPUTDIR/${PREFIX}_chr.lengths | sort -k2,2 -nr | awk -v OFS='\t' 'BEGIN{sum=0}{sum+=1}{print $1, "0", $2, "Chromosome"sum" [organism = Diachasmimorpha longicaudata][isolate = KC_UGA_2023][location = chromosome][chromosome = " sum "]"}' >$OUTPUTDIR/${PREFIX}_chr.bed

cat $OUTPUTDIR/${PREFIX}_unpl.lengths | sort -k2,2 -nr | awk -v OFS='\t' 'BEGIN{sum=0}{sum+=1}{print $1, "0", $2, $1 " [organism = Diachasmimorpha longicaudata][isolate = KC_UGA_2023]"}' >$OUTPUTDIR/${PREFIX}_unpl.bed

cat $OUTPUTDIR/${PREFIX}_mt.length | awk -v OFS='\t' 'BEGIN{sum=0}{sum+=1}{print $1, "0", $2, "Mitochondria [organism = Diachasmimorpha longicaudata][isolate = KC_UGA_2023][location = mitochondrion][topology = circular][completeness = complete]"}' >$OUTPUTDIR/${PREFIX}_m$
`

to organize and rename the chromosomes. 

I ran this and compiled all three into one bed file using cat: `cat LVG_p_noec_chr.bed LVG_p_noec_unpl.bed LVG_p_noec_mt.bed >LVG_p_noec_chr_unpl_mt.bed `.

Unfortunately, now I need to find a way to translate instaASM-bedtools-getfasta-final...

10/1/2025

Time to assemble a script to use bedtools using: 

`infastaprefix="$1"
bedprefix="$2"
outfastaprefic="$3"

bedtools getfasta -nameOnly -fi ${infastaprefix}.fasta -bed ${bedprefix}.bed -fo ${outfastaprefix}.fasta`


sbatch bedtools-getfasta.sh LVG_p_noec_trash_remaining LVG_p_noec_chr_unpl_mt LVG_p_noec_chr_unpl_mt

This worked and now has led to two additional problems. One; I don't know how to go back and convert this into a juicebox file.

For now I created synteny.sh to try and align the fasta file with the ncbi file and keep getting this error: 

`terminate called after throwing an instance of 'std::runtime_error'
  what():  Unsupported format
/var/spool/slurm/spool/job4464227/slurm_script: line 27: 3591110 Aborted                 (core dumped) nucmer -p ${PREFIX} LVG_nucmer_ready_wrapped.fasta $NCBI_DATA`

Turns out the NCBI file had been overwritten somehow 👍. I tried a synteny_mm as well using minimap hence the additional file. I think that my syteny.sh is overwriting things in the original file so I may need to go back and rewrite everything later. It's gonna take about 3-4 hours to run the synteny program so I will wait till tomorrow to interpret. See the new syteny tab for graphs.

## 10/7/2025

I split the clean genome shell script into 4 different ones that focuses on splitting the files into their own file for each genome. This took forever as I kept messing up the file paths but eventually got everything together.

## 10/8/2025
I'm now going to manually go in and edit each of the 4 files as well as update synteny.sh to not overwrite the file. I first edited my chromosome order file to just take one input when running the script (the prefix for the files). I manually went in and edited each chr.lengths, mt.lengths, and unpl.lengths file. Then I ran each chr_order shell file: I.E. `sbatch chr_order_final.sh LVG_p_noec`. Next I rewrote the bedtools script to take just a prefix. So for example, running `sbatch bedtools-getfasta.sh LVG_p_noec` will produce the fasta file. 

Synteny.sh was rewritten to take the prefix and move files into a subfolder called dot, which is called as so: `sbatch synteny.sh LVG_p_noec`. Finally, I made LVG_SVG_synteny.sh that takes two inputs to compare SVG vs LVG. This runs as `LVG_SVG_synteny.sh LVG_p_noec SVG_p_noec`.

I will process the graphs in the morning. 

## 10/13/2025

Today was a bust. I spent 4 hours trying to set up an ideogram like seen in https://academic.oup.com/g3journal/article/13/8/jkad119/7198308#413066928. and just ran into the same error that the table could not be made regardless of what I did (Error in ideogram(karyotype = ref_kary, synteny = syn) : object 'temp_table' not found). See the 6 commits i made today to see what was happening. I'm giving up on this now and I'm just going to annotate differences in the dot plots. I don't even know if my genomes are correct at this point and I don't really have a way to confirm it either which is frustrating. The files themselves seem fine at the surface level, but I the dot plots look odd enough that something may be causing issues and I really don't know enough about this to explain one way or the other. At this point, I don't even know if I'm removing the right chromosomes from my bed files at this point. 

In the meantime I've at least cleaned up the dot graphs and reformatted the NCBI file to show 'chromosome 1, 2, ....". I also fixed the dot plot with the incorrect axis and at least added horizontal lines to the dot graphs.

## 10/14/2025


I reran all the dot plots and produced this beast 

<img width="600" height="300" alt="Screenshot 2025-10-14 at 2 11 09 PM" src="https://github.com/user-attachments/assets/5463a2c8-f4f0-43d5-bb2f-7568dba8bd01" />

I think when i renamed my chromosomes in the ncbi file, it added a space where it shouldn't I'm going in and fixing this now. Additionally, LVG purged didn't correct as it should so I'm going to rerunthis from scratch to ensure the ctg and chromosomes are labeled correctly.

## 10/20/2025

I'm retrying ragtag to see if it gives some sort of indication that thinks were scaffolded wrong when we sort by size. Just to start, we'll see what LVg_p does and how it compare. I went in and just manually added the file paths so all there is to do is:

`sbatch ragtag.sh`

Which will probably last until the evening.

10/21/2025

Ragtag worked and the alignments look so much better for these genomes:

LVG_purged:

<img width="1284" height="713" alt="image" src="https://github.com/user-attachments/assets/8592c741-c04f-45f0-8b9a-71d56b9f910d" />

LVG_p:

<img width="1289" height="711" alt="image" src="https://github.com/user-attachments/assets/73fda3ea-04d2-4f13-8f09-8e1840c44ef8" />

SVG_purged:

<img width="1295" height="716" alt="image" src="https://github.com/user-attachments/assets/68d97d51-b14f-4295-813d-7c8e7ef7d81e" />

SVG_p:

<img width="1306" height="734" alt="image" src="https://github.com/user-attachments/assets/eec82761-7cd7-4a16-b78b-782555e727e5" />

The two comparison graphs didn't correctly run for whatever reason so I'm rerunning those before bed. It's hard to confirm them also because everything has been renamed and I cant easily convert everything back into juicebox. Therefore I'm going to compare the original output before editing to see what they look like. 

### LVG Contig 14:

<img width="819" height="478" alt="image" src="https://github.com/user-attachments/assets/6fc51288-a872-4e87-9288-2884d92103e3" />


### SVG Chromosome 17: 

<img width="979" height="438" alt="image" src="https://github.com/user-attachments/assets/b630fa94-cd73-47d4-bb7e-c2df2c61d1f3" />

<img width="821" height="791" alt="image" src="https://github.com/user-attachments/assets/384e62f2-7953-4528-87a5-2e157c242e0e" />



The same thing seems to be true for the other set of fragments:

### LVG_p_ctg 15:

<img width="751" height="453" alt="image" src="https://github.com/user-attachments/assets/c2429472-e790-4196-b733-b6f45fe1dc64" />


### SVG_p_Chromosome 18:

<img width="739" height="737" alt="image" src="https://github.com/user-attachments/assets/36de33c0-9599-4e91-9223-0065d6c6098f" />


I'm not really sure how to interpret this or if I'm even grabbing the right chromosomes. There doesn't seem to be any obvious inversions I'm seeing here.

However, I can at least see why chromosome 20 isn't matching well

### SVG_p_chromosome 20:

<img width="1195" height="570" alt="image" src="https://github.com/user-attachments/assets/2a9f4a9e-0161-4dc4-8880-a539a9f7ffef" />

### LVG_p_chromsome 20: 

<img width="478" height="442" alt="image" src="https://github.com/user-attachments/assets/7e4a760c-8519-4e33-82e4-ade43f50fc09" />

Hopefully the SVG vs LVG graphs generate correctly overnight and I can paste them tomorrow 

## 10/23/2025

Ran the code overnight and got this error: `/var/spool/slurm/spool/job4564795/slurm_script: line 39: python: command not found`. I wasn't running my graphs in a conda environment with python, hence the error ;-;. Which is weird, I swear this is the env I always run the synteny stuff from, hence its name "synteny_env" I've removed the dead env and now am rerunning the comparison this morning on my genome_assembly env. 

## 10/27/2025

I did indeed not have the right chromsoomes. Changing the SVG chromosome I though was 18 did not change anything and instead changed a separate chromsome (edited jb graph on left):

<img width="156" height="87" alt="Screenshot 2025-10-27 at 12 56 56 PM" src="https://github.com/user-attachments/assets/d8df2317-4dd5-4866-a696-ee285abf1115" />
<img width="64" height="47" alt="Screenshot 2025-10-27 at 12 57 03 PM" src="https://github.com/user-attachments/assets/a59ce529-adea-487c-a733-ac217d20bb22" />

I'm gonna go back through and see if there's a way I messed the counting up. Otherwise I'm gonna have to figure out a way to compare these two. 

Trying new things, i edited chromosome 17 (scaffold 14) of SVG_p from this:

<img width="681" height="663" alt="Screenshot 2025-10-27 at 3 05 34 PM" src="https://github.com/user-attachments/assets/ef055ba7-de2c-40c1-b90a-64c9f03bc7a5" />

to this:

<img width="704" height="666" alt="Screenshot 2025-10-27 at 2 59 42 PM" src="https://github.com/user-attachments/assets/d7d85893-63c7-491b-98fe-32acc539c865" />

Which produced this change:

<img width="134" height="129" alt="image" src="https://github.com/user-attachments/assets/609a6fe4-f14b-4543-9e54-b6d5ef5f4fc7" />


The only difference being that changing the orientations just moved the two end pieces. The dot plot suggests I should rotate these two points but Juicebox has alot better contacts if I don't:

<img width="624" height="601" alt="Screenshot 2025-10-27 at 4 13 24 PM" src="https://github.com/user-attachments/assets/23677997-a99c-4cc0-a7ad-d4f7c6cccc2b" />

I'm going to rerun the dot plot to prove this is the change. Regardless 

I also redited 18 on the same file i changed 17 to see if that led to any additional change from this:

<img width="640" height="616" alt="Screenshot 2025-10-27 at 3 06 20 PM" src="https://github.com/user-attachments/assets/9d45040e-f13c-42aa-adfb-af441e34eb83" />

to this:

<img width="494" height="489" alt="Screenshot 2025-10-27 at 3 06 42 PM" src="https://github.com/user-attachments/assets/f931d20f-d055-4116-8772-fcffc2b4133e" />

Which i do not expect to have much change. This was very similar to the original change made. This produced the dot graph which seemingly has no difference from the previous other than the change of a few repeat sequences:

<img width="206" height="176" alt="Screenshot 2025-10-28 at 4 03 19 PM" src="https://github.com/user-attachments/assets/2d1bfa70-fbe4-4839-a0a7-8a56775c9b5f" />

Finally I tried rotating those two end pieces and got this:

<img width="134" height="129" alt="image" src="https://github.com/user-attachments/assets/c1ef41e5-6ed8-46dc-bb68-65f86f7d7f0a" />

## 11/4/2025

Time to rotate more chromosomes in juicebox! This time around I'll be continuing to try and figure out why things are weird. I'm going to start with rerotating Chromosomes and trying to see why we're seeing those weird inversions. All of these juicebox conversions are done with genome_final_jbtest.sh and manually editing the numbers after "test".

For reference, here's the **ORIGINAL DOT PLOT** comparing SVG_p with the NCBI graph:

<img width="406" height="289" alt="image" src="https://github.com/user-attachments/assets/b35dd06a-9890-45e5-be39-1b3800d84580" />

### Test 6: 

Continuing on with the test format I did last week, we start with 6. I'm going to start with the **UNEDITED CHROMOSOME 17**, pictured here:

<img width="664" height="650" alt="Screenshot 2025-11-04 at 9 54 49 AM" src="https://github.com/user-attachments/assets/f4bbeab5-ec4f-4452-9241-99a695b6ee4f" />

I then rotated just the two end pieces of the main body to produce this **EDITED CHROMOSOME 17**:

<img width="653" height="641" alt="Screenshot 2025-11-04 at 10 01 07 AM" src="https://github.com/user-attachments/assets/3e690ed6-18c7-4e53-9697-b249dc62ed76" />

I uploaded this as test 6.

This produced this dot plot:

<img width="1284" height="685" alt="Screenshot 2025-11-04 at 11 56 50 AM" src="https://github.com/user-attachments/assets/da397590-f531-4413-87f2-ff87f9e1be5d" />


### Test 7:
Now we're going to investigate the long green bar from contig 22 on the dot graph using the same file I edited for test 6. The juicebox graph for ctg 22 (chromosome 14) looks like this: 

<img width="719" height="721" alt="Screenshot 2025-11-04 at 10 06 26 AM" src="https://github.com/user-attachments/assets/0e0f171c-1d01-4c0d-b67a-124e7b98f1d9" />

I then edited the chromosome to this to see if that changed anything (I just rotated the top chunk).

<img width="712" height="722" alt="Screenshot 2025-11-04 at 10 09 13 AM" src="https://github.com/user-attachments/assets/9e82d075-b536-4318-ae8c-7e4c53dca419" />

The dot plot looks like this:

<img width="1293" height="653" alt="Screenshot 2025-11-04 at 11 57 44 AM" src="https://github.com/user-attachments/assets/e5edd421-8404-430a-bfcf-338de07942c8" />



### Test 8: 

Last test for submitting is trying to edit chromosome 18 to fix the inversions as well.

The original chromosome 18 looks like this:

<img width="587" height="585" alt="Screenshot 2025-11-04 at 10 17 19 AM" src="https://github.com/user-attachments/assets/66d84ccb-c77c-4d24-adad-af9d0194b93e" />

And Rotated both ends of the main body to look like this:

<img width="573" height="580" alt="Screenshot 2025-11-04 at 10 18 07 AM" src="https://github.com/user-attachments/assets/c7adf8fe-3e5c-4add-a90b-1ed002fca298" />

This produced a dot graph like this:

<img width="1296" height="693" alt="Screenshot 2025-11-04 at 11 58 15 AM" src="https://github.com/user-attachments/assets/ec598b1d-5c7d-44dd-b4f8-562faa9b84d1" />

### Test 9 

I seem to have fixed ctg 22 but now I need to figure out why the others aren't fixed. To start, looking at 17, I rotated the top part of the main chromosome and the unattached bit as well (but not the bottom!) to make this:

<img width="647" height="641" alt="Screenshot 2025-11-04 at 12 41 25 PM" src="https://github.com/user-attachments/assets/815385a5-ce88-4d76-9a80-ed75c5c5bdd6" />

No change on dot...

Additionally, I rotated the top two parts of 18 to now make this chromosome (so I didn't touch the body of it):

<img width="571" height="565" alt="Screenshot 2025-11-04 at 12 43 01 PM" src="https://github.com/user-attachments/assets/3d39dce6-96e4-48f7-9810-2b8d53b5be8a" />

Dot:
<img width="1302" height="692" alt="Screenshot 2025-11-04 at 1 42 51 PM" src="https://github.com/user-attachments/assets/96427e5c-9424-4c75-b818-08d45dabb418" />

### Test 10:

I've changed chromosome 18's body back to the original, except I've kept the very end piece rotated to see what happens:

<img width="575" height="574" alt="image" src="https://github.com/user-attachments/assets/b716dba5-b19c-4a44-9901-2b31d4e984e9" />

Fro chromosome 17, I did the same only rotating the very tips (I kept the big chunk rotated though).

This produced this dot graph for chromosome 17:

<img width="1285" height="691" alt="Screenshot 2025-11-04 at 3 53 23 PM" src="https://github.com/user-attachments/assets/1f9ad578-b767-418c-8174-138c60b46d55" />

And this for Chromosome 18:

<img width="1290" height="687" alt="Screenshot 2025-11-04 at 3 53 38 PM" src="https://github.com/user-attachments/assets/546d92f7-dbc0-4163-b7e5-da6c75a87eab" />

## 11/7/2025

I'm also going to try and compare chromosome 20 with minimap as we talked about. Directly comparing chromosome 20 to chromosome 20 with minimap has no actual contacts

`
GENOME1="/lustre/isaac24/proj/UTK0312/nathaniel.haulk/projects/Dlongi_genomes/LVG_p_noec_Clean_Genome/LVG_p_noec.fasta"
GENOME2="/lustre/isaac24/proj/UTK0312/nathaniel.haulk/projects/Dlongi_genomes/SVG_p_noec_Clean_Genome/SVG_p_noec.fasta"
CHR="chr20"

samtools faidx "$GENOME1" "$CHR" > LVG_chr20.fasta
samtools faidx "$GENOME2" "$CHR" > SVG_chr20.fasta

minimap2 -t 8 -cx asm5 LVG_chr20.fasta SVG_chr20.fasta > chr20_LVGvSVG.paf
`

I then did the same thing but only comparing the LVG chromosome 20 to the entirety of the SVG genome. No contacts ;-;

So finally I compared the SVG chr 20 to LVG's entire genome and got this error:

`Error: unable to open file or unable to determine types for file scaffold20_in_SVG_regions.txt`

which means it's not finding any contacts in my paf file (see 20_test.sh for the full code).

I'm Blasting this now to compare the chr 20 from SVG to all of LVG for potential hits. 


`# Extract the target scaffold (query)`

`samtools faidx "$GENOME2" "$CHR" > "$OUTDIR/${CHR}_SVG.fasta"`

`# Build BLAST databases`

`makeblastdb -in "$GENOME1" -dbtype nucl -out "$OUTDIR/LVG_db"`

`# Run BLAST`

`blastn -query "$OUTDIR/${CHR}_SVG.fasta" \`
       `-db "$OUTDIR/LVG_db" \`
       `-out "$OUTDIR/${CHR}_in_LVG.tsv" \`
       `-evalue 1e-10 \`
       `-outfmt 6 \`
       `-num_threads 8`

### NCBI Juicebox vs SVG

Adding a bunch of pictures is going to dirty things so I'm going just to stick to the main findings. Kelsey trashed several bits I think we include in our genome. Additionally, the only real difference I can find is a small inversion:

<img width="717" height="538" alt="Screenshot 2025-11-07 at 3 09 56 PM" src="https://github.com/user-attachments/assets/d83b790f-a4c5-4255-b520-af63defec305" />

Kelsey's chromosome:
<img width="749" height="735" alt="Screenshot 2025-11-07 at 3 19 28 PM" src="https://github.com/user-attachments/assets/d9fa6106-0a97-4cb2-a894-74bbb0a647ea" />

Mine:

<img width="739" height="735" alt="Screenshot 2025-11-07 at 3 20 05 PM" src="https://github.com/user-attachments/assets/54c1527c-ab62-4c7b-a156-fb731b698521" />

## 11/14/2025

I blasted the SVG Chromosome 20 to see what would happen. `head scaffold_20_in_LVG.tsv` produces this:

scaffold_20	scaffold_2	96.112	137747	5142	182	2627329	2764936	2764087	2901758	0.0	2.245e+05
scaffold_20	scaffold_2	96.110	137747	5143	184	2627329	2764936	2769443	2907112	0.0	2.245e+05
scaffold_20	scaffold_2	96.106	137747	5148	184	2627329	2764936	2769128	2906797	0.0	2.245e+05
scaffold_20	scaffold_2	96.104	137747	5150	185	2627329	2764936	2769758	2907427	0.0	2.244e+05
scaffold_20	scaffold_2	96.104	137746	5153	182	2627329	2764936	2767238	2904907	0.0	2.244e+05
scaffold_20	scaffold_2	96.103	137747	5152	185	2627329	2764936	2766923	2904592	0.0	2.244e+05
scaffold_20	scaffold_2	96.101	137746	5157	181	2627329	2764936	2767868	2905537	0.0	2.244e+05
scaffold_20	scaffold_2	96.099	137748	5158	183	2627329	2764936	2763456	2901128	0.0	2.244e+05
scaffold_20	scaffold_2	96.099	137746	5160	183	2627329	2764936	2766608	2904277	0.0	2.244e+05
scaffold_20	scaffold_2	96.096	137748	5161	184	2627329	2764936	2765347	2903018	0.0	2.244e+05

Seeming to indicate the highest %similarity is in scaffold 2. This makes sense (I think) as scaffold 1 and 2 are going to have the highest contact rate of any chromosomes due to size most likely.

running `cut -f2 scaffold_20_in_LVG.tsv | sort | uniq -c | sort -nr` confirms this. This line counts how many times each chromosome appears and sorts them numerically with the `sort -nr` command. This produces:

1689779 scaffold_1
1278067 scaffold_4
 795162 scaffold_5
 603303 scaffold_2
 543310 scaffold_14
 417437 scaffold_19
 366138 scaffold_28
 233982 scaffold_3
 205563 scaffold_12
 176179 scaffold_7
 169508 scaffold_16
 162120 scaffold_11
 154105 scaffold_23
 109903 scaffold_25
 103652 scaffold_21
  61467 scaffold_6
  58933 scaffold_38
  51235 scaffold_20
  40062 scaffold_10
...

Confirming it has the most hits to Chromosome 1.

To account for size, I ran this:

`awk '$3 >= 95 && $4 >= 5000 {`
`>   if($9<$10){print $2"\t"$9"\t"$10}`
`>   else{print $2"\t"$10"\t"$9}`
`> }' scaffold_20_in_LVG.tsv |`
`> sort -k1,1 -k2,2n |`
`> bedtools merge -i - -d 10000 |`
`> awk '{sum[$1]+=$3-$2} END {for (i in sum) print i, sum[i]}' |`
`> sort -k2,2nr`

Where awk filters out any lengths <95% similarity and <5000 bp. bedtools merges any overlapping intervals to remove excess hits. The total # of hits are then summarized producing this:


scaffold_21 1223670
scaffold_1 1016535
scaffold_2 991393
scaffold_3 925571
scaffold_5 765812
scaffold_11 625918
scaffold_16 600825
scaffold_28 559141
scaffold_12 398424
scaffold_20 390915
scaffold_14 389409
scaffold_23 341217
scaffold_38 308391

## 12/2/2025

I blasted the purged version of the genomes yesrerday to further investigate chromosome 20 and got 0 results. Cool. I'm gonna rerun this as I had the sensitivity thresholds pretty high (`-perc_identity 95` and `-evalue 1e-10`) on blast. Lowering the e-value to 1e-9 may speed things up slightly. I've also moved this job onto 2 cores on the campus partition to hopefully speed it up further

## 12/16/2025

I ran the juicebox files through ragtag to see what we get and there isn't anything. Looking back at the non ragtagged dot plots, lvg_purged scaffold 23 had a match to SVG_purged chromosome 20. They don't really match up though:

SVG_Chr20:

<img width="487" height="497" alt="image" src="https://github.com/user-attachments/assets/0852fa10-17cc-4069-8c02-ea339996affb" />


LVG_scaffold23:

<img width="542" height="537" alt="image" src="https://github.com/user-attachments/assets/053c24b4-531b-4572-9d09-fa4a5a997925" />

I ragtagged all of the genomes and compared them to the NCBI counterparts to see what would happen. 

LVG_purged:

<img width="1284" height="713" alt="image" src="https://github.com/user-attachments/assets/8592c741-c04f-45f0-8b9a-71d56b9f910d" />

LVG_p:

<img width="1289" height="711" alt="image" src="https://github.com/user-attachments/assets/73fda3ea-04d2-4f13-8f09-8e1840c44ef8" />

SVG_purged:

<img width="1295" height="716" alt="image" src="https://github.com/user-attachments/assets/68d97d51-b14f-4295-813d-7c8e7ef7d81e" />

SVG_p:

<img width="1306" height="734" alt="image" src="https://github.com/user-attachments/assets/eec82761-7cd7-4a16-b78b-782555e727e5" />

I'm ragtagging LVG in reference to SVG to see if I get any compariosn. I doubt it since they aren't super similar but maybe this will give us more insight. 

## 1/15/2026
[LVG_purged_sorted.tsv](https://github.com/user-attachments/files/24647421/LVG_purged_sorted.tsv)


[SVG_purged_sorted.tsv](https://github.com/user-attachments/files/24647426/SVG_purged_sorted.tsv)

## 2/3/2026

I rearranged chr20 on SVG to compare it to LVG to see what we get.

<img width="468" height="475" alt="image" src="https://github.com/user-attachments/assets/0b925ab7-f699-4315-ae8d-7d3d338e907e" />

Which produced nothing:

<img width="1304" height="663" alt="image" src="https://github.com/user-attachments/assets/a66f0827-eda0-4a72-85f9-341b4981bcaf" />

Running a BUSCO comparison gives me this

[Chromosome20_sorted.tsv](https://github.com/user-attachments/files/25103347/Chromosome20_sorted.tsv)

## 2/11/2026

Deleted the telomere:

<img width="311" height="302" alt="image" src="https://github.com/user-attachments/assets/22a846ab-49ed-4906-b67e-2065e008d921" />

Which produced this dot plot:

<img width="1288" height="683" alt="image" src="https://github.com/user-attachments/assets/075fa3f9-dc2b-48e6-b250-2696962497d3" />

So it doesn't seem like there is much in terms of changes when you delete the telomeres. 

## 3/14/2026

I sent Kelsey the files to be processed for any contaminants in the genome. It found a 20k Wolbachia chuck in LVG and a 10k Wolbachia chunk in SVG 

The LVG Wolbachia chunk had start position 1 and end position 21418 in chromosome 1 so I just edited the bed file to start chromosome 1 at 21418. 

The SVG chunk started at 16958091 and ended at 16967904. Conveniently enough, this is just the end of that chromosome so I manually shortened it that way.

## 3/15/2026

I went ahead and started the submission for both the genome and for the HiFi/HiC data. To start, I requested a aspera key on NCBI. This will be located in "/lustre/isaac24/proj/UTK0312/nathaniel.haulk/aspera_keys". I then need to upload these files to NCBI using: 

`ascp -i <path/to/key_file> -QT -l100m -k1 -d` `<path/to/folder/containing files>` `subasp@upload.ncbi.nlm.nih.gov:uploads/coffmanlab336_gmail.com_7GkH59R8`

I then moved all of our files to their own folder in /lustre/isaac24/proj/UTK0312/nathaniel.haulk/projects/Dlongi_genomes/Final_Submission_Files

So, updating this with our data, 

## MitoHifi

samtools faidx \
>     /lustre/isaac24/scratch/nhaulk/Dlongi_genomes_USDA/LVG_Punaluu_Male/MT_purged_noec/LVG_Male_primary_purged_noec.fasta \
>     "ctg00000054.1:29080-45351" > candidate_mito.fasta

to get the best strands.

Then 

makeblastdb -in CM067966.1.fasta -dbtype nucl -out CM067966_db

blastn -query candidate_mito.fasta \
    -db CM067966_db \
    -outfmt "6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore" \
    -out candidate_vs_reference.txt

cat candidate_vs_reference.txt

to confirm giving:

ctg00000054.1:29080-45351       CM067966.1      97.847  11428   83      90      4916    16272   16257   4922    0.0     19590
ctg00000054.1:29080-45351       CM067966.1      99.858  4915    1       2       1       4915    4909    1       0.0     9033


## 6/16/26

We're trying to figure out today why a few chunks didn't align correctly on genespace:

<img width="1776" height="652" alt="image" src="https://github.com/user-attachments/assets/fae2caf7-fb1f-44b8-90f4-e1ebfdfb65c9" />

### Test 1

I started by moving the tiny red dot in this trash chunk:

<img width="198" height="200" alt="image" src="https://github.com/user-attachments/assets/4b538a5a-a149-4eb2-ab0c-e14c4e0c701c" />

to our scaffold 3:

<img width="520" height="344" alt="image" src="https://github.com/user-attachments/assets/b2240046-8a01-4a7f-aec3-330b9c16c936" />


The next thing i did was move scaffold 52: 

<img width="86" height="95" alt="image" src="https://github.com/user-attachments/assets/d892cbc4-628d-48a9-8c99-883c75b0e8d4" />


into chromosome 7. Multiple chunks are matching with 7, but this one showed the highest contact.

Next, I moved scaffold 53 into into chromsome 9.

The only chunk left with any contact to 16 is this (scaffold 49): 

<img width="37" height="38" alt="image" src="https://github.com/user-attachments/assets/8c589a71-662b-4ddc-9924-6132ad1d1aca" />

### Test 2

Next, I tried moving this chunk(scaffold 49):

<img width="43" height="44" alt="image" src="https://github.com/user-attachments/assets/67a252d1-a05a-4e18-b6c1-21a92cb53795" />


 to chromosome 7 as that has the best match. I also cut the empty space down to be just the red portion. 

 