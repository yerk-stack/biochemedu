# 01. Последовательности, базы данных и аннотация

> **Идея модуля:** биоинформатический вывод начинается с правильного вопроса к данным и правильного reference, а не с запуска самой сложной программы.

## Цели обучения

Ученик сможет различить FASTA и FASTQ, объяснить качество base call, выбрать pairwise или multiple sequence alignment, отличить homology от similarity и проследить путь от accession до функциональной аннотации.

## 1. Форматы и quality

FASTA хранит идентификатор и последовательность; FASTQ добавляет quality score для каждой позиции. Phred-like score связан с вероятностью ошибки, но его распределение зависит от платформы и pipeline. Перед анализом проверяют адаптеры, длину чтений, GC, дубликаты и признаки контаминации.

## 2. Поиск сходства и выравнивание

Pairwise alignment максимизирует score с учетом match, mismatch и gap penalties. BLAST использует эвристический поиск локального сходства; значимость зависит от длины, состава, database size и E-value. Similarity — измеряемая похожесть; homology — гипотеза общего происхождения и не бывает «процентной».

Multiple sequence alignment полезен для conserved residues, motifs и филогенетики. Плохие или невыравниваемые регионы могут искажать дерево; trimming требует биологического обоснования.

## 3. Базы и аннотация

NCBI Datasets позиционируется как единая точка поиска, просмотра и скачивания genomic data [1]. UniProt связывает последовательность с функциональной аннотацией, доменами и литературой; InterPro объединяет сигнатуры доменов; GO описывает функции, процессы и локализацию через контролируемую онтологию.

## Практикум

1. Постройте provenance chain: accession → reference version → downloaded file → QC → alignment → conclusion.
2. Объясните, почему короткий высокий-scoring motif не обязательно определяет функцию белка.
3. Сравните локальное и глобальное выравнивание для белков с консервативным доменом и длинными вставками.

## References

[1]: https://www.ncbi.nlm.nih.gov/datasets/ "NCBI Datasets"
[2]: https://blast.ncbi.nlm.nih.gov/Blast.cgi "NCBI BLAST"
[3]: https://www.uniprot.org/ "UniProt Knowledgebase"
[4]: https://www.ebi.ac.uk/interpro/ "InterPro"
