# Antibiotic resistance gene finding

Once you have assembled genome in hand you can use [abricate](https://github.com/tseemann/abricate)for easy and fast screening for antibiotic resistance gene. 

To install this package with conda run one of the following:
```
conda install -c bioconda abricate 
conda install -c bioconda/label/cf201901 abricate 

```

best practice 

```
# Run abricate on each .fa file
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