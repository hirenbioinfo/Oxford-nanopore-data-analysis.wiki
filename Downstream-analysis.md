# Tutorial for antibiotic resistance gene finding  

## ABR gene finding by using using abricate

Once you have assembled genome in hand you can use [abricate](https://github.com/tseemann/abricate)for easy and fast screening for antibiotic resistance gene. 

To install this package with conda run one of the following:
```
conda install -c bioconda abricate 
conda install -c bioconda/label/cf201901 abricate 

```
best practice 

```
 **Run abricate on each .fa file**

 abricate 1.fna > 1.tab
 abricate 2.fna > 2.tab
 .......................
```
By using a for loop 

```
for F in *.fasta; do 
  N=$(basename $F .fasta) ; 
  abricate --db plasmidfinder $F > $N.tab ; 
done

```
**Combine the result** 

```
% abricate --summary 1.tab 2.tab
or abricate --summary *tab > out_combined_all.tab

```
## ABR gene finding by using using CARD

For more information : https://github.com/arpcard

## ABR gene finding using Resfinder 

For more information : https://cge.cbs.dtu.dk/services/ResFinder/

## ABR gene finding using arg-annot 

For more inforamtion http://backup.mediterranee-infection.com/article.php?laref=282&titre=arg-annot

## ABR gene finding by using LS-BSR pipeline (here you can add your customised database for gene screening)

For more information https://github.com/jasonsahl/LS-BSR

## ABR gene finding using Patric annotation server

For more information: https://docs.patricbrc.org/user_guides/data/data_types/antimicrobial_resistance.html

## Mass screening of contigs for antimicrobial resistance or virulence genes
https://github.com/tomdeman-bio/Sequence-Search-Tool-for-Antimicrobial-Resistance-SSTAR-


````
#### Contact
For assistance, feedback or suggestions please contact me via hiren.ghosh@dsmz.de
````