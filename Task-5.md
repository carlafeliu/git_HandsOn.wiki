# Task 1: Create a folder regulatory_elements inside epigenomics_uvic. This will be the folder where you store all your subsequent results. 

<pre><code> mkdir regulatory_elements </code></pre>

# Task 2: Distal regulatory regions are usually found to be flanked by both H3K27ac and H3k4me1. From your starting catalogue of open regions in each tissue, select those that overlap peaks of H3K27ac and H3K4me1 in the corresponding tissue. You will get a list of candidate distal regulatory elements for each tissue. How many are they?

<pre><code> 
cd regulatory_elements
mkdir data
mkdir data/bigbed.files
mkdir data/bigbed.files/H3K27ac
mkdir data/bigbed.files/H3K4me1
mkdir analyses
mkdir analyses/peaks.analyses</code></pre>

* Download the peaks for **H3K4me1** and then obtain its bidBed conversion:

<pre><code>
grep -F H3K4me1 ../CHIP-seq/metadata.tsv |\
grep -F "bigBed_narrowPeak" |\
grep -F "pseudoreplicated_peaks" |\
grep -F "GRCh38" |\
awk 'BEGIN{FS=OFS="\t"}{print $1, $11, $23}' |\
sort -k2,2 -k1,1r |\
sort -k2,2 -u > analyses/bigBed.peaks.H3K4me1.ids.txt

cut -f1 analyses/bigBed.peaks.H3K4me1.ids.txt |\
while read filename; do
  wget -P data/bigBed.files/H3K4me1 "https://www.encodeproject.org/files/$filename/@@download/$filename.bigBed"
done</code></pre>

* Download the peaks for **H3K27ac** and then obtain its bidBed conversion:

<pre><code>
grep -F H3K27ac ../CHIP-seq/metadata.tsv |\
grep -F "bigBed_narrowPeak" |\
grep -F "pseudoreplicated_peaks" |\
grep -F "GRCh38" |\
awk 'BEGIN{FS=OFS="\t"}{print $1, $11, $23}' |\
sort -k2,2 -k1,1r |\
sort -k2,2 -u > analyses/bigBed.peaks.H3K27ac.ids.txt

cut -f1 analyses/bigBed.peaks.H3K27ac.ids.txt |\
while read filename; do
  wget -P data/bigBed.files/H3K27ac "https://www.encodeproject.org/files/$filename/@@download/$filename.bigBed"
done</code></pre>

Convert bigBed files to bed files:

* H3K4me1: 
<pre><code> cut -f1 analyses/bigBed.peaks.H3K4me1.ids.txt |\
while read filename; do
  bigBedToBed data/bigBed.files/H3K4me1/"$filename".bigBed data/bed.files/H3K4me1/"$filename".bed
done</code></pre>

* H3K27ac:
<pre><code> cut -f1 analyses/bigBed.peaks.H3K27ac.ids.txt |\
while read filename; do
  bigBedToBed data/bigBed.files/H3K27ac/"$filename".bigBed data/bed.files/H3K27ac/"$filename".bed
done</code></pre>

Intersect analysis using BEDtools:

* For H3K4me1 in sigmoid colon:
<pre><code>bedtools intersect -a ../ATAC-seq/analyses/non.gene.peaks.sigmoid_colon.ATAC-seq.bed -b data/bed.files/H3K4me1/ENCFF724ZOF.bed -u |\
sort -u > analyses/peaks.analyses/genes.peaks.overlap.sigmoid_colon.txt</code></pre>

<pre><code>wc -l analyses/peaks.analyses/genes.peaks.overlap.sigmoid_colon.txt </code></pre>

Result: 18781 peaks

* For H3K4me1 in stomach: 
<pre><code>bedtools intersect -a ../ATAC-seq/analyses/non.gene.peaks.stomach.ATAC-seq.bed -b data/bed.files/H3K4me1/ENCFF372FFI.bed -u |\
sort -u > analyses/peaks.analyses/genes.peaks.overlap.stomach.txt </code></pre>

<pre><code>wc -l analyses/peaks.analyses/genes.peaks.overlap.stomach.txt</code></pre>

Result: 11115 peaks

* For H3K27ac in sigmoid colon:
<pre><code>bedtools intersect -a ../ATAC-seq/analyses/non.gene.peaks.sigmoid_colon.ATAC-seq.bed -b data/bed.files/H3K27ac/ENCFF872UHN.bed -u |\
sort -u > analyses/peaks.analyses/genes.peaks.overlap.H3K27ac.sigmoid_colon.txt</code></pre>

<pre><code>wc -l analyses/peaks.analyses/genes.peaks.overlap.H3K27ac.sigmoid_colon.txt </code></pre>

Result: 18564 peaks

* For H3K27ac in stomach: 
<pre><code>bedtools intersect -a ../ATAC-seq/analyses/non.gene.peaks.stomach.ATAC-seq.bed -b data/bed.files/H3K27ac/ENCFF977LBD.bed -u |\
sort -u > analyses/peaks.analyses/genes.peaks.overlap.H3K27ac.stomach.txt </code></pre>

