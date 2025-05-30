## CaRAS Graphical Overview

<p align="center">
<img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/caras_workflow_guide.png>
</p>

<br>

## Detailed Explanation of Steps and Methodology Used
1. <b>Acquisition of raw sequencing files.</b> CaRAS can directly process the output files of sequencing instruments. Files may be in FASTQ, or compressed FASTQ (.gz) format. CaRAS can also process aligned reads in BAM format. Reads may be single or paired ends. Background control is recommended but not compulsory for CaRAS.

2. <b>Sample recognition and registration.</b> Performed by the main script. Each input sample is registered into the system and given a new name according to their sample category (ChIP or background control), replicate number, and whether it’s the first or second read file (in case of paired end sequencing data). Afterwards, their formats and compression status is recognized and processed into gun-zipped FASTQ as necessary.

3. <b>Generation of multiple modular scripts.</b> Each process in CaRAS is executed from individual scripts generated. This was an intentional design decision as it allows for easy access for modifications of any step within the pipeline without having to drudge through the trenches of someone else’s wall of codes.

    <b>How does it look like?</b> After this step is done, which is practically the end of your CaRAS processes if you don’t use the --run flag to run the pipeline immediately, you can see within your designated output directory a single folder named based on your --setname:

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_1.png>  

    The left figure shows a dataset with narrow peak type, while the right figure shows a dataset with broad peak type. Note that the peak calling module – folder number 12 – is interchangeable between GEM for narrow peak type and SICER2 for broad peaks. This is because of the significant difference between these 2 peak callers in handling the respective datasets. GEM does a great job for TF’s and SICER2 for broad peaks.  

    Each of these folders are basically empty, and contains a script which is named based on the folder name (e.g., script <b>02_deduplicating.sh</b> inside folder <b>02_deduplicating</b>). Each of these scripts will be executed in numerical sequence when you run the pipeline. Aside from these scripts, there will be several miscellaneous text files which contain essential information of your pipeline run (See <b>Miscellaneous Pipeline Output</b> section below for details). Lastly, there is your big red button: the <b>MASTER_script.sh</b> that you can simply call to sequentially run all the scripts within the aforementioned folders.

4. <b>Copying, compressing, and renaming of the raw sequencing reads</b>. In the very beginning, CaRAS makes (in the user-designated output folder) a copy of each unaligned sequence reads file (e.g., fastq), compresses them into a gunzipped file (if not already), and renames them with the prepared new name from step “<b>2. Sample recognition and registration</b>”. If the given inputs are aligned reads (bam files), the pipeline starts at step “<b>12. Sorting and indexing of aligned reads files</b>” (see below) and the copying and renaming are taken over by <b>08_results_script.sh</b> where the original bam files are directly sorted and the pipeline proceeds normally from there.

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_2.png>  

    <b>How does it look like?</b> After <b>00_raw_data_script.sh</b> had been executed, all reads files in your dataset will have been copied into this folder: <b>00_raw_data</b>, compressed into <b>fq.gz</b>, and renamed into something like the preview below, regardless of your initial filenames, fastq formatting or extensions.  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_3.png>  

    In case of paired-end dataset, every sample has of two files: first read (R1) second read (R2), as opposed to only one in single-end dataset. All these <b>fq.gz</b> files will be immediately deleted at the end of 02_deduplicating_script.sh execution if --deltemp flag is used on CaRAS call. We won’t explain how to open and read these <b>fq.gz</b> files, since if you need us to tell you that, you most probably will not be able to make anything out of the contents in there anyway.

5. <b>Raw sequencing reads quality assessment</b>. Performed by FastQC. Reads quality assessment is performed to check for duplicates, adapter sequences, base call scores, etc. Assessment results are saved as reports for user viewing. If the final results are not as expected, its worthwhile to go through the multiple QC steps and track the quality of the data as its processed. If the default QC steps aren’t cleaning up the data adequately, you may need to modify some parameters to be more/less stringent with cleanup. From our testing, our default values seem to do a faily adequate job though for most datasets.  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_4.png>  

   <b>How does it look like?</b> After <b>01_raw_reads_quality_control_script.sh</b> had been executed, the folder: <b>01_raw_reads_quality_control</b> will contain all these quality assessment reports for every raw reads file in folder <b>00_raw_data</b>, just like below:  
    
    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_5.png>  

    The left figure shows a single-end dataset with four ChIP samples and three control samples. The right figure shows a paired-end dataset with two ChIP samples and two control samples, in which every sample consists of two files: the first read (R1), and the second read (R2).  

    In case of paired-end dataset, every sample has of two files: first read (R1) second read (R2), as opposed to only one in single-end dataset. The <b>.zip</b> files contains the individual components to be compiled for the report so you can ignore those. To read the reports, open the <b>.html</b> files. This file is a multitabular file in which you can evaluate the quality of your experiment and sequencing through the quality or your raw files. Comprehensive as it is, explaining the contents in detail would take a whole new guide by itself. Therefore, in case the reports do not spell everything out enough for you, check this out: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/.  

6. <b>Deduplication of reads</b>. Performed by clumpify from BBMap package. Necessary command line argument is given to clumpify in order to remove optical duplicates and tile-edge duplicates from the reads file in addition to PCR duplicates. Optimization of file compression is also performed by clumpify during deduplication process, in order to minimize storage space and speed up reads file processing.  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_6.png>  

    <b>How does it look like?</b> After <b>02_deduplicating_script.sh</b> had been executed, the folder: <b>02_deduplicating</b> will contain all these deduplicated reads files (marked by the extension: <b>.deduped.fq.gz</b>), just like below:  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_7.png>   

    In case of paired-end dataset, every sample has of two files: first read (R1) second read (R2), as opposed to only one in single-end dataset. There should be one deduplicated file for each processed raw reads file from folder <b>00_raw_data</b>. Paired-end files are processed in pairs by <b>clumpify</b>. All these <b>deduped.fq.gz</b> files will be deleted at the end of <b>02_deduplicating_script.sh</b> execution if --deltemp flag is used on CaRAS call. 

7. <b>Adapter trimming of reads</b>. Performed by BBDuk from BBMap package. BBDuk scans every read for adapter sequence, based on the reference list adapters given in the command line argument. The standard BBDuk adapter sequence reference list ‘adapter.fa’ is be used as a default in the pipeline. Any sequencing adapter present in the reads is removed. Custom adapter sequence can be used whenever necessary or by modifying the adapter.fa file with your new sequences.  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_8.png>  

    <b>How does it look like?</b> After <b>03_adapter_trimming_script.sh</b> had been executed, the folder: <b>03_adapter_trimming</b> will contain all these adapter-trimmed reads files (marked by the extension: <b>.adaptertrimmed.fq.gz</b>), just like below:  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_9.png>  

    In case of paired-end dataset, every sample has of two files: first read (R1) second read (R2), as opposed to only one in single-end dataset. There should be one adapter-trimmed file for each processed deduplicated reads file from folder <b>02_deduplicating</b>. Paired-end files are processed in pairs by <b>bbduk</b>. All these <b>adaptertrimmed.fq.gz</b> files will be deleted at the end of <b>03_adapter_trimming_script.sh</b> execution if --deltemp flag is used on CaRAS call.

8. <b>Quality trimming of reads</b>. Performed by trimmomatic. Trimmomatic scans every read trims low quality base calls from reads. Additionally, it scans with a moving window along the read and cuts the remainder of the read when the average quality of base calls within the scanning window drops below the set threshold. Finally, it discards the entirety of a read of it gets too short post-trimming for alignment to reference genome, minimizing the chance of reads being multi-mapped to multiple genomic locations.

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_10.png>  

    <b>How does it look like?</b> After <b>04_quality_trimming_script.sh</b> had been executed, the folder: <b>04_quality_trimming</b> will contain all these quality-trimmed reads files (marked by the extension: <b>.qualitytrimmed.fq.gz</b>), just like below:  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_11.png>  

    In case of paired-end dataset, every sample has of two files: first read (R1) second read (R2), as opposed to only one in single-end dataset. There should be one quality-trimmed file for each processed adapter-trimmed reads file from folder <b>03_adapter_trimming</b>. Paired-end files are processed in pairs by <b>trimmomatic</b>. Unpaired reads are separated (saved into <b>unpaired.fq.gz</b> files) from the paired reads (saved into qualitytrimmed.fq.gz files). Only the paired reads (extension: <b>.qualitytrimmed.fq.gz</b>) are processed further in the pipeline. All these <b>qualitytrimmed.fq.gz</b>  and <b>unpaired.fq.gz</b> files will be immediately deleted at the end of <b>04_quality_trimming_script.sh</b> execution if --deltemp flag is used on CaRAS call.  

9. <b>Pre-processed reads quality assessment</b>. Performed by FastQC. Quality assessment is performed to check for the efficiency of cleanup. Results are saved as reports.  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_12.png>  

    <b>How does it look like?</b> After <b>05_preprocessed_reads_quality_control_script.sh</b> had been executed, the folder: <b>05_preprocessed_reads_quality_control</b> will contain all these quality assessment reports for every <b>qualitytrimmed.fq.gz</b> file in folder <b>04_quality_trimming</b>, just like below:  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_13.png>  

    The left figure shows a single-end dataset with four ChIP samples and three control samples. The right figure shows a paired-end dataset with two ChIP samples and two control samples, in which every sample consists of two files: the first read (R1), and the second read (R2).  

    In case of paired-end dataset, every sample has of two files: first read (R1) second read (R2), as opposed to only one in single-end dataset. The <b>.zip</b> files contains the individual components to be compiled for the report so you can ignore those. To read the reports, open the .html files. This file is a multitabular file in which you can evaluate how your preprocessings: deduplication, adapter trimming, and quality trimming, affected your sequencing reads. Comprehensive as it is, explaining the contents in detail would take a whole new guide by itself. Therefore, in case the reports do not spell everything out enough for you: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/.  

10. <b>Reads alignment to reference genome</b>. Performed by the mem algorithm in BWA aligner. Appropriate genome reference for the sample organism is given as a command line argument. The default genome reference is hg38. Precomputed genome references hg38, hg19, mm9, mm10, mm39, dm6, and sacCer3 are downloaded as part of the CaRAS installation process.  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_14.png>  

    <b>How does it look like?</b> Detailed output preview of step 10 and 11 are combined below step 11.

