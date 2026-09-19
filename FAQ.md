# FAQ

## Can I add assemblies without annotations to MTDB?

No — Mycotools requires that an annotation accompanies an assembly.

## Can I include non-standard GFF types?

Currently, Mycotools removes GFF entries whose type field falls outside the set
outlined in the [MTDB
standard](https://github.com/xonq/mycotools/wiki/MycotoolsDB).

## Does Mycotools comprehensively remove duplicate genomes?

Mycotools attempts to dereplicate fungal genomes between NCBI and MycoCosm, but
some entries are duplicated because no obvious, parsable link exists between the
two sites. For example, "Fibularhizoctonia" at GenBank will not be dereplicated
with "Fibulorhizoctonia" from JGI.

A manually curated dereplication file is planned to handle these entries.

## Why is a JGI download stuck on "awaiting tape restore"?

Most MycoCosm files live on tape, not disk, and JGI must stage them before they
can be downloaded. Mycotools requests the restore automatically and downloads
each genome as soon as it is staged — usually minutes to hours later. This is
not an error, and nothing is lost by leaving it running.

If you would rather not wait, give up on a genome after a set number of minutes
via `--tape_wait <MINUTES>` (`mtdb update`) or `-w <MINUTES>`
(`mycotools download jgi`). Abandoned genomes are not blacklisted; the next run
retries them, and by then JGI has usually staged them. See [tape
archive](https://github.com/xonq/mycotools/wiki/MycotoolsDB#tape-archive).

## Some genomes are mislabeled — is there a way to correct their taxonomy?

Some genomes are contaminated or incorrectly identified, so taxonomy assignments
may be incorrect if the genus is mislabeled or the NCBI taxonomy is outdated. To
correct a misidentified genome, change its genus column to the appropriate genus,
then update the taxonomy:

```bash
mtdb update -t
```

<img align="right" src="https://raw.githubusercontent.com/xonq/mycotools/master/misc/ablogo.png">

<br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />
