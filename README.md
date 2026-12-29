# Ilmar Yunusov

I work on PostgreSQL performance, replication and recovery. My background is in mathematics.

On [pgcraft](https://pgcraft.tech/) I write about [making bulk updates resumable](https://pgcraft.tech/case-notes/massive-update-delete/) and [checking backups by restoring them](https://pgcraft.tech/case-notes/backup-verification/).

## PostgreSQL experiments

I built [pgworkbench](https://github.com/r314tive/postgres-experiment-workbench) to share reproducible test cases. You can change the SQL or the checks and run the experiment again on a fresh PostgreSQL cluster.

I sampled a backend every 20 ms and saw `Lock:transactionid` 17 times in a row. [How many requests waited?](https://github.com/r314tive/postgres-experiment-workbench/tree/main/research/wait-sampling) I got the same pattern with 1, 17 and 33 waiting requests.

## Research on streaming algorithms

You decide whether to read each letter of a stream before you know if it's the last one. You only need the letter counts in a uniform sample of distinct positions. How much can you skip, and what do you have to remember?

[Two preprints on Zenodo](https://doi.org/10.5281/zenodo.25738437) · [Code and proofs](https://github.com/r314tive/exact-online-histograms) · [Open problem and checker](https://github.com/r314tive/exact-online-histograms/issues/1)

---

[ORCID](https://orcid.org/0009-0007-7851-8036) · [Telegram](https://t.me/r314tive) · [LinkedIn](https://www.linkedin.com/in/r314tive) · [Email](mailto:tanswis42@gmail.com)