11.	<b>Reads alignment to read normalization organism genome</b>. Performed by the mem algorithm in BWA aligner. Appropriate genome reference for the spiked-in or carry-over DNA source organism is given as a command line argument. CaRAS does not perform read normalization as the correct read normalization organism genome has to be chosen carefully by users based on the CUT&RUN assay. Precomputed genome references sacCer3 and eColiK12 are downloaded as part of the CaRAS installation process.

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_15.png>

    <b>How does it look like?</b> After <b>06_bwa_mem_aligning_script.sh</b> had been executed, the folder: <b>06_bwa_mem_aligning</b> will contain files which are the reads aligned to the reference organism genome (marked by the extension: <b>.aligned.bam</b>), and to the normalization organism genome (marked by the extension: <b>.normapped.bam*</b>), just like below:

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_16.png>

    In case of paired-end sequencing, first reads (R1) and second reads (R2), which are in separated files prior to this alignment step, are now aligned into the same reference genome (and normalization organism genome*), and thus no longer separated in two different files. Paired-end files are processed in pairs by <b>bwa mem. There should be one aligned reads file (<b>.aligned.bam</b>), or two* aligned reads files (<b>.aligned.bam</b> and <b>.normapped.bam*</b>), for each processed single-end, or for every two processed paired-end quality-trimmed reads file from folder <b>04_quality_trimming</b>. For every <b>.bam</b> file, an index file (<b>.bam.bai</b>) is generated to assist with subsequent processes downstream. These files will be deleted at the end of <b>06_bwa_mem_aligning_script.sh</b> execution if --deltemp flag is used on CaRAS call.

    * *Only when CaRAS is instructed to normalize the aligned reads

12. <b>Alignment score quality filtering</b>. Performed by samtools view. This filter (if set) will remove all reads with alignment score (MAPQ) below a user defined threshold. Reads with suboptimal fit into the genome and/or reads with multiple ambiguous mapped locations can easily be excluded from the reads file using this filter step also. To disable MAPQ filtering, simply remove all flags from the settings table for this step.  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_17.png>  

    <b>How does it look like?</b> After <b>07_MAPQ_filtering_script.sh</b> had been executed, the folder: <b>07_MAPQ_filtering</b> will contain all these MAPQ-filtered reads files (marked by the extension: <b>.mapqfiltered.bam</b>), just like below:

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_18.png>  

    Again, note that right here the first reads (R1), and the second reads (R2) had both been aligned into the same reference genome by bwa mem in above, and thus no longer separated in two different files. There should be one MAPQ-filtered reads file here for each processed aligned reads file from folder <b>06_bwa_mem_aligning</b>. All these mapqfiltered.bam files will be deleted at the end of <b>07_MAPQ_filtering_script.sh</b> execution if --deltemp flag is used on CaRAS call.   

13. <b>Sorting and indexing of aligned reads files</b>. Performed by samtools sort and samtools index, which do nothing to the aligned reads files other than sorting and indexing, priming the aligned reads files for further processing.  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_19.png>  

    <b>How does it look like?</b> Detailed output preview of step 13, 14, 15, 16, 17 are combined below step 17

14. <b>Generation of aligned reads bedgraph files</b>. Performed by bamCoverage from the deeptools package. Generates bedgraph files to serve as inputs for peak calling by SEACR. The generated bedgraph files are normalized based on the number of reads successfully aligned to the read normalization organism genome.

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_20.png>  

    <b>How does it look like?</b> Detailed output preview of step 13, 14, 15, 16, 17 are combined below step 17

15.	<b>Visualization track generation of aligned reads files</b>. Performed by bamCoverage from the deeptools package. Generates bigwig files for quick and simple visualization of reads distribution along the referenced genome using local tools such as IGV. The Coverage tracks can be uploaded to genome browsers such as UCSC, however a track hub needs to be generated – something CaRAS does not do at this stage.

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_21.png>  

    <b>How does it look like?</b> Detailed output preview of step 13, 14, 15, 16, 17 are combined below step 17

16.	<b>Normalization of aligned reads files</b>. Performed by a custom script, with the help of samtools view and merge modules. Normalizes all aligned read files (.bam) by multiplying every single aligned read with each respective sample’s scaling factor, determined based on the number of reads in that respective sample which are successfully aligned to the read normalization organism genome. Along with this, the same custom script also accordingly normalizes the bedgraph (.bdg) and BigWig (.bw) files of the same sample.

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_22.png>  

    <b>How does it look like?</b> Detailed output preview of step 13, 14, 15, 16, 17 are combined below step 17

17. <b>ChIP pulldown efficiency assessment</b>. Performed by plotFingerprint from the deeptools package, which generates fingerprint plots. These serve as a quality control figure that shows DNA pulldown efficiency of the ChIP experiment. Refer to the appropriate documentation for details. PNG files are provided for easy viewing, SVG files provided if you want to make HQ versions later for publication.  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_23.png>  

    <b>How does it look like?</b> After <b>08_results_script.sh</b> had been executed, the folder: <b>08_results</b> will contain all these sorted reads files (marked by the extension: <b>.bam</b>), a couple merged sorted reads files (marked by the extension: <b>_merged.bam</b>), indices to all the sorted reads files (marked by the extension: <b>.bam.bai</b>), the same sorted reads files re-sorted by name (marked by the extension: <b>.namesorted.bam</b>), BigWig files of all the sorted reads files (marked by the extension: <b>.bw</b>), bedgraph files of all the sorted reads files (marked by the extension: <b>.bdg</b>), fingerprint plot files of all the sorted reads files (in its own folder: <b>fingerprint_plots</b>; marked by the extension: <b>.png</b> and <b>.svg</b>), and all the log files from all the program calls by <b>08_results_script.sh</b>.

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_24.png>

    The sorted <b>.bam</b> files will be normalized if CaRAS is instructed to perform aligned reads normalization which results in <b>.normalized.bam</b>. Otherwise, the .bam file will simply be copy-pasted into <b>.normalized.bam</b> for filename consistency for subsequent processes. The important thing to note here: the fingerprint plots (<b>.svg</b> and <b>.png</b>), normalized BigWig (<b>.normalized.bw</b>) files, bedgraph (<b>.normalized.bdg</b>) files, <b>.namesorted.bam</b> files, and all their merged counterparts and associated index files are generated after the normalization, and thus, also commensurate to the normalization. 

    To view and analyze the read distribution of your peaks, load the BigWig files (<b>.bw</b>) into the the program: <b>IGV</b>. To view and evaluate your ChIP experiment DNA pulldown efficiency, open the <b>.png</b> or <b>.svg</b> using any supporting image viewer program.

18. <b>Aligned reads quality assessment</b>. Processed by FastQC. Quality assessment is performed to check for the alignment efficiency, such as how many reads failed to be mapped. Assessment results are saved as reports. 

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_25.png>

    <b>How does it look like?</b> After <b>09_aligned_reads_quality_control_script.sh</b> had been executed, the folder: <b>09_aligned_reads_quality_control</b> will contain all these quality assessment reports for every <b>.bam</b> file in folder <b>08_results</b>, just like below:  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_26.png>  

    The <b>.zip</b> files contains the individual components to be compiled for the report so you can ignore those. To read the reports, open the .html files. This file is a multitabular file in which you can evaluate how your alignment to reference genome and filtering based on mapping score affected your overall sequencing reads. Comprehensive as it is, explaining the contents in detail would take a whole new guide by itself. Therefore, in case the report is not enough for you: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/.  

