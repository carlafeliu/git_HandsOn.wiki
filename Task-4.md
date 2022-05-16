# EN‐TEx ATAC‐seq data: downstream analyses
## Move to folder ATAC-seq, and create folders to store bigBed data files and peaks analyses files. Make sure the files are organized in a consistent way as done for ChIP-seq.

First we need run the docker container and prepare directories

> `sudo docker run -v $PWD:$PWD -w $PWD --rm -it dgarrimar/epigenomics_course.   
> git clone https://github.com/bborsari/epigenomics_uvic`

Create the folders needed for the storage of the different files:

>`cd epigenomics_uvic`
> `mkdir ATAC-seq`
