i#UNIX Assignment

##Data Inspection

###Attributes of `fang_et_al_genotypes`

```
# I used the head command to check to see if any of the first lines had metadata
$ head -n 3 fang_et_al_genotypes.txt

# I used the WC command which outputs the number of words, lines and characters of the file (if you just want the number of lines you can use the -l option) 
$ wc fang_et_al_genotypes.txt 

#I used awk to find the number of columns in the data set. The "\t" option is specifies my file is tab separated. The NF is a built in awk command that stands for number of fields
$ awk -F "\t" {print NF; exit}' fang_et_al_genotypes.txt

# I inspected the file for the file size
$ ls -lh fang_et_al_genotypes.txt

# I inspected the file to ensure all characters were ASCII characters
$ file fang_et_al_genotypes.txt
```

By inspecting this file I learned that:

1. Using the head command I was able to look a the first three lines of data, which was still and extreemly large amount of data. This was done for general first observation of the data set. 
2. In this file there are 2,783 words, 2,744,038 lines and 11,051,939 characters. Often though the numbers of lines arethe most imporatant. 
3. There were 986 columns in this data set
4. The file size was 81KB
5. All characters in this data set are ASCII characters. The output that was retured was ASCII text, with very long lines.

###Attributes of `snp_position.txt`

```
# I used the same comands for the snp_position.txt as I did for the fang_et_al_genotypes.txt

# I used the head command to check to see if any of the first lines had metadata          
$ head -n 3 snp_position.txt

# I used the WC command which outputs the number of words, lines and characters of the file (if you just want the number of lines you can use the -l option) 
$ wc snp_position.txt 

#I used awk to find the number of columns in the data set. The "\t" option is specifies my file is tab separated. The NF is a built in awk command that stands for number of fields
$ awk -F "\t" {print NF; exit}' snp_position.txt

# I inspected the file for the file size
$ ls -lh snp_position.txt

# I inspected the file to ensure all characters were ASCII characters
$ file snp_position.txt
```

By inspecting this file I learned that:

1. I used the head command to ensure that none of the begining lines were metadata and for general first look inspection of the data set. Using this command I was able to observe the first three lines of the data which was much smaller and more human readable than the fang et al genotype data set
2. In this file there are 984 words, 13,198 lines, and 82,763 characters. Again, the number of lines are usually the most important in data inspection. 
3. This file has 15 columns of data.
4. The file size was 11MB 
5. All characters in the file are ASCII characters. The output that was returned was ASCII text. This is more imporant to check when dealing with nucleotide sequences but it is still good to check before downstream bioinformatics processing. 

##Data Processing

Below I have my code with comments explaining each step for both the maize and teosinte data. 

