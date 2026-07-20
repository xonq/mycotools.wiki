# Mycotools — To-Do & Known Errors

Reformatted and merged from three sources: the previous `To-do.md`, the in-code
`# NEED` comments in each script, and static-analysis (pyflakes) findings.

**Legend**
- `[ ]` open · `[x]` done · `[o]` in progress
- 🐞 **Error** — an unresolved correctness issue, described with a `path:line`
  coordinate. `NameError` entries are names used but never defined/imported
  (surfaced by static analysis; verify against runtime guards).
- `(path:line)` after a task points to the originating `# NEED` comment.
- ⚠ flags a task the old TODO marked done while a `# NEED` comment still remains.

> Coordinates reflect the current working tree (after the unused-import / dead-store
> cleanup). Line numbers will shift if that cleanup is reverted.

---

## Global / cross-cutting

- [ ] Conserved log class
    - [ ] Must determine whether a run is congruent or new
- [ ] Implement `kon_log` class with verbosity control
- [ ] `kon_log` output to the local configuration directory
- [ ] Annotate code (all): add type constraints to functions
- [ ] Conform old scripts to PEP8 (all)
- [ ] Uniform argument parser
- [ ] Allow inputting multiple DBs with full paths
- [ ] Support compressed databases
- [ ] Configuration to output MTDB name + date in the output directory
- [ ] Register mycotools with NCBI
- [ ] Robust conda update checks
- [ ] Discuss multigene phylo pipeline
- [x] Discuss db2hgs
- [o] Build an all-in-one stable conda package
- [ ] Transition code-base to Rust

---

## Library (`lib/`)

### biotools — `mycotools/lib/biotools.py`
- 🐞 `mycotools/lib/biotools.py:155` — `gzip` undefined; `gzip.open` is called but `gzip` is never imported
- 🐞 `mycotools/lib/biotools.py:388, 392, 394, 398, 403, 405, 409` — `gene` undefined (NameError)
- 🐞 `mycotools/lib/biotools.py:414` — `codondict` undefined (NameError)
- [ ] Convert gff list to appropriate types (biotools.py:3)

### dbtools — `mycotools/lib/dbtools.py`
- 🐞 `mycotools/lib/dbtools.py:107, 115` — `pd` undefined; pandas is not imported/bound in this scope
- 🐞 `mycotools/lib/dbtools.py:992` — `gather_taxonomy_fallback` undefined (NameError)
- 🐞 `mycotools/lib/dbtools.py:993` — `key` undefined (NameError)
- 🐞 `mycotools/lib/dbtools.py:265` — f-string has no placeholders
- [ ] Vectorize the MTDB class
- [ ] Make MTDB a compiled class
- [ ] Simplify login: remove Entrez email login; make the login check more intuitive for NCBI-only access (dbtools.py:3)
- [ ] Store a password for API access (dbtools.py:573)
- [ ] Detect-index feature for adding dicts with alternative indices (dbtools.py:75)
- [ ] Get taxonomy of non-genus names
- [ ] Fetch taxonomy XML (if it exists) instead of independent queries

### kontools — `mycotools/lib/kontools.py`
- 🐞 `mycotools/lib/kontools.py:646` — `np` undefined; numpy is not imported/bound in this scope
- 🐞 `mycotools/lib/kontools.py:194` — f-string has no placeholders

---

## Database construction & management

