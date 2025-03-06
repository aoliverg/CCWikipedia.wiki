# CCWikipedia

## 1. Introduction

The goal of this piece of software is to create monolingual corpora from Wikipedia pages. The user can select one or more Wikipedia Categories, a level of subcategories from the given categories and a languages. The program will calculate all the Wikipedia articles satisfying these conditions and will give the overall number of categories and articles. Once all this is calculated, the user can start the process of downloading all the articles.

To perform these actions, the program needs a database that is calculated from some files of the English Wikipedia dump (https://dumps.wikimedia.org/enwiki/) (namely the files langlinks.sql.gz and pages-articles.xml.bz2). At the end of this documentation the process of creation of this database is explained.

A copy of this database can be downloaded from [http://lpg.uoc.edu/CCWikipedia/CPfromWiki-20250301.sqlite](http://lpg.uoc.edu/CCWikipedia/CPfromWiki-20250301.sqlite). 


## 2. Downloading the corpus from Wikipedia

To download the corpus from Wikipedia the programa CCWikipedia should be used. This program is distributed in two versions: the Python versin 3 file and an executable file for Windows. A version with GUI interface and a version to be used in the terminal are available.

The Python version can be run in any computer (Windows, Linux and Mac) having a Python version 3 interpreted installed (https://www.python.org/). The following requisites should be installed

```pip3 install lxml wikipedia```

The Windows executable version can be used in any computer with a recent version of Windows.

Once we start the program **createCCWCorpus-GUI**, the following interface appears:

![](https://github.com/aoliverg/CCWikipedia/blob/main/createCCWCorpus-GUI.PNG)

To create the corpus, the following stepts should be performed:

* Select the database (see Introduction) with the button **Select Database**
* Write one or more categories (separated by ",") (the categories should be given in English. To see the available categories you may want to visit https://en.wikipedia.org/wiki/Outline_of_academic_disciplines) in the field **Categories**
* Set a depth level for the related categories in the field **Level**
* Set a language (using the same language codes used in Wikipedia) in the field **Lang**
* Set the path and name of the file that will contain the list of articles using the button **Select article list**. The default name may be kept.
* Set the otuput dir where the files containing the articles will be stored using the button **Output Dir*** 
* Now the button **Calculate** may be clicked to calculate the overall number of categories and articles.
* If you are satisfied with the number of articles, you can clic the button **Download**. The process of downloading the articles may take a long time.

The same action can be performed with the version without GUI interface, using the program **createCCWCorpus.py** in a Terminal. The get the help of the program we can use the option -h.

```
python3 createCCWCorpus.py -h
usage: createCCWCorpus.py [-h] -d FILENAME -c CATEGORIA --level LEVEL --lang LANG -o OUTDIR [-a ARTICLELIST]

Script for the creation of parallel corpora from Wikipedia

optional arguments:
  -h, --help            show this help message and exit
  -d FILENAME, --database FILENAME
                        The CCW sqlite database to use.
  -c CATEGORIA, --categories CATEGORIA
                        The categories to search for (a category or a list of categories separated by ,
  --level LEVEL         The category level depth.
  --lang LANG           The language (two letter ISO code used in Wikipedia.
  -o OUTDIR, --output OUTDIR
                        The name of the sqlite database to be created.
  -a ARTICLELIST, --articlelist ARTICLELIST
                        The name of the text file containing the list of files.
```

## 3. dir2segtext

This auxiliary program allows to select a folder with a series of downloaded Wikipedia articles and create a text file with the segmented content of all the articles. Both the Python v3 program and the executable file for Windows are provided, and a GUI and a Terminal version. If we start the program **dir2segtext-GUI** the following interface shows up:

![](https://github.com/aoliverg/CCWikipedia/blob/main/dir2segtext-GUI.PNG)

To create the segmented text file we have to follow these steps:

* Use the button **Directory** to select the folder where the Wikedia articles are downloaded.
* Use the button **Output file** to select a path and a name for the file containing the segments.
* Use the button **SRX file** to select the Segmentation Rules eXchange file containing the rules for segmentation. One file (segment.srx) is provided with the distribution, but any SRX file can be used.
* Use the SRXLang field to write the name of the language as it is stated in the SRX file (in segment.srx the names should be English, Spanish, French, German, Italian...)
* Click the button **GO!** to start the process.

To see the help of the Terminal version we can use the option -h:

```
python3 dir2segtext.py -h
usage: dir2segtext.py [-h] -d DIR -o OUTPUT -s SRXFILE -l SRXLANG

A script segment all the text files in a directory and save in a single file.

optional arguments:
  -h, --help            show this help message and exit
  -d DIR, --dir DIR     The input dir containing the text files to segment.
  -o OUTPUT, --output OUTPUT
                        The output file.
  -s SRXFILE, --srxfile SRXFILE
                        The SRX file.
  -l SRXLANG, --srxlang SRXLANG
                        The SRX language.
```

## 4. createCCWDatabase

This is a Python script to create the SQLite database needed for using CorpusFromWikipedia. Only expert users need to create this database, as it can be downloaded from http://lpg.uoc.edu/smarterp/CPfromWiki.sqlite. To run the program open a Terminal, go to the directory where the script is located and get the help of the script:

```
python3 createCCWDatabase.py -h
usage: createCCWDatabase.py [-h] -s SKOSCATEGORIES -l LANGLINKSSQLGZ -w WIKIDUMP -o FILENAME

Script for the creation of the database for the programs to creata comparable corpora from Wikipedia

optional arguments:
  -h, --help            show this help message and exit
  -s SKOSCATEGORIES, --skoscategories SKOSCATEGORIES
                        The skos_categories_en.ttl.bz2 file (from https://downloads.dbpedia.org/).
  -l LANGLINKSSQLGZ, --langlinks LANGLINKSSQLGZ
                        The langlinks.sql.gz (from https://dumps.wikimedia.org/enwiki/).
  -w WIKIDUMP, --wikidump WIKIDUMP
                        The pages-articles.xml.bz2 (from https://dumps.wikimedia.org/enwiki/).
  -o FILENAME, --output FILENAME
                        The name of the sqlite database to be created.
  ```     
