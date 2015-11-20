* [Back to FAQ Home](./FAQ)
* [Back to Harvard PGP Home](http://my.pgp-hms.org)

### Researcher Requests for PGP Data


### What data is available through the PGP?

As of September 2015, we have over 200 whole genomes available and over two thousand individuals have completed survey responses. This reference about the available data may help: [PGP Data Summary](https://github.com/PGPHarvard/data-summary/blob/master/README.md).

To see some examples of the datasets, including whole genomes, available through Harvard PGP, you can see our [participant profiles](https://my.pgp-hms.org/users); to see examples of the reports provided as a courtesy to participants, see the [GET-Evidence Reports](http://evidence.pgp-hms.org/genomes); the PGP cell lines are also available from [the Coriell Institute for Medical Research](https://catalog.coriell.org/0/Sections/Collections/NIGMS/PGPs.aspx?PgId=772&coll=GM).

### What traits are covered under the PGP surveys?

The survey questions are [available online](https://github.com/PGPHarvard/pgp-surveys/tree/master/Surveys).

The survey responses are [available as well](https://my.pgp-hms.org/google_surveys) or can be browsed interactively through [Untap](https://workbench.su92l.arvadosapi.com/collections/3ccedff14c04af4d96e41e96648c55e2+3173/html/index.html)

### What should I know about the survey responses?

Anyone enrolled (i.e. they have passed the consent quiz) can take surveys. Surveys can be taken multiple times. Some subset of those who have filled out surveys have also had their genome sequenced.

### What license is the PGP data under?

All genomic and health data available on the Harvard Personal Genome Project page are under a [CC0](https://creativecommons.org/about/cc0) license allowing unencumbered and free use by anyone around the world.  The CC0 license allows for the use of the Harvard Personal Genome Project data without the need for additional permission or the need to credit the Harvard Personal Genome Project.

### Profile Data
Researchers sometimes ask if the profile data is available in a machine-friendly format.

You can try parsing the JSON instead of html, which can be accessed simply by adding "&format=json" to the end of a participant profile, like so:

https://my.pgp-hms.org/profile_public?hex=hu43860C&format=json

Additionally, please see Untap, which contains a snapshot of some of the phenotype data in sqlite3 format.

##Data Snapshots
###Phenotypes
There is a consolidated database of the Harvard PGP available for download:

* [Untap: Consolidated Database for the Harvard PGP](https://workbench.su92l.arvadosapi.com/collections/3ccedff14c04af4d96e41e96648c55e2+3173/html/index.html)

Available in the above link is a **SQLite3 database** (around 140Mb uncompressed) that holds information available from participant profiles along with data retrieved from participant GET-Evidence reports.  Also available are the comma and tab space delimited files used to create the SQLite3 database.  Data is periodically retrieved from the Harvard PGP site and the above link represents the most recent snapshot of the database taken.

The spreadsheets and SQLite3 database only represent most of the data provided by the participants profile, including phenotype data, health record information and genome file locations.  URLs to full genomic data and participant uploaded data (such as 23andMe genotype data, etc.) can be found from participants profiles as well as consulting the appropriate entries in the above consolidated database.  For an introduction to the above database and visualization tool, see the [Untap Introduction page](https://github.com/abeconnelly/untap/blob/master/Introduction.md).

Source code for download and presentation of the above database can be found on the [untap](https://github.com/abeconnelly/untap) repository.

Please feel free to email the Harvard Personal Genome Project staff if you have any questions or run into any problems.

###23andMe Data Snapshot (10 Sept 2015)
https://workbench.su92l.arvadosapi.com/collections/su92l-4zz18-575f0kqveim8ggn

###174 MasterVar Snapshot (05 August 2014)
https://workbench.qr1hi.arvadosapi.com/collections/qr1hi-4zz18-19i6chr3fhfbb95

###179 VCF Snapshot (April 10, 2015)
https://workbench.su92l.arvadosapi.com/collections/su92l-4zz18-ppslk16xrt1fdoo

###179 Complete Genomics Data
https://workbench.su92l.arvadosapi.com/collections/su92l-4zz18-6tvc9csazv33exn

####More info
If you have the Arvados command-line tools installed, you can use arv-get instead.
http://doc.arvados.org/user/tutorials/tutorial-keep-get.html

If you are interested in using [Arvados](arvados.org) to complete your annotation work, you can see a sample annotation pipeline here:
https://workbench.su92l.arvadosapi.com/pipeline_templates/su92l-p5p6p-x2w4hue3jyqyrgt

For more detailed methods about how the VCF and Complete Genomics collections were created, please see:
https://peerj.com/preprints/1426/