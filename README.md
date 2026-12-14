# Bacterial genome coverage of the UK Plant Health Risk Register

[Published article and supplementary tables](https://doi.org/10.1099/acmi.0.001085.v3) · [Searchable strain index](02_genome_assemblies/published_records.tsv) · [Original accession list](02_genome_assemblies/assm_accs.txt)

The study surveyed **59 bacterial taxa** on the UK Plant Health Risk Register (PHRR) and reported **17 complete genomes** from the National Collection of Plant Pathogenic Bacteria (NCPPB). The survey describes public genome coverage at the time of the study. The 17 records form the newly sequenced collection.

## Finding a record

Search the [tab-separated index](02_genome_assemblies/published_records.tsv) by NCPPB number, taxon or accession. It covers 17 distinct BioSamples across six BioProjects. The first column gives the Excel row in Table S2 of `001085.v3_1.xlsx`. Table 3 in the article supplies country, year and host information.

The index preserves columns A–E of Table S2 in worksheet order. All 17 versioned GenBank accessions match the repository’s original list as a set. The two lists have different orders, so match records by accession. The index reflects the published versions and makes no claim about subsequent database revisions.

**NCPPB 1939 — spelling correction.** The correct spelling is *Xanthomonas codiaei* Vauterin et al. 1995, as listed by [Bull et al. (2010) in the ISPP list of plant pathogenic bacteria](https://www.isppweb.org/SMC_Files/Bull%20et%20al.%202010%20JPP%20List.pdf#page=22) and [LPSN](https://lpsn.dsmz.de/species/xanthomonas-codiaei). The article’s discussion uses this spelling. Table 3 and supplementary Table S2 omit the final *i*. The index preserves *Xanthomonas codiae* in `taxon_as_printed` for traceability. Use *X. codiaei* when citing the species.

## Guide to the supplementary workbook

| Sheet | Question addressed | Related repository record |
| --- | --- | --- |
| S1 | Which example assemblies were available for the surveyed taxa? | Historical survey in the article |
| S2 | Which genomes did the study contribute, and what metrics were reported? | [Published records](02_genome_assemblies/published_records.tsv) and [QUAST](03_quast/commands.sh) |
| S3 | How did the *Pseudomonas* records compare with type strains? | [Pseudomonas](05_fastani_Pseudomonas/README.md) |
| S4 | How similar were the *Ralstonia syzygii* assemblies? | [Ralstonia](06_fastani_Ralstonia/README.md) |
| S5 | Which *Xanthomonas* comparisons support the taxonomic discussion? | [Xanthomonas](07_fastani_Xanthomonas/README.md) |

S3–S5 report average nucleotide identity (ANI). They include comparison genomes outside the 17 new records. The original workbook retains the highlighted comparisons in S5.

## Citation

Confidence Oteng Amoako, Emilymary Chima Okolie and David J. Studholme (2025). [Seventeen complete genome assemblies to augment sequencing coverage of bacterial plant pathogens in the UK Plant Health Risk Register](https://doi.org/10.1099/acmi.0.001085.v3). *Access Microbiology* **7**, 001085.v3. Published 19 November 2025.

## Data and analyses

- [17 versioned assembly accessions](02_genome_assemblies/assm_accs.txt) and [retrieval commands](02_genome_assemblies/commands.sh).
- [Pectobacterium assembly workflow](01_Pectobacterium_assembly/commands.sh).
- [QUAST quality assessment](03_quast/commands.sh).
- FastANI comparisons: [Pseudomonas](05_fastani_Pseudomonas/README.md), [Ralstonia](06_fastani_Ralstonia/README.md), [Xanthomonas](07_fastani_Xanthomonas/README.md).

See the [published genome reconciliation](https://github.com/davidjstudholme/assembling-bacterial-genomes/blob/main/PUBLISHED_GENOMES.md#2025-plant-health-risk-register-resource) for local match status. The [central inventory](https://github.com/davidjstudholme/assembling-bacterial-genomes/blob/main/published_genomes.tsv) uses the same 17 strain–accession pairs and Table S2 row numbers.

## Related research resources

See the [central bacterial genome assembly catalogue](https://github.com/davidjstudholme/assembling-bacterial-genomes) for assembly provenance, public accession reconciliation and selection evidence, and its [companion repository index](https://github.com/davidjstudholme/assembling-bacterial-genomes/blob/main/RELATED_REPOSITORIES.md). Shared strains or projects do not establish sequence identity between assembly versions.

---

[David J. Studholme](https://github.com/davidjstudholme) · [Research catalogue](https://github.com/davidjstudholme/davidjstudholme/blob/main/RESEARCH_CATALOGUE.md)
