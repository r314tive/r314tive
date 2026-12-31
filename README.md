<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/wired-night.png">
  <img src="assets/wired-day.png" width="100%" alt="">
</picture>

# Ilmar

PostgreSQL DBA with a background in mathematics.

## PostgreSQL

- [pgdrill](https://github.com/r314tive/pgdrill) — PostgreSQL restore drills with SQL checks at the recovery boundary.
- [pgworkbench](https://github.com/r314tive/postgres-experiment-workbench) — SQL experiments on disposable PostgreSQL clusters.
- [Wait sampling](https://github.com/r314tive/postgres-experiment-workbench/tree/main/research/wait-sampling) — 17 consecutive `Lock:transactionid` samples with 1, 17 or 33 waiting requests.
- [B-tree costing](https://github.com/r314tive/postgres-btcost-lab) — Two lookups with the same estimated cost took 4 and 304 buffer hits.
- [pgcraft](https://pgcraft.tech/) — [Resumable bulk updates and deletes](https://pgcraft.tech/case-notes/massive-update-delete/) · [Testing restores from object storage](https://pgcraft.tech/case-notes/backup-verification/)

## Streaming algorithms

How few input symbols can an exact online sampler read, and how much state does it need?

[Code and proofs](https://github.com/r314tive/exact-online-histograms) · [179-state solution](https://github.com/r314tive/exact-online-histograms/issues/1#issuecomment-8197033511) · [Checker](https://github.com/r314tive/exact-online-histograms/blob/main/preprints/supplement/clock/challenge.py)

<details>
<summary>Six preprints on sampling and finite-state machines</summary>

**A–B** · [DOI 10.5281/zenodo.25738437](https://doi.org/10.5281/zenodo.25738437)

- [The read complexity of exact online sample histograms](https://zenodo.org/records/25738437/files/01-read-complexity.pdf) (PDF)
- [The state cost of optimal reads in online histogram sampling](https://zenodo.org/records/25738437/files/02-state-cost.pdf) (PDF)

**C–F** · [DOI 10.5281/zenodo.25758249](https://doi.org/10.5281/zenodo.25758249)

- [Optimal reads and state bounds for online sample histograms](https://zenodo.org/records/25758249/files/optimal-reads-and-state-bounds.pdf) (PDF)
- [The price of a state limit in exact online sampling](https://zenodo.org/records/25758249/files/price-of-a-state-limit.pdf) (PDF)
- [Hidden read probabilities in exact online sampling](https://zenodo.org/records/25758249/files/private-weights.pdf) (PDF)
- [Open intervals of hidden probabilities in finite stochastic machines](https://zenodo.org/records/25758249/files/hidden-intervals.pdf) (PDF)

</details>

---

[ORCID](https://orcid.org/0009-0007-7851-8036) · [Telegram](https://t.me/r314tive) · [LinkedIn](https://www.linkedin.com/in/r314tive) · [Email](mailto:tanswis42@gmail.com)
