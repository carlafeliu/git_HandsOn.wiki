# EN‐TEx ATAC‐seq data: downstream analyses
## Move to folder ATAC-seq, and create folders to store bigBed data files and peaks analyses files. Make sure the files are organized in a consistent way as done for ChIP-seq.

First we need run the docker container and prepare directories

<pre><code>sudo docker run -v $PWD:$PWD -w $PWD --rm -it dgarrimar/epigenomics_course 
git clone https://github.com/bborsari/epigenomics_uvic</code></pre>


Create the folders needed for the storage of the different files:

<pre><code>cd epigenomics_uvic
mkdir ATAC-seq
cd ATAC-seq
mkdir data
mkdir data/bigBed.files
mkdir analyses
mkdir data/bed.files
mkdir annotation
mkdir annotation/peaks.analysis
</code></pre>

## Retrieve from a newly generated metadata file ATAC-seq peaks (bigBed narrow, pseudo replicated peaks, assembly GRCh38) for stomach and sigmoid_colon for the same donor used in the previous sections.

Get link metadata and search for each field. See the header.

<pre><code> ../bin/download.metadata.sh "https://www.encodeproject.org/metadata/?replicates.library.biosample.donor.uuid=d370683e-81e7-473f-8475-7716d027849b&status=released&status=submitted&status=in+progress&biosample_ontology.term_name=sigmoid+colon&biosample_ontology.term_name=stomach&assay_title=ATAC-seq&type=Experiment&files.analyses.status=released&files.preferred_default=true"

head -1 metadata.tsv | awk 'BEGIN{FS=OFS="\t"}{for (i=1;i<=NF;i++){print $i, i}}'</code></pre>

### Download peak calling
<pre><code> grep -F ATAC-seq metadata.tsv |\
grep -F "bigBed_narrowPeak" |\
grep -F "pseudoreplicated_peaks" |\
grep -F "GRCh38" |\
awk 'BEGIN{FS=OFS="\t"}{print $1, $11, $23}' |\
sort -k2,2 -k1,1r |\
sort -k2,2 -u > analyses/bigBed.peaks.ids.txt</code></pre>

We obtain the ids ENCFF287UHP for sigmoid_colon	and ENCFF762IFP	for stomach. 
Now, we can obtain the bigBed peak calling files from these ids:

<pre><code>cut -f1 analyses/bigBed.peaks.ids.txt |\
while read filename; do
  wget -P data/bigBed.files "https://www.encodeproject.org/files/$filename/@@download/$filename.bigBed"
done </code></pre>

### Check the integrity of the downloaded files using md5sum:

<pre><code> ../bin/selectRows.sh <(cut -f1 analyses/bigBed.peaks.ids.txt) metadata.tsv | cut -f1,46 > data/bigBed.files/md5sum.txt

cat data/bigBed.files/md5sum.txt |\
while read filename original_md5sum; do 
  md5 data/bigBed.files/"$filename".bigBed |\
  awk -v filename="$filename" -v original_md5sum="$original_md5sum" 'BEGIN{FS=" "; OFS="\t"}{print filename, original_md5sum, $1}' 
done > tmp 
mv tmp data/bigBed.files/md5sum.txt

awk '$2!=$3' data/bigBed.files/md5sum.txt</code></pre>

### Aggregation plot

<pre><code>wget -P annotation "https://www.encodeproject.org/files/gencode.v24.primary_assembly.annotation/@@download/gencode.v24.primary_assembly.annotation.gtf.gz"

#uncompress the file
gunzip annotation/gencode.v24.primary_assembly.annotation.gtf.gz</code></pre>

Despres:

Convert bigBed files to BED files:

<pre><code>cut -f1 analyses/bigBed.peaks.ids.txt |\
while read filename; do
  bigBedToBed data/bigBed.files/"$filename".bigBed data/bed.files/"$filename".bed
done</code></pre>



