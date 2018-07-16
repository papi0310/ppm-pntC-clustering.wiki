Welcome to the ppm-pntC-clustering wiki!

Here is a general guide to the order in which to run scripts for the basic processes involved in my thesis. 

Please note, certain scripts require the modification of util.py, which contains several processes that are repeated throughout and thus referred to in various other scripts. When you open any particular script, you will see near the top whether it uses util.py (it will state somewhere "from util import *"). It will be necessary to open the script, read what inputs are required (and possibly will need to be changed in script) before running. Mainly, this is the case for specifying the database (SETNAME = 'Complete', 'Contig', or 'Scaffold'). But also, you may also have to change the HMM_FILE (if using HMMs that are not based off ppm/pntC).  

Attached in this wiki will also include the NR_Genome_list (separately for complete, contig, and scaffold) which is also referred to many times. If working in Dr. Gabo Moreno-Hagelsieb's lab, most of these scripts and files will be available in /Vagabundo/monica/notes/virtual_env. Other useful directories include /Vagabundo/monica/Proteins where HMMER was run to retrieve the initial HMMs and also /Vagabundo/monica/temp/ which contains various folders with outputs from process_hmmscan.py (hmmscan output files containing homologs to our HMMs of interest). Also included are original fasta sequences used as input (licA.faa, licB.faa, Cj1418.faa, PngC.faa and PEP-mutase.faa). Any questions please write to monicapapinski@hotmail.com

Additional note: Some scripts require to be run with a pandas module. You will recognize this because the following error will arise - "ImportError: No module named pandas". To solve this, run the following command: source bin/activate. Then run the script and there will be no problems!!

1. Run HMMER to identify a set of Hidden Markov Models (HMMs) that are representative for my gene(s) of interest by using fasta sequences as the input. 

There are a set of tools available through HMMER to run in command line (hmmscan, hmmfetch, hmmpress) that allow me to (a) identify HMMs and (b) compile them all together in one file (as there may be more than one matching HMM) and (c) format it in such a way where I can scan for homologs to match my HMMs. This is also possible to be run simultaneously for multiple genes at the same time. In my thesis, licA, licB, licC, ppm, and cj1418 sequences were retrieved and inputted into HMMER to identify corresponding HMM matches and put together into one file so all matching homologs could be located (to be filtered later on)

**hmmscan --domtblout [output_filename] --cut_ga [hmmdb] [seqfile]**
This scans for HMMs in the Pfam database for matches to your sequences file.

--domtblout puts the file in a table format;
--cut_ga uses gathering bit scores to set the threshold;
hmmdb is the database that needs to be specified (/research/gmh/GENOME_DB/Xfam/Pfam-A.hmm);
seqfile is the .faa file (with your fasta sequences) that must also be specified

**hmmfetch -f [hmmdb] [listofHMMs] > [output_filename]**
This retrieves all the HMMs and compiles them in a file. You will need to create a file with a list of PFAM identifiers that you want included (which will be included in the previous output file). Specifically, open the output file from the previous step, see what PFAM identifiers you want to include and compile them all in a list (example is cluster_list in /Vagabundo/monica/Proteins). 

**hmmpress [output_filename]**
This is a necessary step to be able to run the file you created from the step before with its list of HMMs to search for matching homologs. You are running hmmpress on the output filename from the last step.

2. Run process_hmmscan.py to find homologs from complete, contig, and scaffold genome databases for your given HMMs (change the SETNAME, TEMP_PATH, OUTPUT_DIR as necessary). The output matches (files ending in .out) go to a previously named folder (temp/ppm+pngc/CUTGA-OUT-{}). It is not yet filtered at this point, except for an e-value threshold of --cut_ga. You will need to open util.py and change the HMM_FILE to be the output_filename from hmmpress. Please keep in mind for the remainder of the scripts, you may need to change PPM_MATCH_LIST and PNGC_MATCH_LIST to be your two genes of interest. These are the default in my scripts, so remember to check this if you want them any different!!

**python process_hmmscan.py**

3. Run filter_empties.py to remove any outputs files that are empty (no matches). Change the OUTPUTPATH as necessary. 

**python filter_empties.py**

4. Run sort_matches.py to retrieve three lists. This sorts the results into matches to pntC, ppm, and to both. These are found in /monica/Proteins/70lists directory.

**python sort_matches.py**

