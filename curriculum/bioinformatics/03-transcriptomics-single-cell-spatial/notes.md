# 03. Transcriptomics, single-cell и spatial omics

> **Идея модуля:** expression matrix — это измерение с dropout, batch effect и клеточным составом, а не прямой список «включенных генов».

## Цели обучения

Ученик сможет описать RNA-seq и scRNA-seq workflow, различить normalization от batch correction, объяснить clustering и annotation, оценить trajectory analysis и понять, какую информацию возвращает spatial transcriptomics.

## 1. Bulk RNA-seq

После QC и alignment или pseudoalignment строят matrix counts/transcripts. Differential expression требует модели, учитывающей library size, biological replicates и дизайн эксперимента. Технические повторы не заменяют биологические.

## 2. Single-cell workflow

scRNA-seq pipeline обычно включает QC по числу генов и counts, filtering, normalization, feature selection, dimensionality reduction, clustering и annotation. Митохондриальная доля и gene count — признаки качества, но универсальных порогов нет: ткань и платформа меняют распределения.

Кластер — вычислительная группировка, не готовый тип клетки. Annotation опирается на marker genes, reference atlas, prior knowledge и отсутствие contradictory markers. Doublets, ambient RNA и cell cycle могут создавать ложные структуры.

## 3. Пространственный контекст

Spatial transcriptomics добавляет координаты экспрессии в ткани. EMBL-EBI учебный материал включает experimental design, raw reads to matrix, QC, normalization, clustering, batch integration, trajectories, multi-omics и spatial analysis [1]. Spatial spot может содержать несколько клеток; пространственная близость не автоматически означает прямое взаимодействие.

## Практикум

1. Объясните, почему batch correction может удалить биологический сигнал.
2. Составьте план проверки marker-based annotation с orthogonal evidence.
3. Сравните scRNA-seq и spatial transcriptomics для исследования клеточной ниши опухоли.

## References

[1]: https://www.ebi.ac.uk/training/materials/single-cell-rna-seq-analysis-using-python-materials/analysing-data/single-cell-spatial-transcriptomics/ "EMBL-EBI Training: Spatial transcriptomics"
[2]: https://www.ebi.ac.uk/gxa/sc/home "Expression Atlas"
[3]: https://www.humancellatlas.org/ "Human Cell Atlas"