19. <b>Peak calling</b>. The same track of aligned reads is scanned for potential protein-DNA binding sites. The process returns a list of enriched regions in various formats.  
    
    <b>MACS</b>

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_27.png>  

    <b>How does it look like?</b> After <b>11_macs2_peak_calling_script.sh</b> had been executed, the folder: <b>11_macs2_peak_calling</b> will contain all these files, just like below:  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_28.png>  

    In bulk analysis, samples are regarded as replicates of the same object and peaks are called based on all of them, resulting in one set of called peak list (left figure). In single-cell analysis, samples are regarded as different objects, which results in one set of peak list from every sample (right figure).

    MACS2 generates three output files, which all are basically peak lists, but each of these has their own exclusive informations. The file that contains all necessary information relevant to analysis by CaRAS is the one with <b>.narrowPeak</b> extension. The <b>peaks.xls</b> file has the pileup value and peak length information, which tells us about the overall coverage of the corresponding peak region. The <b>summits.bed</b> is simply a list of peak summits coordinates and read depth at that respective 1 base coordinate.
 

    The <b>.narrowPeak</b> file which CaRAS utilizes, has the following columns:
    1. <b>chrom</b> - Name of the chromosome (or contig, scaffold, etc.).
    2. <b>chromStart</b> - The starting position of the feature in the chromosome or scaffold. The first base in a chromosome is numbered 0.
    3. <b>chromEnd</b> - The ending position of the feature in the chromosome or scaffold. The chromEnd base is not included in the display of the feature. For example, the first 100 bases of a chromosome are defined as chromStart=0, chromEnd=100, and span the bases numbered 0-99.
    4. <b>name</b> - Name given to a region. Use "." if no name is assigned.
    5. <b>score</b> - Indicates how dark the peak will be displayed in the browser (0-1000). If all scores were "'0"' when the data were submitted to the DCC, the DCC assigned scores 1-1000 based on signal value. Ideally the average signalValue per base spread is between 100-1000.
    6. <b>strand</b> - +/- to denote strand or orientation (whenever applicable). Use "." if no orientation is assigned.
    7. <b>signalValue</b> - Overall (usually, average) enrichment for the region.
    8. <b>pValue</b> - Statistical significance (-log10). Use -1 if no pValue is assigned.
    9. <b>qValue</b> - Statistical significance using false discovery rate (-log10). Use -1 if no qValue is assigned.
    10. <b>peak</b> - Point-source called for this peak; 0-based offset from chromStart. Use -1 if no point-source called.

    <br>
    <b>GEM</b>

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_29.png>

    <b>How does it look like?</b> After <b>12_gem_peak_calling_script.sh</b> had been executed, the folder: <b>12_gem_peak_calling</b> will contain all these files, just like below:  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_30.png>  

    In bulk analysis, samples are regarded as replicates of the same object and peaks are called based on all of them, resulting in one set of called peak list (left figure). In single-cell analysis, samples are regarded as different objects, which results in one set of peak list from every sample (right figure).

    GEM outputs both the binding event files and the motif files. Because of the read distribution re-estimation, GEM outputs event prediction and read distribution files for multiple rounds. All of these are in saved in folder <b>[setname]_GEM_outputs</b>. However, as long as CaRAS is concerned, we are only interested in GEM’s final output files, which are saved outside the said folder. Each of these has their own exclusive informations. GEM is actually a suite consisting of multiple modules performing their specific tasks. The GPS module is the one that detects peaks based on reads distribution (similar to most peak callers). The resulting peak list from solely running this GPS module can be viewed in file <b>[setname]_GEM_GPS_events.txt</b>.

    However, GEM is also equipped with motif enrichment analysis module that helps improve true peaks detection. This GPS peak list is then processed further and modified based on the motif enrichment analysis, resulting in the final peak list in file <b>[setname]_GEM_GEM_events.txt</b>, which is the one utilized by CaRAS. 

    GEM also generates two secondary output files <b>[setname]_GEM_KSM.txt</b> and <b>[setname]_GEM_PFM.txt</b>, which are more of motif enrichment results rather than peak lists, and thus will not be discussed further here. Do check GEM documentations which link is provided at the end of this guide of you are interested. Lastly, <b>[setname]_GEM_result.html</b> is a web-based comprehensive summary of all the binding events and motifs.

    The increased accuracy provided by GEM motif enrichment analysis is not as crucial in single-cell analysis mode. Moreover, the motif enrichment analysis takes most of the processing time, which usage is untenable when numerous single cell samples are involved. Therefore, it will be bypassed and the analysis will carry on with <b>[setname]_GEM_GPS_events.txt</b> instead of <b>[setname]_GEM_GEM_events.txt</b>.
 

    The <b>_GEM_events.txt</b> file which CaRAS utilizes, has the following columns:  
    1. <b>Location</b> - The genome coordinate of this binding event
    2. <b>IP binding strength</b> - The number of IP reads associated with the event
    3. <b>Control binding strength</b> - the number of control reads in the corresponding region
    4. <b>Fold</b> - Fold enrichment (IP/Control)
    5. <b>Expected binding strength</b> - The number of IP read counts expected in th binding region given its local context (defined by parameter W2 or W3), this is used as the Lambda parameter for the Poisson test
    6. <b>Q_-lg10</b> - -log10(q-value), the q-value after multiple-testing correction, using the larger p-value of Binomial test and Poisson test
    7. <b>P_-lg10</b> - -log10(p-value), the p-value is computed from the Binomial test given the IP and Control read counts (when there are control data)
    8. <b>P_poiss</b> - -log10(p-value), the p-value is computed from the Poisson test given the IP and Expected read counts (without considering control data)
    9. <b>IPvsEMP</b> - Shape deviation, the KL divergence of the IP reads from the empirical read distribution (log10(KL)), this is used to filter predicted events given the --sd cutoff (default=-0.40).
    10. <b>Noise</b> - The fraction of the event read count estimated to be noise
    11. <b>KmerGroup</b> - The group of the k-mers associated with this binding event, only the most significant k-mer is shown, the n/n values are the total number of sequence hits of the k-mer group in the positive and negative training sequences (by default total 5000 of each), respectively
    12. <b>KG_hgp</b> - log10(hypergeometric p-value), the significance of enrichment of this k-mer group in the positive vs negative training sequences (by default total 5000 of each), it is the hypergeometric p-value computed using the pos/neg hit counts and total counts
    13. <b>Strand</b> - The sequence strand that contains the k-mer group match, the orientation of the motif is determined during the GEM motif discovery, '*' represents that no k-mer is found to associated with this event  

    <br>
    <b>HOMER</b>  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_31.png>  

    <b>How does it look like?</b> After <b>13_homer_peak_calling_script.sh</b> had been executed, the folder: <b>13_homer_peak_calling</b> will contain all these files, just like below:  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_32.png> 

    In bulk analysis, samples are regarded as replicates of the same object and peaks are called based on all of them, resulting in one set of called peak list (left figure). In single-cell analysis, samples are regarded as different objects, which results in one set of peak list from every sample (right figure).  


    The </b>HOMER.peaks</b> file which ChIP-AP utilizes, has the following columns:  
    1. <b>PeakID</b> - Unique name for each peak
    2. <b>chr</b> - Chromosome where peak is located
    3. <b>start</b> - Starting position of peak
    4. <b>end</b> - Ending position of peak
    5. <b>Strand</b> (+/-)
    6. <b>Normalized Tag Counts</b> - Number of tags found at the peak, normalized to 10 million total mapped tags (or defined by the user)
    7. <b>Focus Ratio</b> - Fraction of tags found appropriately upstream and downstream of the peak center. (when sample peak type = narrow), OR Region Size - Length of enriched region (when sample peak type = broad)
    8. <b>Peak score</b> (read HOMER annotatePeaks documentation for details)
    9. <b>Total Tags</b> - Peak depth in the ChIP sample (normalized to control)
    10. <b>Control Tags</b> - Peak depth in the control sample
    11. <b>Fold Change vs Control</b> - Peak depth fold change of ChIP compared to control
    12. <b>p-value vs Control</b> - Statistical significance of ChIP peak compared to control
    13. <b>Fold Change vs Local</b> - Peak depth fold change of ChIP compared to its surrounding regions
    14. <b>p-value vs Local</b> - Statistical significance of ChIP peak compared to its surrounding regions
    15. <b>Clonal Fold Change</b> - Statistical significance of ChIP peak considering the abundance of read fragment clones, or duplicates

    <br>
    <b>Genrich</b>

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_33.png>

    <b>How does it look like</b>? After <b>14_genrich_peak_calling_script.sh</b> had executed, the folder: <b>14_genrich_peak_calling</b> will contain all these files, just like below:  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_34.png>

    In bulk analysis, samples are regarded as replicates of the same object and peaks are called based on all of them, resulting in one set of called peak list (left figure). In single-cell analysis, samples are regarded as different objects, which results in one set of peak list from every sample (right figure).


    The <b>.narrowPeak</b> file which CaRAS utilizes, has the following columns:
    1. <b>chrom</b> - Name of the chromosome (or contig, scaffold, etc.).
    2. <b>chromStart</b> - The starting position of the feature in the chromosome or scaffold. The first base in a chromosome is numbered 0.
    3. <b>chromEnd</b> - The ending position of the feature in the chromosome or scaffold.The chromEnd base is not included in the display of the feature. For example, the first 100 bases of a chromosome are defined as chromStart=0, chromEnd=100, and span the bases numbered 0-99.
    4. <b>name</b> - Name given to a region. Use "." if no name is assigned.
    5. <b>score</b> - Indicates how dark the peak will be displayed in the browser (0-1000). If all scores were "'0"' when the data were submitted to the DCC, the DCC assigned scores 1-1000 based on signal value. Ideally the average signalValue per base spread is between 100-1000.
    6. <b>strand</b> - +/- to denote strand or orientation (whenever applicable). Use "." if no orientation is assigned.
    7. <b>signalValue</b> - Overall (usually, average) enrichment for the region.
    8. <b>pValue</b> - Statistical significance (-log10). Use -1 if no pValue is assigned.
    9. <b>qValue</b> - Statistical significance using false discovery rate (-log10). Use -1 if no qValue is assigned.
    10. <b>peak</b> - Point-source called for this peak; 0-based offset from chromStart. Use -1 if no point-source called.  

    <br>
    <b>SEACR</b>

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_35.png>

    <b>How does it look like?</b> After <b>15_seacr_peak_calling_script.sh</b> had been executed, the folder: <b>15_seacr_peak_calling</b> will contain all these files, just like below:

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_36.png>

    In bulk analysis, samples are regarded as replicates of the same object and peaks are called based on all of them, resulting in one set of called peak list (left figure). In single-cell analysis, samples are regarded as different objects, which results in one set of peak list from every sample (right figure).

    SEACR generates output file which naming is based on the peak calling mode used (with relaxed or stringent thresholding). The example shown here is when SEACR is used with the default settings (relaxed thresholding). Stringent thresholding is not needed due to the fact that the other five peak callers are already at work in tackling potential false positives. 


    The .[relaxed / stringent].bed file which CaRAS utilizes, has the following columns:
    1.	<b>Chromosome</b>
    2.	<b>Start coordinate</b>
    3.	<b>End coordinate</b>
    4.	<b>Total signal</b> contained within denoted coordinates
    5.	<b>Maximum bedgraph signal</b> attained at any base pair within denoted coordinates
    6.	<b>Furthest upstream and furthest downstream</b> bases within the denoted coordinates that are represented by the maximum bedgraph signal

    <br>
    <b>SICER2</b>

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_37.png>  

    <b>How does it look like?</b> After <b>16_sicer2_peak_calling_script.sh</b> had been executed, the folder: <b>16_sicer2_peak_calling</b> will contain all these files, just like below:  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_38.png>

    In bulk analysis, samples are regarded as replicates of the same object and peaks are called based on all of them, resulting in one set of called peak list (top figure). In single-cell analysis, samples are regarded as different objects, which results in one set of peak list from every sample (bottom figure).


    SICER2 generates multiple output files as follows:
    * <b>[setname]_chip_merged-W*-G*-.scoreisland</b>: delineation of significant islands controlled by E- value of 1000. It is in “chrom start end score” format.
    * <b>[setname]_chip_merged-W*-normalized.wig</b>: wig file that can be used to visualize the windows generated by SICER2. Read count is normalized by library size per million.
    * <b>[setname]_chip_merged-W*-G*-islands-summary</b>: summary of all candidate islands with their statistical significance. It is a tab-separated-values file that has the following columns format: <b>chrom, start, end, ChIP_island_read_count, CONTROL_island_read_count, p_value, fold_change, FDR_threshold</b>.
    * <b>[setname]_chip_merged-W*-G*-FDR*-island.bed</b>: delineation of significant islands filtered by false discovery rate (FDR). It has the following format: <b>chrom, start, end, read-count</b>.  

    The file that contains all necessary information relevant to analysis by CaRAS is the one with <b>[setname]_chip_merged-W*-G*-islands-summary</b>.

20. <b>Peaks merging</b>. Performed by a custom script and HOMER’s mergePeaks. The custom script reformats necessary peak caller outputs into HOMER region list format. mergePeaks looks for overlaps between the regions in the four peak caller outputs and lists the merged regions in multiple files based on the peak caller(s) that calls them. These multiple files are then concatenated together into a single regions list file.

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_39.png> 

    <b>How does it look like?</b> After <b>21_peaks_merging_script.sh</b> had executed, the folder: <b>21_peaks_merging</b> will contain all these files, just like below:  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_40.png>  

    In bulk analysis, samples are regarded as replicates of the same object, generating one set of peak merging results (above figure). In single-cell analysis, samples are regarded as different objects, generating one set of peak merging results from every sample (below figures).

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_41.png>

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_42.png>  

    CaRAS takes the input files described above, then generates the four tab-separated-values files <b>MACS2</b>, <b>GEM</b>, <b>HOMER</b>, <b>Genrich</b>, <b>SEACR</b>, and <b>SICER2</b> which are lists of peaks detected by their respective peak caller.  

    With <b>MACS2</b>, <b>GEM</b>, <b>HOMER</b>, <b>Genrich</b>, <b>SEACR</b>, and <b>SICER2</b> as the input peak list, HOMER mergePeaks generates separate files based on overlapping peaks for each set of peaks: <b>21_peaks_merging/[setname]_merged_peaks*</b>, where * is the combination of peak callers where the listed peaks in are found in. Files with certain peak callers combinations that contains zero peak will be non-existent in this folder, so don’t be alarmed if, for example, you cannot find <b>[setname]_merged_peaks_MACS2_GEM file</b>. That simply means that there is no peak that is detected ONLY by MACS2 and GEM, just like what we can see from the example above.  

    Finally, there is the file <b>venn.txt</b>. This contains the numbers needed for you to create a Venn diagram depicting the peak overlaps between the four peak caller sets. Some custom scripts are available online which are able to directly take this <b>venn.txt</b> file as an input and generates a Venn diagram image as a result.

    The resulting multiple <b>21_peaks_merging/[setname]_merged_peaks*</b> files are then concatenated together into a single list file <b>[setname]_all_peaks_concatenated.tsv</b> by <b>22_peaks_processing_script.sh</b> (the subsequent script in the pipeline), and saved in folder <b>22_peaks_processing</b>  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_43.png>

    <b>How does it look like?</b> Detailed output preview of step 20, 21, 22, 23, and 24 are combined below step 24

