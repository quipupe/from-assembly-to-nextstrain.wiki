## Tutorial Zika
https://nextstrain.org/docs/tutorials/zika
git clone https://github.com/nextstrain/zika-tutorial.git

Revisar el formato de metadata y de las secuencias
https://github.com/nextstrain/zika-tutorial/tree/master/data

Se crea una carpeta al mismo nivel que la data
``mkdir -p results/``

### Filtrar muestras 
y se usa augur para filtrar
```
augur filter \
  --sequences data/sequences.fasta \
  --metadata data/metadata.tsv \
  --exclude config/dropped_strains.txt \
  --output results/filtered.fasta \
  --group-by country year month \
  --sequences-per-group 20 \
  --min-date 2012
```

Estos son mis resultados. Eran 34 secuencias ``grep -c ">" data/sequences.fasta``
```
1 sequences were dropped during filtering
1 of these were dropped because they were in config/dropped_strains.txt                                                                                             
0 of these were dropped because of their date (or lack of date)                                                                                                     
0 of these were dropped because of subsampling criteria                                                                                                     
33 sequences have been written out to results/filtered.fasta 
```

### Alinear con mafft
augur align \
  --sequences results/filtered.fasta \
  --reference-sequence config/zika_outgroup.gb \
  --output results/aligned.fasta \
  --fill-gaps

the --fill-gaps flag fills gaps in non-reference sequences with “N” characters.
```
Output
```
using mafft to align via:                                                                                                                                                   mafft --reorder --anysymbol --nomemsave --adjustdirection --thread 1 results/aligned.fasta.to_align.fasta 1> results/aligned.fasta 2> results/aligned.fasta.log
                                                                                                                                                                                                                                                                                                                                      Katoh et al, Nucleic Acid Research, vol 30, issue 14                                                                                                                
https://doi.org/10.1093%2Fnar%2Fgkf436                                                                                                                                                                                                                                                                                          
16bp insertion at ref position 0                                                                                                                                            
AGTTGTTGATCTGTGT: ZKC2/2016                                                                                                                                         
TCTGTGT: SMGC_1                                                                                                                                                     
AGTAGTTGATCTGTGT: EcEs062_16                                                                                                                                        
AGTTGTTACTGTTGCT: VEN/UF_1/2016                                                                                                                                     
GTTGTTGATCTGTGT: PRVABC59                                                                                                                                           
GTGT: USA/2016/FLUR022                                                                                                                                      
1bp insertion at ref position 61                                                                                                                                            

T: 1_0087_PF, 1_0181_PF, 1_0199_PF, ZKC2/2016, SMGC_1, EcEs062_16, PAN/CDC_259359_V1_V3/2015, COL/FLR_00024/2015, COL/FLR_00008/2015, 
VEN/UF_1/2016, Colombia/2016/ZC204Se, HND/2016/HU_ME59, Nica1_16, PRVABC59, USA/2016/FL022, BRA/2016/FC_6706, DOM/2016/BB_0433, DOM/2016/BB_0183, 
DOM/2016/MA_WGS16_011, USA/2016/FLUR022, Aedes_aegypti/USA/2016/FL05, SG_027, SG_074, SG_056, Thailand/1610acTw                                                                                             
26bp insertion at ref position 10769                                                                                                                                        
TGTGGGGAAATCCATGGGTCT: ZKC2/2016, PAN/CDC_259359_V1_V3/2015                                                                                                         
TGTGGGGA: SMGC_1                                                                                                                                                    
TGTGGGGAAATCCATGGGAGATCGGA: EcEs062_16                                                                                                                              
TGTGGGGAAATCCATGGGTCTT: VEN/UF_1/2016                                                                                                                               
TGTGGGGAAATC: USA/2016/FLUR022                                                                                                                              
Trimmed gaps in KX369547.1 from the alignment  
```