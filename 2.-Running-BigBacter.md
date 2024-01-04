## Preparing the PopPUNK Database (Only performed once per species)
BigBacter uses PopPUNK to cluster isolates prior to SNP analysis. This means that a PopPUNK database must exist for your species in order to use BigBacter. There are several pre-made PopPUNK [databases](https://www.bacpop.org/poppunk/) available. If a database does not exist for your species, you can create one following the instructions provided [here](https://poppunk.readthedocs.io/en/latest/index.html).

Ideally, you should only need to add a PopPUNK database once for each species. Once a database has been configured, it will be updated each time you run new samples through BigBacter (assuming you save 'i.e. push' your results). This is one of the key features of BigBacter and is intended to simplify the bacterial surveillance process.
 
### Step 1. Download or create the PopPUNK database
Download your species specific PopPUNK databases from [here](https://www.bacpop.org/poppunk/) or create one followig the PopPUNK [manual](https://poppunk.readthedocs.io/en/latest/index.html).

### Step 2. Prepare a samplesheet containing the database information
PopPUNK databases are added to your BigBacter database using a samplesheet containing the species name and the path to the PopPUNK database (see below). This only has to be peformed once for each species! The database can be supplied as gzip or bzip compressed tar files or as the uncompressed directory. The PopPUNK database will be reformatted and saved to a taxa-specific directory within your BigBacter database (e.g., `$PWD/db/Acinetobacter_baumannii/pp_db/0000000000.tar.gz`). An example of this samplesheet using gzip, bzip, and uncompressed PopPUNK databases is shown below.

`pp_db_list.csv`:
```csv
taxa,pp_db
Acinetobacter_baumannii,abaumannii_db.tar.gz
Escherichia_coli,ecoli_db.tar.bz2
Staphylococcus_aureus,staph_db/
```
### Step 3. Run the BigBacter `PREPARE_DB` workflow to add the PopPUNK database to your BigBacter database:
Run the command below using the the samplesheet created above, changing inputs where appropriate. 
> **Note:** It is recommended that all database files be saved to a common directory (i.e., the BigBacter database). BigBacter will automatically split these files into taxa-specific directories and update them each time the pipeline is run.

```bash
nextflow run https://github.com/DOH-JDJ0303/bigbacter-nf \
   -entry PREPARE_DB \
   --input pp_db_list.csv \
   --db $PWD/db
```
## Prepare your samples (Performed each time)
Once you have PopPUNK databases configured for each of your species of interest, you are ready to start running samples through BigBacter. The process below is what you will perform each time you want to run BigBacter on a new set of isolates. There is no need to include historic isolates, as BigBacter keeps track of all historic isolates for you! (assuming you saved 'i.e. pushed' results from your previous runs)

It is best practice to run samples through a generic bacterial analysis pipeline, such as [PHoeNIx](https://github.com/CDCgov/phoenix), [Bactopia](https://github.com/bactopia/bactopia), or [TheiaProk](https://github.com/theiagen/public_health_bioinformatics), prior to running BigBacter. This will generate the necessary input files (trimmed reads and an assembly), in addition to providing an initial QC check and species classification.

### Step 1. Prepare a samplesheet containing sample information
> **Note:** Steps 4-5 are run each time new samples are available.

`samplesheet.csv`:
```csv
sample,taxa,assembly,fastq_1,fastq_2
sample1,Acinetobacter_baumannii,sample1.fasta,sample1_R1.fastq.gz,sample1_R2.fastq.gz
sample2,Escherichia_coli,sample2.fasta,sample2_R1.fastq.gz,sample2_R2.fastq.gz
sample3,Staphylococcus_aureus,sample3.fasta,sample3_R1.fastq.gz,sample3_R2.fastq.gz
```

### Step 2. Run the main BigBacter workflow:
```bash
nextflow run https://github.com/DOH-JDJ0303/bigbacter-nf \
    --input samplesheet.csv \
    --outdir $PWD/results \
    --db $PWD/db
```
### Step 3. Check your results & push ("save") the new changes.
If you are satified with your results, you can push the new samples to your BigBacter database. This can be done by re-running the command in step 5 with the "-resume" and "--push true" flags. This is designed to avoid accidently adding poor quality samples to your database. If you are not worried about this, you can just run "--push true" during step 5. These samples will now be saved in your database and will be automatically included in any future analyses involving that species/cluster.
```bash
nextflow run https://github.com/DOH-JDJ0303/bigbacter-nf \
    --input samplesheet.csv \
    --outdir $PWD/results \
    --db $PWD/db \
    --push true \
    -resume
```