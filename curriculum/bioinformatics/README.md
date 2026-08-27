# Направление: Биоинформатика

Биоинформатика превращает последовательности, изображения, структурные модели и omics-измерения в проверяемые биологические выводы. Трек построен от форматов и баз данных к статистике, NGS, single-cell, структурным моделям и воспроизводимым workflow.

## Структура модулей

1. [Последовательности, базы данных и аннотация](01-sequence-analysis-databases/notes.md) — FASTA/FASTQ, поиск сходства, выравнивание, gene/protein resources и annotation.
2. [NGS и анализ вариантов](02-ngs-variant-analysis/notes.md) — QC, mapping, calling, filtering, population frequency и clinical interpretation.
3. [Transcriptomics, single-cell и spatial omics](03-transcriptomics-single-cell-spatial/notes.md) — RNA-seq, expression matrix, clustering, batch correction, trajectories и spatial context.
4. [Структурная биоинформатика и AI](04-structural-bioinformatics-ai/notes.md) — PDB, AlphaFold, confidence, complexes, docking hypotheses и protein design.

6. [Визуализация и статистика биоданных](06-data-visualization-statistics/notes.md) — exploratory plots, PCA, effect size, FDR, batch и reproducible reporting.
7. [Интеграция multi-omics данных](07-multi-omics-integration/notes.md) — genomics, epigenomics, transcriptomics, proteomics, metabolomics и sample harmonization.
5. [Воспроизводимые workflow и управление данными](05-reproducible-workflows-data-stewardship/notes.md) — Unix, Git, environments, FAIR, provenance, Galaxy и статистическая отчетность.

## Минимальный стек ученика

| Задача | Инструменты и ресурсы |
|---|---|
| Данные | NCBI Datasets, ENA, GEO, SRA |
| Последовательности | BLAST, HMMER, MAFFT, InterPro |
| Пути | Reactome, Gene Ontology |
| Структуры | RCSB PDB, AlphaFold DB, UniProt |
| Workflow | Galaxy, Git, контейнеры, notebooks |
| Язык | Python, R, shell, SQL на базовом уровне |

## Практические правила

Всегда сохраняйте версию reference genome, параметры, checksum входных файлов, версии инструментов, sample metadata и критерии фильтрации. Результат, который нельзя повторить по истории команд и конфигурации, трудно отличить от случайной находки.

## References

[1]: https://www.ncbi.nlm.nih.gov/datasets/ "NCBI Datasets"
[2]: https://www.ebi.ac.uk/ena/browser/home "European Nucleotide Archive"
[3]: https://training.galaxyproject.org/ "Galaxy Training Network"
[4]: https://alphafold.ebi.ac.uk/about "AlphaFold Protein Structure Database"