5. Run filter_matchlength.py to filter for results that share >70% alignment to HMMs, so that we have a significant part of the HMM being matched with. A folder must be created and named for these results (temp/ppm+pngc/70-CUTGA-OUT-{}). The “both” match list created from the step prior must be moved into the working directory.

**python filter_matchlength.py**

6. Run compile_cluster_fasta_from_out.py to retrieve fasta sequences for our genes of interest by using the corresponding gene and genome identifiers from HMMER outputs generated and stored in (temp/ppm+pngc/70-CUTGA-OUT-{})folders.

**python compile_cluster_fasta_from_out.py [outfile_path] [fasta_path] > [output_filename]**

outfile_path is the 70% filtered hmmscan output results folder (/temp/ppm+pngc/70-CUTGA-out-{})
fasta_path is the folder containing fasta sequences for either complete, contig, or scaffold genomes (/research/gmh/GENOME_DB/faa-{})

7. Run nr_gcf_seq_check.py if you would like these sequences to be filtered to only include non-redundant genomes.

**python nr_gcf_seq_check.py [NR_genome_list] [sequences_file_with_gcf] [output_filename]**

8. Run file_motif_check.py in order to scan ppm sequences file for EDKXXXXXNS motif.

**python file_motif_check.py [sequences_file] [output_filename]**

9. Run protein_distances_no_ppm.py to retrieve distances between unique pairs of our genes of interest. Gene identifiers are identified from hmmscan output files (temp/ppm+pngc/70-CUTGA-OUT-{}) and used to locate the gene position in genome files (/research/gmh/GENOME_DB/gff-{}).

**python protein_distances.py > [output_filename]**

10. Run python filter_closest.py to retrieve shortest distances between unique pairs that are ≤ 10 genes apart. You will need to add “#” to the first line of the distances file before running this script.

**python filter_closest.py [protein_distances_file] [output_filename]**

11. Run python filter_no_closest.py to retrieve all the distances that are ≤ 10 genes apart. This is without filtering for the closest match in each pair. 

**python filter_no_closest.py [protein_distances_file] [output_filename]**

12. Run ppm_gcf_wp_check_distances.py in order to filter out any ppm without the ppm motif (cross-referencing with the sequences file previously filtered for ppm containing the motif).

**python ppm_gcf_wp_check_distances.py [sequences_file_with_gcf] [filter_closest_file] [output_filename]**

13. Run nr_distances.py in order to filter the distances file created as output from filter_closest.py for non-redundant genomes.

**python nr_distances.py [NR_Genome_list] [filter_closest_file] [output_filename]**

14. Run functions.py in order to retrieve corresponding Pfams for the genes in our neighbourhood using our distance file. We use the distances file in order to establish the pairs of genes we would like included in our neighbourhoods (in our case, ppm and pntC that are no more than 10 genes apart). The gene identifiers from our distances file are used to determine their position in the genome (/research/gmh/GENOME_DB/gff-{}) and genes in between our two genes of interest, and around our two genes of interest are included in our neighbourhood. The boundaries to include on either side of the two genes may be specified (in our case, 10 genes on either side).

**python functions.py [filter_closest_distances_file] --dist 10 --fill_between > [output_filename]**

15. Run functions_nr_check.py to filter the functions file to only include neighbourhoods of non-redundant genomes.

**python function_nr_check.py [NR_Genomes_list] [functions_output_file] [output_filename]**

16. Run function_frequency_pngc_ppm_all_genome.py to calculate Jaccard coefficients (or distances) based on the functions output file. There are two outputs: (1) a sorted list of Jaccard coefficients (or distances) and (2) a file showing the Pfam family frequency and list of retrieved Pfam families for each neighbourhood. Alternatively, function_frequency_pngc_ppm.py can be run if you would like only non-redundant genomes to be considered.

**python function_frequency_pngc_ppm_all_genome.py [functions_output_file]**

17. Run function_matrix_all_genome.py to create a Jaccard matrix (based on Jaccard distances). There are two output files to this program: (1) a Jaccard matrix of distances, (2) a table showing the intersection, union, and calculation of Jaccard distances for each neighbourhood set. Alternatively, function_matrix.py can be run if you would like only non-redundant genomes to be considered.

**python function_matrix_all_genome.py [functions_output_file]**

18. Run cluster-tri_sign.R which uses the Jaccard matrix to cluster the neighbourhoods based on Jaccard distances into a Newick format tree.