<pre><code>wc -l analyses/peaks.analyses/genes.peaks.overlap.H3K27ac.stomach.txt </code></pre>

Result: 15589 peaks

# Task 3: Focus on regulatory elements that are located on chromosome 1, and generate a file regulatory.elements.starts.tsv that contains the name of the regulatory region (i.e. the name of the original ATAC-seq peak) and the start (5') coordinate of the region.

<pre><code> mkdir chr1 </code></pre>

Select the peaks of chromosome 1 for Sigmoid Colon

<pre><code>
grep -F “chr1” analyses/peaks.analyses/genes.peaks.overlap.sigmoid_colon.txt |\ 
awk 'BEGIN{FS=OFS="\t"} {print $4,$2}’ > analyses/peaks.analyses/regulatory.elements.starts.sigmoid_colon.tsv

wc -l regulatory.elements.starts.sigmoid_colon.tsv ## Result: 10734 peaks



## Select the peaks found in chr1 for sigmoid tissue.
<pre><code>grep -w chr1 data/total_sigmoid.bed |\
awk '{print $4 "\t" $2}' > chr1/regulatory.elements.sigmoid.starts.tsv

wc -l chr1/regulatory.elements.sigmoid.starts.tsv</code></pre>

Results: 1521 regulatory elements on chr1 in sigmoid colon tissue

## Select the peaks found in chr1 for stomach tissue.
<pre><code>grep -w chr1 data/total_stomach.bed |\
awk '{print $4 "\t" $2}' > chr1/regulatory.elements.stomach.starts.tsv

wc -l chr1/regulatory.elements.stomach.starts.tsv</code></pre>

Results: 987 regulatory elements on chr1 in stomach tissue

# Task 4: Focus on protein-coding genes located on chromosome 1. From the BED file of gene body coordinates that you generated, prepare a tab-separated file called gene-starts.tsv which will store the name of the gene in the first column, and the start coordinate of the gene on the second column. 

<pre><code> grep -w chr1 ../ATAC-seq/annotation/gencode.v24.protein.coding.gene.body.bed| awk 'BEGIN{FS=OFS="\t"}{if ($6=="+"){start=$2} else {start=$3}; print $4, start}' > gene.start.tsv

head gene.start.tsv</code></pre>

Results:
ENSG00000186092.4	69090
ENSG00000279928.1	182392
ENSG00000279457.3	200322
ENSG00000278566.1	451678
ENSG00000273547.1	686654
ENSG00000187634.10	924879
ENSG00000188976.10	959309
ENSG00000187961.13	960586
ENSG00000187583.10	966496
ENSG00000187642.9	982093

# Task 5: Download or copy this python script inside the epigenomics_uvic/bin folder. Have a look at the help page of this script to understand how it works.

Create the script and move to bin folder:
<pre><code> atom get.distance.py
mv get.distance.py ../bin</code></pre>

Have look at the help page of this script to understand how it works:
<pre><code>python ../bin/get.distance.py -h</code></pre>

This script takes as input two distinct arguments: 1) --input corresponds to the file gene.starts.tsv (i.e. the file you generated in Task #4); 2) --start corresponds to the 5' coordinate of a regulatory element. Complete the python script so that for a given coordinate --start the script returns the closest gene, the start of the gene and the distance of the regulatory element.

To make sure your script is working fine, run the following command:

<pre><code>python ../bin/get.distance.py --input gene.starts.tsv --start 980000</code></pre>

ESCRIURE QUE HEM AFEGIT A L'SCRIPT

Result:

# Task 6: For each regulatory element contained in the file regulatory.elements.starts.tsv, retrieve the closest gene and the distance to the closest gene using the python script you created above. Use the command below as a starting point.


<pre><code>for tissue in stomach sigmoid_colon; do cat chr1/regulatory.elements.$tissue.starts.tsv |\
while read element start; do python ../bin/get.distance.py --input analyses/gene.starts.tsv --start $start done > analyses/peaks.analyses/regulatoryElements.genes.distances.$tissue.tsv 
done</code></pre>

# Task 7: Use R to compute the mean and the median of the distances stored in regulatoryElements.genes.distances.tsv

Open R:
<pre><code> R </code></pre>

<pre><code>sigmoid_colon.Distances <- read.table("analyses/peaks.analyses/regulatoryElements.genes.distances.sigmoid_colon.tsv", sep="\t")

stomach.Distances <- read.table(""analyses/peaks.analyses/regulatoryElements.genes.distances.stomach.tsv", sep="\t")</code></pre>

* For sigmoid colon:

<pre><code>mean <- mean(sigmoid_colon.Distances[,2])
mean</code></pre>
Result:

<pre><code>median <- median(sigmoid_colon.Distances[,2])
median</code></pre>

* For stomach:

<pre><code>mean <- mean(stomach.Distances[,2])
mean</code></pre> 

Result: 

<pre><code>median <- median(stomach.Distances[,2])
median</code></pre>

Result:

