## RATT - Transferencia de anotación
Este programa transfiere la anotación de un genoma hacia otro. Solo utilizaremos la opción para "especies" similares.

### Descargar RATT
```
svn co "https://svn.code.sf.net/p/ratt/code/" ratt-code

Si hay problemas instalar el paquete "subversion"
sudo apt-get install subversion
```
## Instalar MUMMER
https://mummer4.github.io/install/install.html

Link de descarga

https://github.com/mummer4/mummer/releases/download/v4.0.0beta2/mummer-4.0.0beta2.tar.gz

Descomprimir la carpeta. Tratar de hacerlo en una carpeta que no sea home (~)

```
./configure --prefix=Path al directorio donde se instalará el programa en mi caso sería
./configure --prefix=/mnt/c/Users/pipor/Desktop/coronavirus/mummer-4.0.0beta2 
make
make install
```
## Configurar RATT
Entrar al archivo de configuración bashrc con el comando ``nano ~/.bashrc`` desde cualquier ubicación. En la última línea pegar este código 
```
export PATH=${PATH}:/mnt/c/Users/pipor/Desktop/coronavirus/mummer-4.0.0beta2
RATT_HOME=~/ratt-code 
```
En mi caso el folder ``ratt-code`` está en mi home (~), pero nuevamente, no lo recomiendo.

Luego actualizar el archivo de configuración con el comando ``source ~/.bashrc``

## Modificar un archivo perl
Dentro de la carpeta ``ratt-code`` se encuentra el archivo ``main.ratt.pl``. Este archivo debe ser modificado en la línea 229. Para encontrarla usar ``nano -l main.ratt.pl``
https://www.biostars.org/p/357030/
```
229
DICE     if (defined(@{$$ref_shift{$refName}})) {
---
DEBE DECIR     if (@{$$ref_shift{$refName}}) {
```
Sobre-escribir el archivo usando ``Ctrl+O`` y manteniendo el nombre ``main.ratt.pl``


## Ejecutar RATT

Crea una carpeta donde debes poner el genoma que quieres anotar. Yo la llamé ``test``. El genoma tiene que estar en formato fasta. Como ejemplo usaré el genoma de-novo que obtuve a partir de los reads que subió el INS en BioProject 
https://trace.ncbi.nlm.nih.gov/Traces/sra/?run=SRR11508492

También necesitamos un archivo con la anotación del genoma. Este archivo tiene que estar en formar EMBL. Y debe ir en una carpeta a la que llamé ``embl``. Lo obtuve desde el ENA usando el código de acceso MN908947.3 https://www.ebi.ac.uk/ena/browser/view/MN908947 A este archivo le puse de nombre ``reference.embl``
```
Estoy dentro del folder 03 por eso uso los dos puntos (..)
El archivo sh llama al archivo perl que modificamos anteriormente.
La carpeta con el genoma de referencia es embl
El nombre de mi archivo es denovo.fasta
El nombre del análisis será 03
El tipo de análisis es Strain, para cepas muy cercanas, pero creo que se podría usar Assembly, ver al final.

../start.ratt.sh ../embl/ denovo.fasta 03 Strain  
``` 
El análisis creará varios archivos
```
03.Denovo_re_assembly_Peru_SRR11508492.Report.gff
03.Denovo_re_assembly_Peru_SRR11508492.tmp2.embl
Reference.6787.fasta
nucmer.03.delta
query.6787
03.Denovo_re_assembly_Peru_SRR11508492.Report.txt
03.reference.NOTTransfered.embl
Sequences
nucmer.03.filter.coords
03.Denovo_re_assembly_Peru_SRR11508492.embl
Query
denovo.fasta
nucmer.03.filter.delta
03.Denovo_re_assembly_Peru_SRR11508492.final.embl
Reference
nucmer.03.coords
nucmer.03.snp
```
De estos, el genoma anotado nuevo se llama ``03.Denovo_re_assembly_Peru_SRR11508492.final.embl``. Este genoma se carga en Geneious o Artemis (revisar CLC)

![image](https://user-images.githubusercontent.com/65085733/87617587-656dfb00-c6dd-11ea-9270-94e78136a21e.png)
 
### Manuales de RATT

http://ratt.sourceforge.net/example.html

https://vcru.wisc.edu/simonlab/bioinformatics/programs/ratt/Documentation.html

Genoma de referencia del virus
Genbank https://www.ncbi.nlm.nih.gov/nuccore/MN908947.3

RefSeq https://www.ncbi.nlm.nih.gov/nuccore/1798174254

### Parámetros de RATT
```
Directory name with 
  embl-annotation files  - This directory contains all the embl files that should be transfered to the query.
  Query.fasta            - A multifasta file to, which the annotation will be mapped.
  ResultName             - The prefix you wish to give to each result file.
  Transfer type          - Following parameters can be used (see below for the different used sets)
       (i)   Assembly:             Transfer between different assemblies. 
       (ii)  Assembly.Repetitive:  As before, but the genome is extremely repetitive. 
                   This should be run, only if the parameter Assembly doesn't return good results (misses too many annotation tags).  
       (iii) Strain:              Transfer between strains. Similarity is between 95-99%.
       (iv)  Strain.Repetitive:   As before, but the genome is extremely repetitive. 
                   This should be run, only if the parameter Strain doesn't return good results (misses too many annotation tags).
       (v)   Species:              Transfer between species. Similarity is between 50-94%.
       (vi)  Species.Repetitive:   As before, but the genome is extremely repetitive. 
                   This should be run, only if the parameter Species doesn't return good results (misses too many annotation tags).
       (vii) Multiple:             When many annotated strains are used as a reference, and you assume the newly sequenced genome has many insertions
                   compared to the strains in the query (reference?). This parameter will use the best regions of each reference strain to transfer tags.    
       (viii)Free:                 The user sets all parameter individually.
```

![image](https://user-images.githubusercontent.com/65085733/87618196-df52b400-c6de-11ea-91cf-966985141b14.png)
