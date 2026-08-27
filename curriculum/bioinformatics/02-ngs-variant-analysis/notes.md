# 02. NGS и анализ генетических вариантов

> **Идея модуля:** variant calling — это цепочка измерений и фильтров; список вариантов сам по себе еще не является биологическим или клиническим диагнозом.

## Цели обучения

Ученик сможет описать pipeline от FASTQ до VCF, различить coverage и depth, объяснить mapping quality и allele balance, сравнить germline и somatic calling и сформулировать ограничения клинической интерпретации.

## 1. Типичный pipeline

Последовательность шагов: FastQC/MultiQC → trimming при необходимости → alignment к reference → сортировка и индексация → QC → variant calling → filtering → annotation → review. Каждый шаг меняет пространство возможных ошибок. Версия reference, read group, ploidy и sample metadata должны быть записаны.

Coverage показывает, насколько полно область представлена чтениями; depth — сколько чтений покрывает конкретную позицию. Высокая depth не компенсирует систематическое смещение, плохой mapping или контаминацию.

## 2. VCF и фильтры

VCF хранит variant, position, alleles, quality и genotype fields. Фильтр по QUAL, depth, strand bias, mapping quality и allele balance должен быть связан с целью анализа. Изменение порога меняет sensitivity и specificity; нельзя выбирать его только по числу полученных вариантов.

Germline варианты оценивают с учетом наследования и популяционной частоты; somatic calling учитывает tumor purity, normal sample, subclonality и локальные артефакты. Structural variants и repeat expansions требуют других методов и часто не покрываются стандартным small-variant pipeline.

## 3. Аннотация и клиническая осторожность

Аннотация связывает вариант с transcript, consequence, population frequency, functional evidence и clinical databases. Патогенность — отдельный вывод с критериями доказательности; наличие варианта в базе не отменяет проверку актуальности и контекста.

## Практикум

1. Напишите пять причин, по которым истинный вариант может потеряться на этапе QC или filter.
2. Сравните информативность tumor-only и tumor–normal sequencing для somatic variant.
3. Составьте отчет, где отдельно указаны observation, evidence, uncertainty и clinical actionability.

## References

[1]: https://www.ncbi.nlm.nih.gov/datasets/ "NCBI Datasets"
[2]: https://www.ensembl.org/info/docs/tools/vep/index.html "Ensembl Variant Effect Predictor"
[3]: https://www.ebi.ac.uk/ena/browser/home "European Nucleotide Archive"
[4]: https://www.clinicalgenome.org/ "ClinGen"