21. <b>Peaks annotation</b>. Performed by annotatePeaks from HOMER package. Each region in the concatenated list is annotated based on its genomic location for the genome specified. The process returns the same list of regions, with each entry row appended with various information pertaining to the gene name, database IDs, category, and instances of motif (if HOMER known motif matrix file is provided to CaRAS), etc.  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_44.png>  

    <b>How does it look like?</b> Detailed output preview of step 20, 21, 22, 23, and 24 are combined below step 24

22. <b>Fold enrichment calculations</b>. Performed by a custom script, with the help of samtools depth and view modules. For weighted peak center fold enrichment calculation, the custom script sends out the reformatted genomic regions as command line arguments for multi-threaded samtools depth runs. Samtools depth returns a list of read depths at each base within the region and saves them in a temporary file. The script then reads the temporary files and determine the weighted peak centers and returns the read depth values along with the base locations. The custom script sends out the weighted peak center base locations as command line arguments for multi-threaded samtools view runs. Samtools view returns the read depth values at the given base locations. The custom script then calculates the fold enrichment values, corrected based on ChIP-to-control normalization factor.  

    In addition, the custom-made script also makes some reformatting and provides additional information necessary for downstream analysis.

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_45.png>  

    <b>How does it look like?</b> Detailed output preview of step 20, 21, 22, 23, and 24 are combined below step 24

23. <b>Peak feature extraction</b>. Performed by a custom script. Only for single-cell analysis. Gene ontology and pathway enrichment analysis are performed on each single cell sample, generating enriched terms ranked lists derived from various available databases. The similarity values between all possible combinations of two samples are calculated based on their distinct enriched terms ranked lists, using the rank-biased overlap (RBO) method, generating a distance matrix. These feature values provide distinctive signature of each sample, which will help unsupervised clustering algorithm to identify, measure, and group all the samples based on GO terms and pathways profile similarity.

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_46.png>  

    <b>How does it look like?</b> Detailed output preview of step 20, 21, 22, 23, and 24 are combined below step 24

24.	<b>Sample clustering</b>. Performed by a custom script. Only for single-cell analysis. Based on the extracted features from the peak feature extraction step, this step projects the generated distance matrix onto a two-dimensional plane using the multidimensional scaling algorithm (MDS). After projection, samples are clustered into groups with spectral clustering. The 2D projection of the distance-based datapoints is visualized, color-labelled accordingly to the group the samples are assigned to, for users to examine whether they are appropriately segregated. When not explicitly provided by the user in the command line, CaRAS determines the optimal number of clusters by finding the eigenvalues and their associated eigen vectors followed by identifying the maximum gap which corresponds to the number of clusters by eigengap heuristic. These groups will be regarded as distinct cell populations and undergo identical but separate downstream analyses. CaRAS’s cluster-based multiple analyses are aimed to provide more accurate and specific results for every different cell population, which is one of the main advantages of single-cell analysis over the typical bulk analysis for DNA-protein interactions.

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_47.png>  

    <b>How does it look like?</b> Detailed output preview of step 20, 21, 22, 23, and 24 are combined below step 24

25. <b>Irreproducibility rate (IDR) calculation</b>. Performed by a custom script plugged to IDR module. Only for bulk analysis. The IDR module compares two different peak sets and assigns to each listed peak in both peak sets an irreproducibility rate (IDR) value based on that peak’s capacity to be recalled by the other peak set. IDR value of each peak listed in the full (union) peak list ([setname]_all_peaks_calculated.tsv) was obtained by pairing it against every individual peak caller sets, followed by calculating the pair-wise -logIDR values, then summing them all up, and finally converting it into a final IDR value. The final IDR value shows the chance of a finding (i.e., the peak) being unable to be reproduced by different peak calling algorithms. This step reprocesses the peak list [setname]_all_peaks_calculated.tsv, augment the table with relevant IDR values, and re-save it under the same file name. For more details about IDR calculation method, see the IDR module documentation.

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_48.png>  

    <b>How does it look like?</b> Detailed output preview of step 20, 21, 22, 23, and 24 are combined below step 24