### update_mtdb — `mycotools/update_mtdb.py`
- 🐞 `mycotools/update_mtdb.py:372` — `url` undefined (NameError)
- 🐞 `mycotools/update_mtdb.py:971` — `refdbncbi` undefined (NameError)
- 🐞 `mycotools/update_mtdb.py:1802` — `branch` undefined (NameError)
- 🐞 `mycotools/update_mtdb.py:444, 501, 2013` — f-string has no placeholders
- [ ] Reinit implementation (update_mtdb.py:3)
- [ ] Allow updating from `Predb.tsv` immediately
- [ ] Update the introduction output (update_mtdb.py:4)
- [ ] Verbose option (update_mtdb.py:5)
- [ ] Version-reversion option, ome-by-ome / list of omes (update_mtdb.py:6)
- [ ] *Reference a manually curated duplicate check* (update_mtdb.py:7)
- [ ] Prohibit specific JGI/NCBI IDs; option to update them (update_mtdb.py:8)
- [ ] Finish `--save` (update_mtdb.py:9)
- [ ] "Only one of a strain" feature in config (update_mtdb.py:10)
- [ ] Singular strain download option
- [ ] *Pull failed JGI downloads from NCBI* (update_mtdb.py:11)
- [ ] Remove overlap when rerunning failed genomes (update_mtdb.py:13)
- [ ] Change from SSH to link once open — `config['repository']` (update_mtdb.py:211)
- [ ] Add `.gitignore` to git (update_mtdb.py:226)
- [ ] Mark `None` for new databases' refdb (update_mtdb.py:839, 1116)
- [ ] Transition to NCBI datasets (update_mtdb.py:1151)
- [ ] Make the `wget` target a particular URL — rogue config (update_mtdb.py:1791)
- [ ] Make DB tools pull the kingdom from this (update_mtdb.py:1817)
- [ ] Insert a note about running `updatedb` on the predb (update_mtdb.py:2011)
- [ ] Central MTDB repository and reference option
- [ ] Main MTDB files for prokaryotes and fungi uploaded and parseable
- [ ] Improve MD5-check efficiency
- [ ] Print organism name with the genome accession
- [ ] Don't remove files until after predb2mtdb (needs an update_mtdb-specific function)
- [ ] Manually curated file to correct naming errors (e.g. Vararia v Vavraia, Fibularhizoctonia v Fibulorhizoctonia)
- [ ] Option to remove entries that have been removed from GenBank
- [ ] Option to not dereplicate by genus and species alone
- [ ] `sp.` should also not dereplicate
- [ ] Make the add option check for overwriting entries (indicates incorrect PREDB linkage)
- [ ] Ensure `-t` overlooks non-JGI/NCBI sources
- [ ] Ensure assembly accessions from non-JGI/NCBI sources are excluded from download
- [ ] Still use a redundancy check when `--ncbi_only`, or prevent switching between NCBI-only and non-NCBI databases
- [x] Optimize dereplication (was too slow)
- [x] Initialize from a predb
- [x] Fix initial JGI predb2mtdb failure (missing `assemblyPath` column; restarts were fine)
- [x] Add option to update taxonomy of existing entries
- [x] Acquire strain metadata and submitter organization from NCBI datasets

### predb2mtdb — `mycotools/predb2mtdb.py`
- [ ] Source field to reference the annotation source / project name (predb2mtdb.py:3)
- [ ] Integrate prokka/bakta
- [ ] ⚠ Error-check FAA generation by file size — old TODO marked done but `# NEED` remains (predb2mtdb.py:4)
- [ ] Allow just an assembly accession for known sources
- [ ] Allow inputting a GBK

### ncbiDwnld — `mycotools/ncbiDwnld.py`
- 🐞 `mycotools/ncbiDwnld.py:52, 54` — `StringIO` undefined; used but never imported
- [ ] DB check to ensure the log is relevant to the input (ncbiDwnld.py:3)
- [ ] ⚠ Convert downloading to NCBI datasets — old TODO marked done but `# NEED` remains (ncbiDwnld.py:4)
- [ ] Consider RefSeq genomes with annotations when GenBank lacks them (ncbiDwnld.py:5)
- [ ] Add strain parsing from within GenBank records for entries without an obvious strain

### ncbi_dwnld_fallback — `mycotools/ncbi_dwnld_fallback.py`
- 🐞 `mycotools/ncbi_dwnld_fallback.py:47, 49` — `StringIO` undefined; used but never imported
- 🐞 `mycotools/ncbi_dwnld_fallback.py:731` — `row` undefined (NameError)
- [ ] DB check to ensure the log is relevant to the input (ncbi_dwnld_fallback.py:3)
- [ ] Convert to NCBI datasets (ncbi_dwnld_fallback.py:4)
- [ ] Consider RefSeq genomes with annotations when GenBank lacks them (ncbi_dwnld_fallback.py:5)

### jgiDwnld — `mycotools/jgiDwnld.py`
- 🐞 `mycotools/jgiDwnld.py:282` — `prefix` undefined (NameError)
- 🐞 `mycotools/jgiDwnld.py:283` — `output` undefined (NameError)
- [x] Remove gff vs gff3 option

### utils/jgi2db — `mycotools/utils/jgi2db.py`
- 🐞 `mycotools/utils/jgi2db.py:515` — `format_path` undefined (NameError)
- 🐞 `mycotools/utils/jgi2db.py:516` — `refdb` undefined (NameError)

### utils/ncbi2db — `mycotools/utils/ncbi2db.py`
- 🐞 `mycotools/utils/ncbi2db.py:237` — `cli` undefined (NameError)
- [ ] Refine MTDB to consider GCA and the version in the assembly accession (ncbi2db.py:4)

### manage_mtdb — `mycotools/manage_mtdb.py`
- [ ] Delete-database feature
- [ ] Archive and unarchive genomes
- [ ] Remove logfiles as part of clearing the cache
- [x] Fix local password encryption
- [x] Overwrite old password
- [x] Move-database feature
- [x] Add combine-DB option