```
# I used the awk command to search the Fang et al data to separate the maize and teosinte groups. The $3 step looks for the three groups listed in the third column of the data. The NR==1 keeps the header which is needed because that is where the snp IDs are and we need those for later. Then I created a new file named maize genotypes and teosinte genotypes for the respective group names. 
$ awk 'NR==1 || $3 ~ /ZMMIL|ZMMLR|ZMMMR/' fang_et_al_genotypes.txt > maize_genotypes.txt
$ awk 'NR==1 || $3 ~ /ZMPBA|ZMPIL|ZMPJA/' fang_et_al_genotypes.txt > teosinte_genotypes.txt

# I transposed the files using the command given to us in Slack
$ awk -f transpose.awk teosinte_genotypes.txt > transposed_teosinte_genotype.txt
$ awk -f transpose.awk maize_genotypes.txt > transposed_maize_genotype.txt

# Using the snp position file I cut the file so I only had columns 1,3, and 4
$ cut -f 1,3,4 snp_position.txt > snp_position_cut.txt

# With the snp position cut.txt I used the tail -n +2 and the sort -k1,1 to sort by snp ID starting the second line so I didn’t also have the headers sorted. This resulted in the file snp position cut sorted.txt
$ tail -n +2 snp_position_cut.txt | sort -k1,1 > snp_position_cut_sorted.txt

# Next I also sorted both my transposed maize and teosinte genotype.txt files were sorted by the first column as well so they could be joined to the snp file
$ tail -n +2 transposed_maize_genotype.txt | sort -k1,1 > transposed_maize_genotype_sorted.txt
$ tail -n +2 transposed_teosinte_genotype.txt | sort -k1,1 > transposed_teosinte_genotype_sorted.txt

# Now I am able to join the genotype files and the snp files through the first column 
$ join -1 1 -2 1 snp_position_cut_sorted.txt transposed_maize_genotype_sorted.txt > joined_maize.txt
$ join -1 1 -2 1 snp_position_cut_sorted.txt transposed_teosinte_genotype_sorted.txt > joined_teosinte.txt

# To create the loop
$ vim full_loop.sh

# I created a for loop to itterate over each chromosome. The for i in {1..10} is assigning the variable i to each of the 10 chromosomes we are itterating for. To start awk -v chr={i} is telling awk that we are assinging the varible i a chromosome number. This prevents awk from thinking that i = 1 could be 1 or 10. I used awk instead of grep for this reason. Then $2==chr means that column 2 is the chromosome number and we are matching chromosome number i to the chromosome in column 2. I am then piping that to a sort where the data will be sorted numerically for column 3. Then I am sending that to a new file where ${i} is the chromosome number the process itterated over. To order based on decreasing value I used the -k3,3nr so it was only the third column that was sorted in reversed order. For the decreasing files I also used the sed command to change the ? to - for missing data of the nucleotides. I didn’t need to use the sed command for the increasing files becuase the default for missing data is ? 
#/bin/bash
for i in {1..10}
do 
        awk -v chr=${i} '$2==chr' joined_maize.txt | sort -k3,3n > maize_chr${i}_increase.txt
        awk -v chr=${i} '$2==chr' joined_teosinte.txt | sort -k3,3n > teosinte_chr${i}_increase.txt
        awk -v chr=${i} '$2==chr' joined_maize.txt | sort -k3,3nr | sed 's/?/-/g' > maize_chr${i}_decrease.txt
        awk -v chr=${i} '$2==chr' joined_teosinte.txt | sort -k3,3nr | sed 's/?/-/g' > teosinte_chr${i}_decrease.txt
done


# to initate the loop 
$ chmod +x full_loop.sh

# to run the loop
$ ./full_loop.sh

# file number check post loop make sure there were 40 files created from the loop
$ ls *_chr*.txt | wc -l

# I did a couple of random checks to make sure everything appeared to be in the correct format
$ head -n 5 maize_chr1_increase.txt | cut -f 1-4
$ head -n 5 maize_chr6_decrease.txt | cut -f 1-4
$ head -n 5 teosinte_chr3_increase.txt | cut -f 1-4
$ head -n 5 teosinte_chr10_decrease.txt | cut -f 1-4

# I didn’t know if the unknown positions were going to say unknown or be a ? like the missing nucelotides so I used the grep command bascially search the document for “?” and “unknown”
$ grep “?” joined_maize.txt | head -n 5
$ grep "unknown" joined_maize.txt | head -n 5

# To find all the SNPs with unknown positions I used awk match column 3 with the word unknown
$ awk '$3 ~ "unknown"' joined_maize.txt > maize_snp_unknown.txt
$ awk '$3 ~ "unknown"' joined_teosinte.txt > teosinte_snp_unknown.txt

# I didn’t know if the multiple positions were going to say multiple so I used the grep command again to search the document for “multiple”
$ grep “multiple” joined_maize.txt | head -n 5

# To find all the SNPs with multiple positions I used the awk command to match column 3 with the word multiple
$ awk '$3 ~ "multiple"' joined_maize.txt > maize_snp_multiple.txt
$ awk '$3 ~ "multiple"' joined_teosinte.txt > teosinte_snp_multiple.txt

```
All files in GitHub are as they were named in this document. I also included all precursor files and the loop file. 
