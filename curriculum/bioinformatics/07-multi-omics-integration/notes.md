# 07. Интеграция multi-omics данных

> **Идея модуля:** multi-omics не гарантирует более правдивый ответ; он добавляет слои измерений, которые нужно согласовать по sample identity, scale, timing и uncertainty.

## Цели обучения

Ученик сможет различить genomics, epigenomics, transcriptomics, proteomics и metabolomics, объяснить data integration, batch/confounding и network-based interpretation, а также предложить минимальный QC plan.

## 1. Слои и временной контекст

DNA variation задает возможный контекст, chromatin и methylation влияют на доступность регуляции, RNA показывает transcript abundance, protein ближе к функциональному machinery, metabolite — состояние потоков и среды. Это не строгая линейная лестница: feedback, cell composition и time lag могут нарушать простую причинную историю.

## 2. Согласование samples

Перед интеграцией проверьте sample IDs, donor, tissue, time point, library preparation, coverage и missingness. Нормализация должна соответствовать data-generating process. Объединение z-scores разных omics может помочь visualization, но не превращает измерения в одну физическую величину.

## 3. Интерпретация сетей

Pathway databases, Gene Ontology и Reactome помогают связать признаки с known biology, но enrichment зависит от background universe, annotation release и gene set size. Correlated omics layers могут отражать общий batch, cell composition или технический фактор. Causal claim требует временной, экспериментальной или иной независимой опоры.

## Практикум

1. Сделайте sample manifest для трех omics layers и перечислите обязательные metadata.
2. Составьте QC gate: read quality, missingness, batch, normalization, replicate concordance.
3. Сравните вывод «pathway enriched» с более осторожным «features overlap with pathway annotations».

## Безопасность и этика

Genomic and clinical data могут быть re-identifiable. Используйте de-identification, access control, data minimization, approved repositories и согласие участников. Не публикуйте raw human data в учебный notebook без правового основания.

## References

[1]: https://www.ebi.ac.uk/training/ "EMBL-EBI Training"
[2]: https://reactome.org/ "Reactome Pathway Knowledgebase"
[3]: https://www.encodeproject.org/ "ENCODE Project"
[4]: https://www.metabolomicsworkbench.org/ "Metabolomics Workbench"
