## Run the example dataset

To get to know zUMIs, we are providing an example dataset of 1 million reads generated with the SCRB-seq protocol.
```
wget https://github.com/sdparekh/zUMIs/raw/zUMIs-version1/ExampleData/barcoderead_HEK.1mio.fq.gz
wget https://github.com/sdparekh/zUMIs/raw/zUMIs-version1/ExampleData/cDNAread_HEK.1mio.fq.gz
```

If you do not have a STAR index yet, we are providing a dummy index of chromosome 22 build with STAR_2.5.3a for download from Google Drive:

```
wget -c https://drive.google.com/open?id=10z385c-WD5VG5Hhv-dn1gdDT5o527AFE
```
Extract the files after downloading:
```
tar -xvjf reference.tar.bz2
```

Now run zUMIs:
```
bash <path-to-zUMIs>/zUMIs-master.sh -y <test>.yaml 
```

## Setup using the YAML config file

We have simplified starting zUMIs by switching to a config file for zUMIs2.0.
Have a look at [this annotated preset](https://github.com/sdparekh/zUMIs/blob/master/zUMIs.yaml). In case you are not familiar with YAML files and/or prefer to use a graphical user interface for this, we provide a RShiny application to create YAML files.
Run it in your local RStudio...
```
runApp('zUMIs/zUMIs-config_shiny.R')
```
...or use the convenient [online version of the Shiny app](http://shiny.bio.lmu.de:3838/zUMIs-config/).

Note that you will need to provide full paths to each file. Relative paths or use of ~ is discouraged.

Once you have created your config file, the run is started by calling the zUMIs-master script:
```
zUMIs-master -y <myRun.yaml>
```

Find all possible arguments to this script here:
Note that the STAR, samtools, pigz and Rscript executables need to be passed as below, even though they may appear in the YAML file.
```
  USAGE: zUMIs-master.sh [options]
	-h  Print the usage info.

### Required parameters ##

	-y  <YAML config file> : Path to the YAML config file. Required.

### Program paths ##
	-s  <STAR-executable>	 : path to STAR executable in your system. Default: STAR
	-t  <samtools-executable>: path to samtools executable in your system. Default: samtools
  	-p <pigz-executable> 	 : path to pigz executable in your system. Default: pigz
  	-r <Rscript-executable>  : path to Rscript executable in your system. Default: Rscript
	-d  <zUMIs-dir>   	 : Directory containing zUMIs scripts.  Default: path to this script.
```


## Config-file generation using Rshiny

To find out how you can configure the analyis [using the Shiny app](http://shiny.bio.lmu.de:3838/zUMIs-config/), check out the detailed explanations of both [Mandatory parameters](https://github.com/sdparekh/zUMIs/wiki/Setting-Mandatory-parameters-using-Shiny) and [Optional parameters](https://github.com/sdparekh/zUMIs/wiki/Setting-Optional-parameters-using-Shiny).


## Preparing STAR index for mapping

Please refer to the [STAR manual](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf)!

It is not necessary to generate the genome index with specific overhang and splice-site reference, zUMIs passes the GTF file to STAR while mapping to insert junctions on the fly. If you have spike-ins in your dataset, they can either be added in the genome or add on the fly while mapping by giving the path to the according fasta file as an additional reference sequence in the configuration YAML.

Here is an example:

```
STAR --runMode genomeGenerate --runThreadN 16 --genomeDir mm10_STAR5idx_noGTF --limitGenomeGenerateRAM 111000000000 --genomeFastaFiles mm10.fa
```

## Customizing mapping parameters

As default, zUMIs performs conventional or two-pass (can be set in YAML config file) mapping using STAR with the following parameters:

```
STAR --genomeDir "STARidx" --runThreadN "p" --readFilesCommand zcat --sjdbGTFfile "gtf" --outFileNamePrefix "sample." --outSAMtype BAM Unsorted --outSAMmultNmax 1 --outFilterMultimapNmax 50 --outSAMunmapped Within --sjdbOverhang "readlength - 1" --twopassMode Basic --readFilesIn "cdnaread.filtered.fastq.gz"
```

Note that the read length is automatically detected by zUMIs.

For optimal results, it may be useful to modify mapping parameters, depending on the data and reference at hand.
As an example, data with many splice junctions (eg at sequencing depths >500M reads) may need to increase the limits of splice junctions in STAR. In this case you should supplement your zUMIs config file as such:

```
additional_STAR_params: --limitOutSJcollapsed 2000000 --limitSjdbInsertNsj 2000000
```