26. <b>Peak statistics summary</b>. Performed by a custom script designed for quality assessment of called peaks. Returns a summary text file containing information pertaining to the peak read depth, peak fold enrichment, known motif hits, and positive peak hits (based on known motif presence), in each peak set along the continuum between single peak callers and the absolute consensus of all four peak callers.

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_49.png>  

    <b>How does it look like?</b> After <b>22_peaks_processing_script.sh</b> had executed, the folder: <b>22_peaks_processing</b> will contain all these files, just like below:  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_50.png>  

    In bulk analysis, samples are regarded as replicates of the same object, generating one set of peak processing results (above figures). In single-cell analysis, samples are regarded as different objects, generating one set of peak processing results from every sample (below figures), on top of other clustering-replated files that lead to the different sample grouping.

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_51.png>

    In bulk analysis, the end of step 20 concatenates all peak caller combinations peak list files into one file: <b>[setname]_all_peaks_concatenated.tsv</b>, followed by annotation in step 21 that generates the file: <b>[setname]_all_peaks_annotated.tsv</b>, followed by fold change and IDR calculation in step 22 and 25 that generates the file: <b>[setname]_all_peaks_calculated.tsv</b>. Step 26 reads the resulting file <b>[setname]_all_peaks_calculated.tsv</b> and generates a statistics summary file <b>[setname]_peak_caller_combinations_statistics.tsv</b>.

    In single-cell analysis, the end of step 20 concatenates all peak caller combinations peak list files from each sample into one file: <b>[setname]_[rep#]_all_peaks_concatenated.tsv</b>. The same procedure follows, generating the file: <b>[setname]_[rep#]_all_peaks_annotated.tsv</b>, followed by the file: <b>[setname]_[rep#]_all_peaks_calculated.tsv</b>. Afterwards, CaRAS single-cell analysis skips IDR calculation and proceeds with peak feature extraction (step 23), performing GO or pathway enrichment analysis on selected peak set of each sample (<b>[setname]_[rep#]_[#caller].tsv</b>) which generates results within a folder dedicated to each sample (<b>[setname]_[rep#]_[#caller]_gene_ontology</b>). This will then be followed by sample clustering (step 24) which segregates the numerous samples into a few groups. The file: <b>[setname]_[peakset]_[GO / pathway database]_Term_Ranking_RBO_Distance_MDS_Spectral_Clustering.png</b> provides a view of the clustering results of all samples. Meanwhile: <b>[setname]_[peakset]_[GO / pathway database]_Term_Ranking_RBO_Distance_MDS_Spectral_Clustering.tsv</b> provides the information regarding which sample was clustered into which group. Peak lists of samples which belong to the same group are concatenated into: <b>[setname]_[peakset]_[GO / pathway database]_[group#]_all_peaks_clustered.tsv</b> for further downstream processing, starting immediately with GO or pathway enrichment analysis on the concatenated peak list, which results represent each whole group and saved in folder: <b>[setname]_[peakset]_[GO / pathway database]_[group#]_gene_ontology</b>. Later down the workflow, the concatenated-by-group peak lists are the ones processed in motif enrichment analyses, which results should reveal the potential DNA-binding motif of the target protein in their own respective sample group. Peak caller statistics for each and every sample will be too much details in single-cell analysis, therefore the step will be omitted in this case.

    While HOMER annotatePeaks is working on annotating our concatenated peak list, it also performs a gene ontology enrichment analysis which generates several tab-separated-values text files as depicted in the right figure. Each of these files contains ranked list of enriched terms coming from specific genome ontology or pathway database. As CaRAS will only further append <b>[setname]_peak_caller_combinations_statistics.tsv</b> with terms from certain databases (optional; activated by <b>--goann</b> and/or <b>--pathann</b> flag), not all files generated here will be used further in the pipeline. The files used are <b>biological_process.txt, molecular_function.txt, cellular_component.txt, interactions.txt, cosmic.txt, kegg.txt, biocyc.txt, pathwayInteractionDB.txt, reactome.txt, smpdb.txt, and wikipathways.txt</b>.

    At this point, the results are actually ready to for your to view and analyze as they already have the essential information typically needed for ChIP-seq analysis. More details are described in the section below: <b>Main Pipeline Output - Final Analysis Table</b>. Here is a quick summary of what these are and why are they relevant to your analysis.  

    <br>
    <b>[setname]_all_peaks_concatenated.tsv</b> already has information pertaining to:  

    * Peak ID
    * Chr
    * Start
    * End
    * Strand
    * Peak Caller Combination  

    So, if you basically only need to know where the peaks are, and which peak caller managed to detect particular peaks, this will suffice. For example: if you want to overlap the list detected peaks with your list of genomic coordinates (e.g., of genome-wide motif instance locations, or genome-wide histone marker locations, or regions of interests obtained from different experiment, or peak list you obtained by using your favorite peak caller etc.).
    
    <br>
    <b>[setname]_all_peaks_annotated.tsv</b> has these following information in addition to what is already in <b>[setname]_all_peaks_concatenated.tsv</b>:

    * Annotation
    * Detailed Annotation
    * Distance to TSS
    * Nearest PromoterID
    * Entrez ID
    * Nearest Unigene
    * Nearest Refseq
    * Nearest Ensembl
    * Gene Name
    * Gene Alias
    * Gene Description
    * Gene Type
    * CpG%
    * GC%

    At this point, the peak list is finally something biologically relevant, as each peak are now appended with the information that can be used to infer role and functionality at cellular or organism level, based on the nearest gene from the peak coordinate. As the protein used in ChIP pulldown experiments are typically transcription factor or histone modifier, a binding event in the close vicinity to a gene suggests regulation of gene expression. For instance, analyze this together with RNAseq differentially expressed genes data, then you might find which genes or which pathways your protein of interest is upregulating or downregulating. 

    As these peaks are now also equipped by the multiple databases’ ID of their nearest genes, the user can now connect this peak list with another list which entries are identified by a specific unique ID (e.g. CaRAS supplementary annotations relies on individual peak’s Entrez ID in order to connect to HOMER genome ontology databases and subsequently add genome ontology and pathway terms into every peak in the list). 

    <br>
    <b>[setname]_all_peaks_calculated.tsv</b> has these following information in addition to what is already in <b>[setname]_all_peaks_annotated.tsv</b>:  

    * Peak Caller Overlaps
    * ChIP Tag Count
    * Control Tag Count
    * Fold Change
    * Number of Motifs  

    At this point, you have more power to evaluate and select the peaks you want in your final set. In this file you now have the actual read depth of your peaks, and also the fold change value where you can see the enrichment of reads at the potential binding site compared to the control sample with no pulldown. Along with that, each peak also have the number of known DNA binding motif found in the sample. Note that this value will only appear if you provided the <b>.motif</b> file using the <b>--motif</b> flag argument. These values provided here are the most basic properties of peaks pertaining to their confidence, and are the most standard ways of filtering and ranking of peaks in the list. These values are provided here as alternative ways to apply some thresholds in order to select your peak set for further analysis, in addition to the more powerful, main method provided by this pipeline: multiple peak caller overlaps.

    To accomodate, at this point, the peak list now has the number of peak caller overlaps, which is simply the number of peak callers that detected this peak. Although user can already filter in or out their peak list based on the peak caller names provided by the column “Peak Caller Combination” in the file <b>[setname]_all_peaks_concatenated.tsv</b>, this value is here to give user a more convenient way of filtering their peaks based on how many peak callers “agree” with a particular detected peak, regardless of which peak callers detected it.

27. <b>(Optional) Downstream analysis: Gene ontology enrichment</b>. Each peak in the concatenated list is appended with all the gene ontology terms associated with its gene annotation. The gene ontology terms are derived from biological processes, molecular functions, and cellular compartments databases. This enables list filtering based on the gene ontology terms of the study’s interest. Due to the high verbosity of the results, and thus large file sizes, this step is omitted from single-cell analysis.  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_52.png>

28. <b>(Optional) Downstream analysis: Pathway enrichment</b>. Each peak in the concatenated list is appended with all the related biological pathways associated with its gene annotation. The biological pathway terms are derived from KEGG, SMPDB, Biocyc, Reactome, Wikipathways, and pathwayInteractionDB databases. This enables list filtering based on the biological pathways of the study’s interest. Additionally, this analysis also adds other terms pertaining to known interactions with common proteins and known gene mutations found in malignant cases, derived from common protein interaction and COSMIC databases, respectively. Due to the high verbosity of the results, and thus large file sizes, this step is omitted from single-cell analysis.

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_53.png>

    <b>How does it look like?</b> After <b>23_go_annotation_script.sh</b> had executed, the folder: <b>23_supplementary_annotations</b> will contain all these files, just like below:  

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_54.png>

    There is no output files difference between single-end and paired-end mode.  

    If <b>--goann flag</b> is used during CaRAS call, <b>23_go_annotation_script.sh</b> will be executed, and generates <b>[setname]_all_peaks_go_annotated.tsv</b> that contains the following gene ontology terms based on each peak’s nearest gene:

    * Biological Process
    * Molecular Function
    * Cellular Component

    If <b>--pathann</b> flag is used during CaRAS call, <b>23_pathway_annotation_script.sh</b> will be executed, and generates <b>[setname]_all_peaks_pathway_annotated.tsv</b> that contains the following known pathways terms based on each peak’s nearest gene:  

    * Interaction with Common Protein
    * Somatic Mutations (COSMIC)
    * Pathway (KEGG)
    * Pathway (BIOCYC)
    * Pathway (pathwayInteractionDB)  

    If both <b>--goann</b> flag and <b>--pathann</b> flag are used during CaRAS call, both <b>23_go_annotation_script.sh</b> and <b>23_pathway_annotation_script.sh</b> will be executed, and generates <b>[setname]_all_peaks_go_pathway_annotated.tsv</b> that contains all the information that are gained by running the two scripts one after another:

    * Biological Process
    * Molecular Function
    * Cellular Component
    * Interaction with Common Protein
    * Somatic Mutations (COSMIC)
    * Pathway (KEGG)
    * Pathway (BIOCYC)
    * Pathway (pathwayInteractionDB)  

    These columns contains <b>ALL</b> the related terms from their respective gene ontology or pathway databases, which are comma-separated between terms. That said, depending on how developed the databases are, and how much is known about the gene, the amount of information can range between none to overwhelming.

    The information is very useful for filtering the peak list based on the protein of interest’s potential roles in specific biological activities or pathways, based on the interest of the study. This can also be very handy, because contrary to the conventional way of only looking at the gene ontology enrichment analysis result and manually checking back-and-forth if specific genes of interest are actually related to specific terms of interest, we have it already linked to each peak in the list. 

    However, with respect to users who do not need such information and probably want their list to be much less verbose and smaller in size, this step is completely optional. The output files will not be generated, to save processing time should the user choose to omit this step. The scripts will still be generated by CaRAS, though, just not executed. You can simply run the script should you change your mind and decide to have these supplementary annotations.

29. <b>(Optional) Downstream analysis: Motif enrichment analysis with HOMER.</b> Genomic sequences are extracted based on the coordinates of the peaks in consensus (six peak callers overlap), union (all called peaks), or both peak lists. HOMER performs analysis to identify specific DNA sequence motifs to which the experimented protein(s) have binding affinity towards. For the sake of processing speed, HOMER utilizes cumulative binomial distribution to calculate motif enrichment by default. However, by utilizing CaRAS custom setting table, user may choose to utilize cumulative hypergeometric distribution, which describes motif enrichment problem more accurately. Besides the typically performed calculations for de novo motifs discovery, HOMER also calculates the enrichment scores of the known motifs in HOMER motifs database. 

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_55.png> 

    <b>How does it look like?</b> After <b>24_homer_motif_enrichment_[#]_overlap_script.sh</b> had been executed, the folder: <b>24_homer_motif_enrichment</b> will contain these folders and files, just like below:

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_56.png>  

    In bulk analysis, the is only one peak list after peak processing, in which all samples were regarded as replicates within the same population or group. This will then generate one set of motif enrichment analysis result for each peak set (above figures). In single-cell analysis, samples were segregated into several groups, and peak list from every sample was combined into a single file according to the grouping. This will instead generate multiple sets of motif enrichment analysis result for each peak set, one set for each group (below figures).

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_57.png>

    All six <b>24_homer_motif_enrichment_[#]_overlap_script.sh scripts</b> (where # = 1 - 6; left figure) will be generated but only selected ones will be executed (based on the argument given through the <b>--homer_motif</b> flag), and will generate <b>HOMER findMotifsGenome.pl</b> output folders and files as depicted by the right figure.

25. <b>(Optional) Downstream analysis: Motif enrichment analysis with MEME.</b> Genomic sequences are extracted based on the coordinates of the peaks in consensus (six peak callers overlap), union (all called peaks), or both peak lists. With or without control sequences extracted from random genomic sequences, MEME performs analysis to identify specific DNA sequence motifs to which the experimented protein(s) have binding affinity towards. By utilizing separate dedicated modules included in MEME suite, MEME-ChIP performs de novo motif discovery, motif enrichment analysis, motif location analysis and motif clustering in one go, providing a comprehensive picture of the DNA motifs that are enriched in the extracted sequences. MEME-ChIP performs two complementary types of de novo motif discovery: weight matrix–based discovery for high accuracy, and word-based discovery for high sensitivity. 

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_58.png>

    <b>How does it look like?</b> After <b>25_meme_motif_enrichment_[#]_overlap_script.sh</b> had been executed, the folder: <b>25_meme_motif_enrichment</b> will contain these folders and files, just like below:

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_59.png> 

    In bulk analysis, the is only one peak list after peak processing, in which all samples were regarded as replicates within the same population or group. This will then generate one set of motif enrichment analysis result for each peak set (above figures). In single-cell analysis, samples were segregated into several groups, and peak list from every sample was combined into a single file according to the grouping. This will instead generate multiple sets of motif enrichment analysis result for each peak set, one set for each group (below figures).

    <img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_60.png> 

    All six <b>25_meme_motif_enrichment_[#]_overlap_script.sh</b> scripts (where # = 1 - 6; left figure) will be generated but only selected ones will be executed (based on the argument given through the <b>--meme_motif</b> flag), and will generate <b>MEME-ChIP</b> output folders and files as depicted by the right figure.
    
    When ChIP and control aligned reads (.bam) have the same number of replicates, CaRAS gives the option for merged (with <b>--fcmerge</b> flag) or pair-wise (without <b>--fcmerge</b> flag) fold change calculations. In pair-wise mode, peaks every ChIP vs control replicate have different weighted peak center coordinate, which directly affects the actual target and background sequences for meme-chip to perform enrichment analysis on. Therefore, CaRAS recognizes and processes multiple replicates separately (based on each weighted peak center coordinate), generating respective results for each replicate, stored in separate folders. On the contrary, whenever user choose to use <b>--fcmerge</b> flag, or when the number of ChIP and control samples are not the same, CaRAS will be forced to perform merged fold change calculation. In this situation every peak will have one weighted peak center coordinate and thus there will only be one replicate of meme-chip motif enrichment analysis results inside one single folder. Important note: <b>--fcmerge</b> is irrelevant in single-cell analysis since every sample is going to be processed individually.

<br>  

### Log Files
For most processes in every modular script, log files are recorded and saved in folder: /logs under their respective directories. There are two types of log files:
* Log files with <b>.out</b> extension: captures whatever the program writes out through channel 1>, a.k.a. the standard output
* Log files with <b>.err</b> extension: captures whatever the program writes out through channel 2>, a.k.a. the standard error

Sometimes, unlike what the file or channel name suggests, you might find errors reported in the <b>.out</b> files or something like normal program run progress report written in the <b>.err</b> files. That is just the way it is. Some programs do not follow the standard output / standard error convention, that’s why. So, if your pipeline crashed at a certain process and the <b>.err</b> log file does not show anything wrong, the error message might be in the <b>.out</b> file instead!  

The example contents inside folder <b>/logs</b> can be seen below:  

<img src=https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/output_61.png>  

All these outputs are recorded for your convenience in troubleshooting and error reporting. Do open and read these files to see what’s happening with your program. After you spot the potential problem, you can either post the logged error message in our GitHub - issues (https://github.com/mbassalbioinformatics/CaRAS/issues), or go hit Google search if you think the problem is simple and quick enough to figure out yourself.

<br>

## Main Pipeline Output
### Final Analysis Table (including supplementary annotations)
The table below shows the contents of [setname]_all_peaks_go_pathway_annotated.tsv. Smaller sized and less verbose variants of this table are saved in the output folder with suffixes: concatenated, annotated, and calculated (see Source in the table below)

<table>
    <thead>
        <tr>
            <th>Column #</th>
            <th>Peak Attribute</th>
            <th>Source</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><nobr><b>Column 1 (A)</td>
            <td><nobr>Peak ID (unique peak ID)</td>
            <td rowspan=6>
                <b>Pipeline script:</b><br>22_peaks_ processing _script.sh
                <br><b>Called program:</b><br>cat (Bash)
                <br><b>Output file:</b><br>[setname]_all_peaks_concatenated.tsv
                <br><b>Output folder:</b><br>22_peaks_processing
            </td>
        </tr>
        <tr>
            <td><nobr><b>Column 2 (B)</td>
            <td><nobr>Chr (chromosome)</td>
        </tr>
        <tr>
            <td><nobr><b>Column 3 (C)</td>
            <td><nobr>Start (peak start coordinate)</td>
        </tr>
        <tr>
            <td><nobr><b>Column 4 (D)</td>
            <td><nobr>End (peak end coordinate)</td>
        </tr>
        <tr>
            <td><nobr><b>Column 5 (E)</td>
            <td><nobr>Strand (on which peak is found)</td>
        </tr>
        <tr>
            <td><nobr><b>Column 6 (F)</td>
            <td><nobr>Peak Caller Combination</td>
        </tr>
        <tr>
            <td><nobr><b>Column 7 (G)</td>
            <td><nobr>Peak Caller Overlaps</td>
            <td rowspan=8>
                <b>Pipeline script:</b><br>22_peaks_processing_script.sh
                <br><b>Called script:</b><br>fold_change_calculator.py
                <br><b>Output file:</b><br>[setname]_all_peaks_calculated.tsv
                <br><b>Output folder:</b><br>22_peaks_processing
            </td>
        </tr>
        <tr>
            <td><nobr><b>Column 8 (H)</td>
            <td><nobr>ChIP Tag Count</td>
        </tr>
        <tr>
            <td><nobr><b>Column 9 (I)</td>
            <td><nobr>Control Tag Count</td>
        </tr>
        <tr>
            <td><nobr><b>Column 10 (J)</td>
            <td><nobr>Fold Change</td>
        </tr>
        <tr>
            <td><nobr><b>Column 11 (K)</td>
            <td><nobr>Peak Center</td>
        </tr>
        <tr>
            <td><nobr><b>Column 12 (L)</td>
            <td><nobr>Number of Motifs</td>
        </tr>
        <tr>
            <td><nobr><b>Column 13 (M)</td>
            <td><nobr>negLog10_IDR</td>
        </tr>
        <tr>
            <td><nobr><b>Column 14 (N)</td>
            <td><nobr>IDR</td>
        </tr>
        <tr>
            <td><nobr><b>Column 15 (O)</td>
            <td><nobr>Annotation</td>
            <td rowspan=14>
                <b>Pipeline script:</b><br>22_peaks_processing_script.sh
                <br><b>Called program:</b><br>HOMER annotatePeaks
                <br><b>Output file:</b><br>[setname]_all_peaks_annotated.tsv
                <br><b>Output folder:</b><br>22_peaks_processing
            </td>
        </tr>
        <tr>
            <td><nobr><b>Column 16 (P)</td>
            <td><nobr>Detailed Annotation</td>
        </tr>
        <tr>
            <td><nobr><b>Column 17 (Q)</td>
            <td><nobr>Distance to TSS</td>
        </tr>
        <tr>
            <td><nobr><b>Column 18 (R)</td>
            <td><nobr>Nearest PromoterID</td>
        </tr>
        <tr>
            <td><nobr><b>Column 19 (S)</td>
            <td><nobr>Entrez ID</td>
        </tr>
        <tr>
            <td><nobr><b>Column 20 (T)</td>
            <td><nobr>Nearest Unigene</td>
        </tr>
        <tr>
            <td><nobr><b>Column 21 (U)</td>
            <td><nobr>Nearest Refseq</td>
        </tr>
        <tr>
            <td><nobr><b>Column 22 (V)</td>
            <td><nobr>Nearest Ensembl</td>
        </tr>
        <tr>
            <td><nobr><b>Column 23 (W)</td>
            <td><nobr>Gene Name</td>
        </tr>
        <tr>
            <td><nobr><b>Column 24 (X)</td>
            <td><nobr>Gene Alias</td>
        </tr>
        <tr>
            <td><nobr><b>Column 25 (Y)</td>
            <td><nobr>Gene Description</td>
        </tr>
        <tr>
            <td><nobr><b>Column 26 (Z)</td>
            <td><nobr>Gene Type</td>
        </tr>
        <tr>
            <td><nobr><b>Column 27 (AA)</td>
            <td><nobr>CpG%</td>
        </tr>
        <tr>
            <td><nobr><b>Column 28 (AB)</td>
            <td><nobr>GC%</td>
        </tr>
        <tr>
            <td><nobr><b>Column 29 (AC)</td>
            <td><nobr>Biological Process</td>
            <td rowspan=3>
                <b>Pipeline script:</b><br>23_go_annotation_script.sh
                <br><b>Called script:</b><br>GO_annotator.py
                <br><b>Output file:</b><br>[setname]_all_peaks_go_annotated.tsv
                <br><b>Output folder:</b><br>23_supplementary_annotations
            </td>
        </tr>
        <tr>
            <td><nobr><b>Column 30 (AD)</td>
            <td><nobr>Molecular Function</td>
        </tr>
        <tr>
            <td><nobr><b>Column 31 (AE)</td>
            <td><nobr>Cellular Component</td>
        </tr>
        <tr>
            <td><nobr><b>Column 32 (AF)</td>
            <td><nobr>Interaction with Common Protein</td>
            <td rowspan=8>
                <b>Pipeline script:</b><br>23_pathway_annotation_script.sh
                <br><b>Called script:</b><br>pathway_annotator.py
                <br><b>Output file:</b><br>[setname]_all_peaks_pathway_annotated.tsv
                <br><b>Output folder:</b><br>23_supplementary_annotations
            </td>
        </tr>
        <tr>
            <td><nobr><b>Column 33 (AG)</td>
            <td><nobr>Somatic Mutations (COSMIC)</td>
        </tr>
        <tr>
            <td><nobr><b>Column 34 (AH)</td>
            <td><nobr>Pathway (KEGG)</td>
        </tr>
        <tr>
            <td><nobr><b>Column 35 (AI)</td>
            <td><nobr>Pathway (BIOCYC)</td>
        </tr>
        <tr>
           <td><nobr><b>Column 36 (AJ)</td>
            <td><nobr>Pathway (pathwayInteractionDB)</td>
        </tr>
        <tr>
            <td><nobr><b>Column 37 (AK)</td>
            <td><nobr>Pathway (REACTOME)</td>
        </tr>
        <tr>
            <td><nobr><b>Column 38 (AL)</td>
            <td><nobr>Pathway (SMPDB)</td>
        </tr>
        <tr>
            <td><nobr><b>Column 39 (AM)</td>
            <td><nobr>Pathway (Wikipathways)</td>
        </tr>
    </tbody>
</table>

<br>

| Peak Attribute | Description |
| - | - |
| Peak ID | Given unique peak ID |
| Chr | Chromosome where the peak is located |
| Start | Starting coordinate of the peak region |
| End | End coordinate of the peak region |
| Strand | DNA strand (positive/negative) where the peak is located |
| Peak Caller Combination | Name of peak callers that detected this peak |
| Peak Caller Overlaps | Number of peak callers that detected this peak |
| ChIP Tag Count | ChIP Read depth at weighted peak center (narrow peak) OR average read depth of the whole peak region (broad peak) |
| Control Tag Count | Control read depth at weighted peak center (narrow peak) OR average read depth of the whole peak region (broad peak) |
| Fold Change | ChIP vs control fold change at weighted peak center (narrow peak) OR ChIP vs control fold change of the whole peak region (broad peak) |
| Peak Center | Genomic coordinate of the weighted peak center (narrow peak) OR genomic coordinate of the of peak region midpoint (broad peak) |
| Number of Motifs | Number of motif instances found in the peak region |
| negLog10_IDR | Sum of - log10 IDR obtained from peak IDR calculation between the union and each individual peak caller set |
| IDR | Peak irreproducibility rate converted from negLog10_IDR column value
| Annotation | Type of annotated region (Exon, Intron, Promoter-TSS) |
| Detailed Annotation | Detailed, longer version of Annotation in previous column
| Distance to TSS | Distance from the peak to the nearest annotated Transcription Start Site (TSS) in basepairs |
| Nearest PromoterID | PromoterID of the nearest annotated promoter region |
| Entrez ID | Entrez ID of the nearest annotated gene |
| Nearest Unigene | Unigene ID of the nearest annotated gene |
| Nearest Refseq | Refseq ID of the nearest annotated gene |
| Nearest Ensembl | Ensembl ID of the nearest annotated gene |
| Gene Name | Name of the nearest annotated gene (abbreviated) |
| Gene Alias | Alternate names of the nearest annotated gene |
| Gene Description | Name of the nearest annotated gene (full) |
| Gene Type | e.g protein-coding / non-coding / pseudogene / etc |
| CpG% | The proportion of known methylation spots within this peak region |
| GC% | The proportion of GC contents within this peak region |
| Biological Process | Terms from biological_process.txt that are related to the nearest gene |
| Molecular Function | Terms from molecular_function.txt that are related to the nearest gene |
| Cellular Component | Terms from cellular component.txt that are related to the nearest gene |
| Interaction with Common Protein | Known interactions from interaction.txt with the nearest gene |
| Somatic Mutations (COSMIC) | Known cancer cases where mutation of the nearest gene are found |
| Pathway (KEGG) | Known pathways according to the KEGG database |
| Pathway (BIOCYC) | Known pathways according to the Biocyc database |
| Pathway (pathwayInteractionDB) | Known pathways from the pathwayInteractionDB database |
| Pathway (REACTOME) | Known pathways according to the REACTOME database |
| Pathway (SMPDB) | Known pathways according to the SMPDB database |
| Pathway (Wikipathways) | Known pathways according to the wikipathways database |

<br>

## Motif enrichment analysis results (by HOMER)

All the results are compiled and can be viewed by opening the file homerResults.html in an HTML file viewer such as your internet browser. This file gives you a formatted, organized view of the enriched de novo motifs and all the relevant information, as can be seen below. Additionally, more details can be accessed by simply clicking on the links in the table.

<img src="https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/HOMER_motif_results.png" width="1000">

We can see these information listed below from the table:

| Column Name | Definition |
|-|-|
| Rank | Motif Rank | 
| Motif | Motif position weight matrix logo | 
| P-value | Final enrichment p-value | 
| log P-pvalue | Log of p-value |
| % of Targets | Number of target sequences with motif/ total targets | 
| % of Background | Number of background sequences with motif/ total background | 
| STD(Bg STD) | Standard deviation of position in target and background sequences | 
| Best Match/Details | Best match of de novo motif to motif database | 

In addition to de novo motif enrichment, homer also performs motif enrichment analysis on the known binding motifs readily available within their database repertoire. The results for this analysis can be viewed in a similar way by opening the file knownResults.html, which contains similar information as its de novo counterpart.

More detailed information is available in http://homer.ucsd.edu/homer/ngs/peakMotifs.html

<br>

## Motif enrichment analysis results (by MEME)

All the results are compiled and can be viewed by opening the file meme-chip.html in an HTML file viewer such as your internet browser. This file gives you a formatted, organized view of the enriched de novo motifs and all the relevant information. Additionally, more details can be accessed by simply clicking on the links in the table.

In datasets where there is an equal number of multiple-replicated ChIP and control samples, CaRAS will have MEME perform a pair-wise motif enrichment analysis. In that case, there will be multiple replicates of motif enrichment results, each one looking like below.

<img src="https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/MEME_motif_results.png" width="1000">

While the file above gives a more graphical representation of the results, meme-chip also generates another file: summary.tsv, which contains the same information (see below) repackaged in table format suitable for subsequent processing, if needed.

| Column Name | Definition |
|-|-|
| MOTIF_INDEX | The index of the motif in the "Motifs in MEME text format" file ('combined.meme') output by MEME-ChIP. |
| MOTIF_SOURCE | The name of the program that found the de novo motif, or the name of the motif file containing the known motif. |
| MOTIF_ID | The name of the motif, which is unique in the motif database file. | 
| ALT_ID | An alternate name for the motif, which may be provided in the motif database file. | 
| CONSENSUS | The ID of the de novo motif, or a consensus sequence computed from the letter frequencies in the known motif (as described below). | 
| WIDTH | The width of the motif. | 
| SITES | The number of sites reported by the de novo program, or the number of "Total Matches" reported by CentriMo. | 
| E-VALUE | The statistical significance of the motif. | 
| E-VALUE_SOURCE | The program that reported the E-value. | 
| MOST_SIMILAR_MOTIF | The known motif most similar to this motif according to Tomtom. | 
| URL | A link to a description of the most similar motif, or to the known motif. | 

More detailed information is available in https://meme-suite.org/meme/doc/meme-chip.html

<br>

## Miscellaneous Pipeline Outputs
### Multiple peak callers statistics summary
The table below shows the contents of [setname]_peak_caller_combinations_statistics.tsv.

| Column # | Peak Set Attribute |
|-|-|
| <b>Column 1 (A) | Peak Callers Combination |
| <b>Column 2 (B) | Exclusive Peak Count |
| <b>Column 3 (C) | Exclusive Positive Peak Count |
| <b>Column 4 (D) | Exclusive Motif Count |
| <b>Column 5 (E) | Exclusive Positive Peak Hit Rate |
| <b>Column 6 (F) | Exclusive Motif Hit Rate |
| <b>Column 7 (G) | Exclusive ChIP Peak Read Depth |
| <b>Column 8 (H) | Exclusive ChIP Peak Fold Change |
| <b>Column 9 (I) | Inclusive Peak Count |
| <b>Column 10 (J) | Inclusive Positive Peak Count
| <b>Column 11 (K) | Inclusive Motif Count |
| <b>Column 12 (L) | Inclusive Positive Peak Hit Rate |
| <b>Column 13 (M) | Inclusive Motif Hit Rate |
| <b>Column 14 (N) | Inclusive ChIP Peak Read Depth |
| <b>Column 15 (O) | Inclusive ChIP Peak Fold Change |

| <b>Description:</b> | |
|-|-|
| <nobr>Peak Callers Combination</nobr> | Name of peak callers that detected this peaks subset |
| Peak Count | Number of peaks |
| Positive Peak Count | Number of peaks containing known binding motif (--motif) |
| Motif Count | Total number of binding motif instances |
| Positive Peak Hit Rate | Positive Peak Count divided by Peak Count |
| Motif Hit Rate | Motif Count divided by Peak Count |
| ChIP Peak Read Depth | ChIP Read depth at weighted peak center |
| ChIP Peak Fold Change | ChIP vs control fold change in read depth |

* Exclusive: Only counts for a specific peak caller combination (e.g., Exclusive peak count of MACS2 only counts for peaks that is exclusively called by MACS2 alone).

* Inclusive: Counts for other peak caller combinations containing the same peak callers (e.g., Inclusive peak count of MACS2|GEM also counts for all other peaks in MACS2|GEM|HOMER, MACS2|GEM|Genrich, and MACS2|GEM|HOMER|Genrich). 

<br>

### Pipeline Run Info
This file summarizes the assignment of the files (IP sample or control, read 1 or 2; replicate number) and the file name conversion for every unaligned or aligned sequencing reads to be processed. Each line tells the user what the original files have been renamed into. Check this file if you suspect the order of samples were incorrectly entered (e.g., swapped chip with control).

    Chromatin IP dataset replicate 1, 1st read : Original filename = a.fastq --> New filename = setname_chip_rep1_R1.fq.gz

    Chromatin IP dataset replicate 2, 1st read : Original filename = b.fastq --> New filename = setname _chip_rep2_R1.fq.gz  

    Chromatin IP dataset replicate 1, 2nd read : Original filename = c.fastq --> New filename = setname _chip_rep1_R2.fq.gz  

    Chromatin IP dataset replicate 2, 2nd read : Original filename = d.fastq --> New filename = setname _chip_rep2_R2.fq.gz  

    Control dataset replicate 1, 1st read : Original filename = e.fastq --> New filename = setname _ctrl_rep1_R1.fq.gz  

    Control dataset replicate 2, 1st read : Original filename = f.fastq --> New filename = setname _ctrl_rep2_R1.fq.gz  

    Control dataset replicate 1, 2nd read : Original filename = g.fastq --> New filename = setname _ctrl_rep1_R2.fq.gz  

    Control dataset replicate 2, 2nd read : Original filename = h.fastq --> New filename = setname _ctrl_rep2_R2.fq.gz

<br>

### Pipeline Run Command
Contains the input command line that was used to call the pipeline in a text file: [setname]_command_line.txt in the output save folder. This is useful for documentation of the run, and for re-running of the pipeline after a run failure or some tweaking if need be.

    caras.py --mode paired --ref [genome_build] --genome [path_to_computed_genome_folders] --output [full_path_to_output_save_folder] --setname [dataset name] --sample_table [path_to_sample_table_file] --custom_setting_table [path_to_setting_table_file].tsv --motif [path_to_known_motif_file] --fcmerge --goann --pathann --deltemp --thread [#_of_threads_to_use] --run

<br>

### Sample Table
Contains the full path of each input ChIP and control sample in the pipeline run in a tab-separated value file: [setname]_sample_table.tsv in the output save folder in CaRAS sample table format. This is useful for documentation of the run, and for re-running of the pipeline after a run failure or some tweaking if need be. Below is an example of sample table file content (header included), given paired-end samples with two ChIP replicates and two control replicates:

| chip_read_1 | chip_read_2 | ctrl_read_1 | ctrl_read_2 |
|-|-|-|-| 
| ... /a.fastq | ... /c.fastq | ... /e.fastq | ... /g.fastq |
| ... /b.fastq | ... /d.fastq | ... /f.fastq | ... /h.fastq |

If your sample is single-ended, then the sample table can simply be formatted as follows:

| chip_read_1 | ctrl_read_1 |
|-|-|
| ... /a.fastq | ... /e.fastq |
| ... /b.fastq | ... /f.fastq |

<br>

### Setting Table & Default Parameters
As in its predecessor, ChIP-AP, the cornerstone of CaRAS’s functionality is the settings table. CaRAS, with the raw fq files and the settings table, is able to reproduce (near) identically any analysis that was performed (provided the same program versions are used). The ‘near identically’ statements is owing to the fact that reported alignments of multi-mappers may, in some cases, give ever so slightly different results. This ambiguity can be alleviated however by filtering out alignments with low MAPQ scores in the corresponding alignment filter step, post-alignment to ensure consistent results from every analysis run. The provision of the settings table therefore ensures reproducibility of any analysis with minimal effort and bypasses the usually sparse and significantly under-detailed methods sections of publications. Science is supposed to be reproducible, yet bioinformatics analysis are typically black-boxes which are irreproducible. This 1 file, changes that!

The structure of the settings table is simple. It is a 2-column tab-separated value file with the names of the programs on the 1st column, and the necessary flags required or changed in the 2nd column. If making your own custom table, then the 1st column below must be copied as-is and not changed. These 2 columns together, list the flags and argument values for each program used in the pipeline.

When CaRAS is run, a copy of the used settings table is saved as a table file: [setname]_ setting_table.tsv in the output save folder. If you have a custom settings table made and provided it as input, then CaRAS will make a 2nd copy of this table in the same output save folder. This decision is made as it is useful documentation of the run performed. This file is also useful for re-running of the pipeline after run failure or some tweaking if necessary. If submitting an issue request on GitHub, you must provide us your settings table used as well as all other requested information. See GitHub for details regarding this.

<u>We consider the dissemination of the information of this file as vital and essential along with results obtained. The table can be included as a supplemental table in a manuscript or can be included as a processed data file when submitting data to GEO – either way, the information of this file must be presented when publishing data.</u>

Below is an example of settings table file in its default-setting state:


| program | argument |
|-|-|
| <b>fastqc1 | -q |
| <b>clumpify | dedupe spany addcount qout=33 fixjunk |
| <b>bbduk | ktrim=r k=21 mink=8 hdist=2 hdist2=1 |
| <b>trimmomatic | LEADING:20 SLIDINGWINDOW:4:20 TRAILING:20 MINLEN:20 |
| <b>fastqc2 | -q |
| <b>bwa_mem |  |
| <b>samtools_view | -q 20 |
| <b>plotfingerprint |  |
| <b>reads_normalizer | -norm properly_paired |
| <b>fastqc3 | -q  |
| <b>macs2_callpeak |  |
| <b>gem | -Xmx10G --k_min 8 --k_max 12 |
| <b>homer_findPeaks | -region |
| <b>genrich | -v |
| <b>seacr | |
| <b>sicer2 | -w 50 -g 100 |
| <b>homer_mergePeaks |  |
| <b>peak_feature_extractor | --filter 4 --top_rank 50 --database biological_process |
| <b>homer_annotatePeaks |  |
| <b>fold_change_calculator | --normfactor user_value --chip_norm 1 --ctrl_norm 1 |
| <b>homer_findMotifsGenome | -size given -mask | 
| <b>meme_chip | -meme-nmotifs 25 |

<br>

## Interpreting CaRAS Output
[Some parts adapted from ChIP-AP manual (https://github.com/mbassalbioinformatics/ChIP-AP)]. CaRAS does report a fair amount of stuff. If you ran it locally you have a swath of folders and you have no clue what to look for and it’s all confusing. We get that. The reality though it’s very simple to know what to look for to know your experimental run worked and we are going to walk you through that!

### Did my analysis work?
There are a couple of things to look for to answer this question. 1, the fingerprint plot and 2, the venn diagram of the merged peaks. Let's begin…

1. <b>The Fingerprint Plot</b>

    The fingerprint plot tells us how well the enrichment of your samples worked. It is generated by the function from the deeptools package and is generated after the alignment files. As such, the plots are found in the “08_results” folder and are labelled “fingerprint_xxxxx.png/svg.” The PNG files allow you to view them in any image viewer, the SVG files are for opening in Adobe Illustrator or Inkscape to make HQ publication figures later if you need.

    <img src="https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/fingerprint_plot_guide.png" width="500"> 

    To interpret the fingerprint plot, (more information can be found on the deeptools documentation site), but put simply, the input control should be a diagonal line as close as possible toward the 1:1 diagonal. Your ChIP sample should have a bend/kink towards the bottom right corner. The greater the separation between the input and the chip sample, the greater the enrichment you will see in the final result (i.e., lots of peaks). If the lines are overlapping, then you will see little enrichment and your experiment didn’t work that well. If you’re sample lines are switched – then you probably switched the sample names and we recommend doing the right thing and repeating the experiment and not simply switch sample names for the sake of a publication.

    In this example, there is reasonable enrichment in our chip samples. And so we are confident we can see enrichment.

2. <b>The Venn Diagram (well Venn Text)</b>

    In the folder “21_peaks_merging” folder, you will find the “venn.txt” file. This will show you a textual venn diagram of the overlap between the called peaks across all peak callers. To know your experiment worked well, you should see a full list with combinations of all peak callers and relatively large numbers for the consensus peak sets (ie peaks called by multiple peak callers) – this is the ideal case. However, from our experience, there will almost always be 1, maybe 2 peak callers that don’t like a dataset for some reason and so you may find a peak caller performed poorly but the others performed admirably. This is still a good and valid result. 
    
    <img src="https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/venn_diagram_guide.png" width="500">

    If you look at this file and only see small number of peaks and little overlap, and only 1 peak caller seems to have dominated peak calling, then likely your experiment didn’t work that great. Just because only 1 peak caller performed well though, doesn’t mean the experiment is a write-off and a failure. It can still be valid and so doing some manual validations on the top fold-change differential peaks by chip-PCR might give you an indication whether there is salvageable data or not. Also if you have other confirmatory experimental evidence then even 1 peak caller getting results is fine. This is why we implemented multiple peak callers, because there are many instances where the signal:noise just creates a mess for most peak callers but generally 1 will be the super-hero of the day in such a situation.

3. <b>What Results Files Do I Look At Exactly?</b>

    Valid question. In the folder “22_peak_processing,” open the “xxxx_all_peaks_calculated.tsv” file in excel and you’re good to go. Now to open it there is a little step to do…

    Open a new blank workbook in excel

    <img src="https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/excel_screenshot_1_guide.png" width="500">
    
    In the ribbon at the top, go to “Data”, then select “From Text/CSV”

    <img src="https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/excel_screenshot_2_guide.png" width="500">

    In the dialog box that opens up, find and open the peaks files “xxxx_all_peaks_calculated.tsv.” Follow all the prompts and keep pressing “Next” / “Proceed” till the end and the file opens. Opening the peak file this way circumvents an issue that Excel constantly makes which is it will interpret some gene names such as OCT1 as a date, when its not. From this file, you can view all the results and data for your analysis. Refer to Interpreting CaRAS Output for the definition of what each column means.

4. <b>How Do I View My Alignments And Data?</b>
    
    People typically want to view their results on UCSC or other genome browsers. As we don’t have a web-server to host such coverage files (and making accessible UCSC hub is a real pain and we don’t want to implement that), the onus is on you to view them locally on your machine. All laptops, whether then can run CaRAS or not can run IGV Downloads | Integrative Genomics Viewer (broadinstitute.org) and view the coverage and bam files. The coverage and bam files can be located in the “08_results” folder. 
    
    Download IGV, install it (super easy) and then load the coverage and bam files needed. Make sure you load the right genome build however! That’s critical. From section Main Pipeline Output, you can copy columns B,C,D straight into IGV and it will take you to the peak section. 


5. <b>In Short, What's Relevant?</b>  
    1. Check fingerprint plot and make sure it looks good
    2. Check venn.txt file and make sure you get good spread of peaks
    Together points 1 and 2 tell you your experiment worked!
    3. Your final peak file is in “22_peak_processing” open the “xxxx_all_peaks_calculated.tsv” – This is the file you need to upload to GEO as your processed data file for your analysis and the only file you need to work with when looking through your data.
    4. – Also as part of your submission to GEO or as a supplemental table in your manuscript, you MUST include the settings table named “default_settings_table.tsv” located in the root analysis directory. This provided with the raw fq files, which must be uploaded to GEO, will ensure complete reproducibility of the analysis performed.


6. <b>What about the single-cell analysis results? What’s the difference?</b>
    As mentioned before (see section peak feature extraction above), in single-cell analysis, the differences (distance values) between all sample’s extracted features profile are to be projected into a 2D plane and clustered based on the projected their 2D positions to one another. After clustering, the peak lists of all samples which are clustered into a same group will be concatenated into one, namely [setname]_[peakset]_[GO/pathway database]_[group#]_ all_peaks _clustered.tsv. To ascertain that the samples are satisfactorily segregated as expected, user can view the MDS-projected 2D scatter plot, namely [setname]_[peakset]_[GO/pathway database]_Term_Ranking _RBO_Distance_MDS_Spectral_Clustering.png.

    <img src="https://raw.githubusercontent.com/mbassalbioinformatics/CaRAS/storage/images/spectral_clustering_guide.png" width="500">

    Above is an example of MDS-projected 2D plot, showing a good segregation by spectral clustering of 2 different populations with 20 samples each. Besides the fact that spectral clustering works nicely on these samples 2D distribution, this also means that the algorithm of determining the optimal number by maximum eigengap value is accurate (because in this example, the optimal number of clusters was automatically estimated by CaRAS). In cases where the estimation is off (e.g., 3 clusters), users can explicitly state the optimal number of clusters, which is 2 in this case, via --clustnum flag in peak_feature_extractor.py and rerun the script. Beforehand, if the user already knows how many clusters to expect even without looking at the plot above first, users can explicitly state the expected number of clusters via --clustnum in the CaRAS command line.

    Upon agreeable clustering results, a group-based gene ontology enrichment analysis is performed which results are stored in folder 22_peaks_processing, reflecting the collective cellular roles of the DNA-binding protein in each distinct population. Later down the workflow, motif enrichment analyses by HOMER and MEME are also performed in a group-based manner, resulting in the enrichment of DNA-binding motifs of the target protein in each distinct population. 

<br>

## Manuals and Citations
If you use CaRAS in your analysis, please cite us and all the following programs.

| Program | Reference |
|-|-|
| CaRAS<br>v1.0 | Guide: https://github.com/mbassalbioinformatics/CaRAS/wiki/CaRAS-Guide<br>Github: https://github.com/mbassalbioinformatics/CaRAS |
| Python3<br>3.7.x / 3.8.x | We have noted in our testing that there is a change in python 3.8 on macOS in how multi-threading is handled which breaks CaRAS.  As such, for macOS installs you must ensure that ptyhon3.7.x is installed.  If using our installation guides, the provided yml files will ensure all the correct dependencies and requirements are met automatically. |
| FastQC<br>v0.12.1 | Guide: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/<br>GitHub: https://github.com/s-andrews/FastQC |
| Clumpify<br>v38.18 (BBmap) | Introduction: https://www.biostars.org/p/225338/<br>Guide: https://jgi.doe.gov/data-and-tools/bbtools/bb-tools-user-guide/clumpify-guide/<br>GitHub: https://github.com/BioInfoTools/BBMap/blob/master/sh/clumpify.sh<br>Citation: https://www.osti.gov/biblio/1241166-bbmap-fast-accurate-splice-aware-aligner
| BBDuk<br>v38.18 (BBmap) | Introduction: http://seqanswers.com/forums/showthread.php?t=42776<br>Guide: https://jgi.doe.gov/data-and-tools/bbtools/bb-tools-user-guide/bbduk-guide/<br>GitHub: https://github.com/BioInfoTools/BBMap/blob/master/sh/bbduk.sh<br>Citation: https://www.osti.gov/biblio/1241166-bbmap-fast-accurate-splice-aware-aligner
| Trimmomatic<br>v0.39 | Guide: http://www.usadellab.org/cms/?page=trimmomatic<br>Downloadable manual page: http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf<br>GitHub: https://github.com/timflutre/trimmomatic<br>Citation: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4103590/ |
| bwa<br>v0.7.17 | Guide: http://bio-bwa.sourceforge.net/bwa.shtml<br>GitHub: https://github.com/lh3/bwa<br>Citation: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2705234/ | 
| samtools view<br>v1.9 (samtools) | Guide: http://www.htslib.org/doc/samtools-view.html<br>GitHub: https://github.com/samtools/samtools<br>Citation: https://pubmed.ncbi.nlm.nih.gov/19505943/<br> | 
| deeptools<br>plotFingerprint<br>v3.5.2 (deepTools) | Guide: https://deeptools.readthedocs.io/en/develop/content/tools/plotFingerprint.html<br>Citation: https://academic.oup.com/nar/article/44/W1/W160/2499308?login=true |
| MACS2<br>v2.2.7.1 | Guide: https://hbctraining.github.io/Intro-to-ChIPseq/lessons/05_peak_calling_macs.html<br>Citation: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2732366/<br>GitHub: https://github.com/macs3-project/MACS/wiki |
| GEM<br>v2.7 | Guide: https://groups.csail.mit.edu/cgs/gem/<br>GitHub: https://github.com/gifford-lab/GEM<br>Citation: https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1002638 |
| SICER2<br>v1.0.2 | Guide: https://zanglab.github.io/SICER2/<br>GitHub: https://github.com/bioinf/SICER2<br>Citation: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2732366/ |
| SEACR<br>v1.3 | GitHub: https://github.com/FredHutch/SEACR<br>Citation: https://epigeneticsandchromatin.biomedcentral.com/articles/10.1186/s13072-019-0287-4 |
| HOMER<br>findPeaks<br>v4.11 (HOMER) | Guide: http://homer.ucsd.edu/homer/ngs/peaks.html<br>Citation: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2898526/ |
| Genrich<br>v0.6.1 | Guide: https://informatics.fas.harvard.edu/atac-seq-guidelines.html<br>GitHub: https://github.com/jsh58/Genrich |
| HOMER<br>mergePeaks<br>v4.11 (HOMER) | Guide: http://homer.ucsd.edu/homer/ngs/mergePeaks.html<br>Citation: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2898526/ |
| HOMER<br>annotatePeaks<br>v4.11 (HOMER) | Guide: http://homer.ucsd.edu/homer/ngs/annotation.html<br>Citation: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2898526/ |
| IDR<br>v2.0.4.2 | GitHub: https://github.com/nboley/idr<br>Citation: https://projecteuclid.org/journals/annals-of-applied-statistics/volume-5/issue-3/Measuring-reproducibility-of-high-throughput-experiments/10.1214/11-AOAS466.full |
| HOMER<br>findMotifsGenome<br>v4.11 (HOMER) | Guide: http://homer.ucsd.edu/homer/ngs/peakMotifs.html<br>Citation: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2898526/
| MEME<br>meme-chip<br>V5.0.5 (MEME) | Guide: https://meme-suite.org/meme/doc/meme-chip.html<br> Citation: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2703892/ | 