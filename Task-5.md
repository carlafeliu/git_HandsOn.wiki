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



-------------
grep -F H3K4me1 ../ATAC-seq/metadata.tsv | grep -F "bigBed_narrowPeak" |\
grep -F "pseudoreplicated_peaks" | grep -F "GRCh38" |\
awk 'BEGIN{FS=OFS="\t"}{print $1,$10,$22}' | sort -k2,2 -k1,1r |\
sort -k2,2 -u > analyses/bigBed.peaks.H3K4me1.ids.txt

cut -f1 analyses/bigBed.peaks.H3K4me1.ids.txt |\
while read filename; do
  wget -P data/bigBed.files/H3K4me1 "https://www.encodeproject.org/files/$filename/@@download/$filename.bigBed"
done</code></pre>

* Download the peaks for **H3K27ac** and then obtain its bidBed conversion:

<pre><code>grep -F H3K27ac ../ATAC-seq/metadata.tsv | grep -F "bigBed_narrowPeak" |\
grep -F "pseudoreplicated_peaks" | grep -F "GRCh38" |\
awk 'BEGIN{FS=OFS="\t"}{print $1,$10,$22}' | sort -k2,2 -k1,1r |\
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
<pre><code> cut -f1 analyses/bigBed.peaks.H3K27ac.txt |\
while read filename; do
  bigBedToBed data/bigBed.files/H3K27ac/"$filename".bigBed data/bed.files/H3K27ac/"$filename".bed
done</code></pre>

## Acetylation (H3K27ac)
cut -f1 analysis/bigBed.peaksH3K27ac.ids.txt |\
while read filename; do
  bigBedToBed data/bigBed.files/H3K27ac/"$filename".bigBed data/bed.files/H3K27ac/"$filename".bed
done

## Methylation (H3K4me1)
cut -f1 analysis/bigBed.peaksH3K4me1.ids.txt |\
while read filename; do
  bigBedToBed data/bigBed.files/H3K4me1/"$filename".bigBed data/bed.files/H3K4me1/"$filename".bed
done

## Intersect ATAC-sec peaks with methylation and acetylation peaks.

	## For H3K27ac:
bedtools intersect -a ../ATAC-seq/analysis/non.gene.peaks.sigmoid_colon.ATAC-seq.bed -b data/bed.files/H3K27ac/ENCFF872UHN.bed -u > data/bed.files/H3K27ac/intersect_sigmoid.bed

bedtools intersect -a ../ATAC-seq/analysis/non.gene.peaks.stomach.ATAC-seq.bed -b data/bed.files/H3K27ac/ENCFF977LBD.bed -u > data/bed.files/H3K27ac/intersect_stomach.bed

	## For H3K4me1:
bedtools intersect -a ../ATAC-seq/analysis/non.gene.peaks.sigmoid_colon.ATAC-seq.bed -b data/bed.files/H3K4me1/ENCFF724ZOF.bed -u > data/bed.files/H3K4me1/intersect_sigmoid.bed

bedtools intersect -a ../ATAC-seq/analysis/non.gene.peaks.stomach.ATAC-seq.bed -b data/bed.files/H3K4me1/ENCFF844XRN.bed -u > data/bed.files/H3K4me1/intersect_stomach.bed

	## For tissues:
bedtools intersect -a data/bed.files/H3K4me1/intersect_stomach.bed -b data/bed.files/H3K27ac/intersect_stomach.bed -u > data/total_stomach.bed

bedtools intersect -a data/bed.files/H3K4me1/intersect_sigmoid.bed -b data/bed.files/H3K27ac/intersect_sigmoid.bed -u > data/total_sigmoid.bed


Run an intersection analysis using BEDtools:

bedtools intersect -a ../ATAC-seq/analyses/non.gene.peaks.sigmoid_colon.ATAC-seq.bed -b data/bigbed.files/H3K27ac/ENCFF872UHN.bed -u > data/bigbed.files/H3K27ac/intersect_sigmoid.bed


<pre><code>bedtools intersect -a ../ATAC-seq/analyses/bigBed.peaks.ids.txt -b data/bed.files/ENCFF724ZOF.bed data/bed.files/ENCFF872UHN.bed -u |\
sort -u > analyses/peaks.analyses/genes.peaks.overlap.sigmoid_colon.txt</code></pre>