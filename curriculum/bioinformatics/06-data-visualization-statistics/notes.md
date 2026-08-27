# 06. Визуализация и статистика биоданных

> **Идея модуля:** visualization — это часть анализа, а не украшение отчета: она показывает распределения, batch effects, outliers и неоднородность, которые одна summary metric скрывает.

## Цели обучения

Ученик сможет выбрать график для distribution, comparison, relationship и dimension reduction, объяснить batch effect и multiple testing, а также подготовить reproducible statistical summary в Python или R.

## 1. Разведочный анализ

Начните с sample metadata, missingness, scale, duplicates и units. Boxplot, violin plot, ECDF и dot plot отвечают на разные вопросы. PCA показывает направления вариации, но не является автоматическим доказательством биологического механизма; loadings требуют проверки и контекста.

## 2. Effect size и multiple testing

P-value не сообщает размер или практическую важность эффекта. При множественных гипотезах контролируйте FDR подходящим методом и заранее фиксируйте family of tests. Не смешивайте exploratory и confirmatory claims. Для differential analysis показывайте effect size, interval, adjusted p-value и число наблюдений.

## 3. Batch и reproducible reporting

Batch correction не должна стереть реальный биологический signal. До коррекции визуализируйте batch, treatment, donor и technical covariates. SciComp for Chemists дает полезную основу для Python, Pandas, plotting, statistics и uncertainty [1], а Bioconductor поддерживает воспроизводимый анализ genomics и transcriptomics [2].

## Практикум

1. Выберите четыре графика для RNA-seq study и обоснуйте порядок.
2. Напишите statistical report для 20 гипотез с raw и adjusted p-values.
3. Найдите на PCA plot признаки confounding и предложите дополнительный metadata check.

## Ограничения

Не визуализируйте small cell или human datasets так, чтобы можно было восстановить личность. Для клинических выводов нужны проверенные endpoints, prespecified analysis и regulatory context.

## References

[1]: https://github.com/weisscharlesj/SciCompforChemists "Scientific Computing for Chemists with Python"
[2]: https://www.bioconductor.org/ "Bioconductor"
[3]: https://training.galaxyproject.org/ "Galaxy Training Network"