### extract_mtdb — `mycotools/extract_mtdb.py`
- [ ] Allow a lineage list from the command line (extract_mtdb.py:3)
- [ ] stdin argument input for most arguments (extract_mtdb.py:4)
- [ ] *Fix multi-rank lineages* (e.g. `Tremellales sp.` is extracted from a `Tremellales` input when the order is likely what's requested)

### mtdb — `mycotools/mtdb.py`
- [ ] ⚠ Log option for connected MTDBs — old TODO marked done but `# NEED` remains (mtdb.py:3)
- [ ] Remove standalone scripts from PATH; reference `mtdb` instead (legacy) (mtdb.py:8)
- [ ] Option to export NCBI/JGI credentials (mtdb.py:9)
- [ ] Pay attention to / look for old ome versions in query (mtdb.py:10)
- [ ] Option to query the log of analyses
- [x] Version-querying option

---

## Search & comparative genomics

### db2search — `mycotools/db2search.py`
- 🐞 `mycotools/db2search.py:1495` — f-string has no placeholders
- [ ] Distinguish nt vs aa mmseqs DBs (db2search.py:3)
- [ ] blastdb construction (db2search.py:4)
- [ ] Streamline mmseqs parsing (db2search.py:5)
- [ ] mmseqs MTDB check (db2search.py:6)
- [ ] mmseqs save-DB option (db2search.py:7)
- [ ] Profile mmseqs search (db2search.py:8)
- [ ] Concatenate mmseqs query DBs (db2search.py:9)
- [ ] Option to fail upon any failures (db2search.py:10)
- [ ] Log hmmer runs (db2search.py:11)
- [ ] *nhmmer option* (db2search.py:12)
- [ ] Write outputs to `.tmp` and move when complete (db2search.py:13)
- [ ] Extract covered portion of hits (db2search.py:1331)
- [ ] Max hits after blast compilation (db2search.py:1332)
- [ ] HSP option (db2search.py:1333)

### db2hgs — `mycotools/db2hgs.py`
- 🐞 `mycotools/db2hgs.py:424` — `hg2genes` undefined (NameError)
- [ ] Use db2search to identify NSCHG best-hits
- [ ] Automated NSCHG extraction based on a minimum gene count
- [ ] Log cluster-result-file removal (db2hgs.py:52)

### db2microsyntree — `mycotools/db2microsyntree.py`
- [ ] Log cluster-result-file removal (db2microsyntree.py:41)

### crap — `mycotools/crap.py`
- [ ] *Outgroup manager for clusters that fit within min and max sequences* (crap.py:3)
- [ ] Percent-positives filter (crap.py:6)
- [ ] Integrate agglomerative clustering / provide "run aggclus" in arguments (crap.py:7)
- [ ] Allow inputting a specific run order (crap.py:9)
- [ ] Log-based / intelligent resume (crap.py:10)
- [ ] Don't reiterate running a gene in the same homology group
- [ ] Check for multiple instances of a single homolog/query and use all genes as focal (crap.py:12)
- [ ] Update `hg_main` with a conversion function / allow converting HG runs' names (crap.py:13)
- [ ] *Better / more intelligent root inference from outgroup* (crap.py:14)
- [ ] Assembly query method, e.g. via tblastn (crap.py:15)
- [ ] Allow changing the clustering variable / set a default (crap.py:16)
- [ ] Rerun if there's a change in output parameters (crap.py:684)
- [x] Locus output using percent similarity

---

## Phylogenetics & clustering

### fa2tree — `mycotools/fa2tree.py`
- 🐞 `mycotools/fa2tree.py:453` — `output_dir_prep` undefined (NameError)
- 🐞 `mycotools/fa2tree.py:1093` — `stdin2str` undefined (NameError)
- 🐞 `mycotools/fa2tree.py:626` — `clipkit` redefined while unused (shadowed import/name)
- [ ] Implement fa2clus (fa2tree.py:3)
- [ ] Ignore non-FASTA inputs (fa2tree.py:4)
- [ ] Work as a standalone script (fa2tree.py:5)
- [ ] Continue to a phylogenomic tree from db2hgs

### fa2clus — `mycotools/fa2clus.py`
- 🐞 `mycotools/fa2clus.py:248` — `AgglomerativeClustering` undefined; not imported (sklearn)
- 🐞 `mycotools/fa2clus.py:293, 294` — `mc` undefined (NameError)
- 🐞 `mycotools/fa2clus.py:335` — `runUsearch` undefined (NameError)
- 🐞 `mycotools/fa2clus.py:336, 698` — `rd_usrch_distmtx` undefined (NameError)
- 🐞 `mycotools/fa2clus.py:459` — `ofocal_len` undefined (NameError)
- [ ] Sort log by default; keep only unique run parameters (fa2clus.py:3)
- [ ] Percent-positive mode (fa2clus.py:4)
- [ ] Integrate MCL (try MCL via the binary) (fa2clus.py:5)
- [ ] Don't reuse old data when rerunning aggclus (fa2clus.py:6)

### fa2hmmer2fa — `mycotools/fa2hmmer2fa.py`
- [ ] Move from extractHmm to simplified output parsing (fa2hmmer2fa.py:3)

---

## Annotation & format conversion (`utils/`)

### utils/curGFF3 — `mycotools/utils/curGFF3.py`
- [ ] Remove introns (curGFF3.py:3)
- [ ] Make compatible with rerunning (curGFF3.py:4)
- [ ] Curate CDS parents to ensure they relate to the RNA (curGFF3.py:5)
- [ ] Curate protein IDs to a uniform title (curGFF3.py:6)
- [ ] Fix `mobile_genetic_element` conversion from NCBI (curGFF3.py:7)
- [ ] Fix standalone gene alias (curGFF3.py:9) — cf. pseudogenes given an "Alias" without being completed (GCA_004920355.1)
- [ ] Validation module to check common errors (curGFF3.py:13)
- [ ] Handle pseudogenes with RNAs; NCBI CDSs may reference pseudogene parents or their RNAs (GCA_900074715.1_LAME0)
- [ ] Universal interface to remove the need for a source column
- [ ] Allow including entries that can't be hierarchically assimilated into genes/transcripts
- [ ] Build to universally include genes and transcript-assimilated types

### utils/gtf2gff3 — `mycotools/utils/gtf2gff3.py`
- [ ] Default-check for introns for predb2db (gtf2gff3.py:3)
- [ ] Arrive at a consensus for protein IDs (gtf2gff3.py:4)
- [ ] Name tRNAs, pseudogenes, etc. similar to curGFF (gtf2gff3.py:5)

### utils/gff2gff3 — `mycotools/utils/gff2gff3.py`
- 🐞 `mycotools/utils/gff2gff3.py:232` — `gtfComps` undefined (NameError)
- [ ] Arrive at a consensus for protein and transcript IDs (gff2gff3.py:3)

### utils/extractHmmAcc — `mycotools/utils/extractHmmAcc.py`
- 🐞 `mycotools/utils/extractHmmAcc.py:18` — invalid escape sequence `\/` in a regex string (a future Python SyntaxError; use a raw string)

---

## Sequence, accession & stats tools

### acc2fq — `mycotools/acc2fq.py`
- 🐞 `mycotools/acc2fq.py:33` — `fastq_dict2` undefined (NameError)
- 🐞 `mycotools/acc2fq.py:134, 139, 147, 158, 163, 171` — `accs` undefined (NameError)

### acc2gbk — `mycotools/acc2gbk.py`
- 🐞 `mycotools/acc2gbk.py:32` — `gff` undefined (NameError)
- 🐞 `mycotools/acc2gbk.py:378` — `v0` undefined (NameError)
- 🐞 `mycotools/acc2gbk.py:379` — `k0` undefined (NameError)

### acc2gff — `mycotools/acc2gff.py`
- 🐞 `mycotools/acc2gff.py:151` — `gff_data` undefined (NameError)
- 🐞 `mycotools/acc2gff.py:158` — `mkOutput` undefined (NameError)
- 🐞 `mycotools/acc2gff.py:159` — `gff_strs` undefined (NameError)

### ncbiAcc2fa — `mycotools/ncbiAcc2fa.py`
- 🐞 `mycotools/ncbiAcc2fa.py:19` — `accs` undefined (NameError)

### gff2seq — `mycotools/gff2seq.py`
- 🐞 `mycotools/gff2seq.py:551` — `contig` undefined (NameError)

### ome2name — `mycotools/ome2name.py`
- 🐞 `mycotools/ome2name.py:67` — `forbidden` undefined (NameError)

### gff2svg — `mycotools/gff2svg.py`
- [ ] Find a prettier way to create SVGs
- [ ] Parse for in-gene coordinates and annotations (gff2svg.py:3)
- [ ] Single-file output option for multiple inputs (gff2svg.py:4)

### coords2fa — `mycotools/coords2fa.py`
- [ ] Flag overlapping coordinates (coords2fa.py:3)

### add2gff — `mycotools/add2gff.py`
- [ ] `protein_id` import option (add2gff.py:8)

### assemblyStats — `mycotools/assemblyStats.py`
- [ ] Devise a cleverer way of detecting an MTDB (assemblyStats.py:3)

### annotationStats — `mycotools/annotationStats.py`
- [ ] Add info on pseudogenes and tRNAs (account for them in output); base proteins off CDS (annotationStats.py:3)
