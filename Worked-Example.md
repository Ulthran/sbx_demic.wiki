In this example we will install and setup sunbeam, install this extension and it's dependency, and run the pipeline to produce a PTR (peak-to-trough ratio) estimate for the given samples.

# Installing sunbeam and extensions

This should be fairly straightforward and is well documented by sunbeam's docs [here](https://sunbeam.readthedocs.io/en/latest/usage.html#id1). Run the sunbeam tests to make sure everything installed correctly. Next we need to install [sbx_demic](https://github.com/Ulthran/sbx_demic) and [sbx_coassembly](https://github.com/scottdaniel/sbx_coassembly). From the root sunbeam directory and with the sunbeam conda environment active,

```
git clone https://github.com/scottdaniel/sbx_coassembly/ extensions/sbx_coassembly
git clone https://github.com/Ulthran/sbx_demic/ extensions/sbx_demic
```

We can then run the demic tests,

```
cd extensions/sbx_demic
pytest .tests/
cd ../..
```

N.B. As of v0.0.1, the demic tests fail, complaining that 'NA' can't be typecast as an int.

# Setup sunbeam for demic run

Once everything is successfully installed and tested, we can move on to [Setup](https://sunbeam.readthedocs.io/en/latest/usage.html#setup). Activate the sunbeam environment and initialize a new project using test data,

```
source activate sunbeam
mkdir demic_demo
sunbeam init --data_fp extensions/sbx_demic/.tests/data/reads demic_demo
```

If we now run `ls demic_demo`, there should be two files: samples.csv and sunbeam_config.yml,

### samples.csv

```
TEST1,/mnt/d/Penn/sunbeam-stable/data/demic_data/reads/TEST1_R1.fastq.gz,/mnt/d/Penn/sunbeam-stable/data/demic_data/reads/TEST1_R2.fastq.gz
TEST2,/mnt/d/Penn/sunbeam-stable/data/demic_data/reads/TEST2_R1.fastq.gz,/mnt/d/Penn/sunbeam-stable/data/demic_data/reads/TEST2_R2.fastq.gz
TEST3,/mnt/d/Penn/sunbeam-stable/data/demic_data/reads/TEST3_R1.fastq.gz,/mnt/d/Penn/sunbeam-stable/data/demic_data/reads/TEST3_R2.fastq.gz
TEST4,/mnt/d/Penn/sunbeam-stable/data/demic_data/reads/TEST4_R1.fastq.gz,/mnt/d/Penn/sunbeam-stable/data/demic_data/reads/TEST4_R2.fastq.gz
TEST0,/mnt/d/Penn/sunbeam-stable/data/demic_data/reads/TEST0_R1.fastq.gz,/mnt/d/Penn/sunbeam-stable/data/demic_data/reads/TEST0_R2.fastq.gz
```

### sunbeam_config.yml

```
# SOME COMMENTS
all:
  root: /path/to/sunbeam-stable/demic_demo
  output_fp: sunbeam_output
  samplelist_fp: samples.csv
  paired_end: true
  download_reads: false
  version: 2.1.1+dev0.g43432e1.d20220208
.
.
.
```

Be sure to change all.paired_end to true if it isn't already. Now we need to add the extension configs to sunbeam_config.yml,

```
cat extensions/sbx_coassembly/config.yml >> demic_demo/sunbeam_config.yml
cat extensions/sbx_demic/config.yml >> demic_demo/sunbeam_config.yml
```

Now we should have this at the end of sunbeam_config.yml (copy and paste the sbx_demic.extras parameters to your sunbeam_config.yml),

```
sbx_coassembly:
  threads: 4
  group_file: ''
sbx_demic:
  threads: 4 #--thread_num
  keepall: FALSE #--output_all
  extras: "-W 701 -D 50 -L 31" # Other parameters passed to DEMIC.pl
# MORE COMMENTS
```

# Running sunbeam with demic

We should now be ready to run the full pipeline,

```
sunbeam run all_demic --use-conda --configfile demic_demo/sunbeam_config.yml
```

N.B. Run the above command with `--dag` on the end to produce the DAG for this pipeline. You can copy/paste the output into a graph viewer such as [this](https://dreampuf.github.io/GraphvizOnline).

Once this has finished running, the output PTR values should be available in the sunbeam_output directory,

```
cat demic_demo/sunbeam_output/mapping/demic/DEMIC_OUT/all_PTR.txt
```

### all_PTR.txt

```
	TEST0	TEST1	TEST2	TEST3	TEST4
all_final_contigs	2.9459	2.9459	2.9459	2.9459	2.9459
```