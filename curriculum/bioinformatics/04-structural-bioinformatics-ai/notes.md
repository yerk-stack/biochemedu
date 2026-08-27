# 04. Структурная биоинформатика и AI

> **Идея модуля:** предсказанная структура — это информированная гипотеза с локальной и глобальной неопределенностью, которую нужно сопоставить с экспериментом и биологическим контекстом.

## Цели обучения

Ученик сможет найти структуру в PDB и AlphaFold DB, различить experimental resolution и model confidence, объяснить pLDDT и PAE на концептуальном уровне, оценить complexes и сформулировать план проверки docking-гипотезы.

## 1. Структура, последовательность и функция

PDB содержит экспериментальные координаты и metadata; UniProt связывает белок с последовательностью и функцией; AlphaFold DB предоставляет computational predictions. Структура помогает сформулировать гипотезу об active site, interface или гибкости, но не гарантирует affinity, catalytic rate или клеточную функцию.

## 2. Оценка доверия

Local confidence оценивает конкретный участок; pairwise error estimate помогает понять относительное положение доменов. Низкое доверие может отражать intrinsically disordered region, flexible linker или недостаток evolutionary information, а не обязательно ошибку программы.

Для комплекса нужно отдельно проверить stoichiometry, orientation, ligand, protonation, membrane context и альтернативные conformations. Docking score — функция модели, а не измеренная термодинамическая свободная энергия.

## 3. AI-assisted design

Модели могут помогать приоритизировать последовательности, предсказывать fold или строить гипотезы protein–protein interaction. Design cycle требует sequence constraints, expression/solubility prediction, experimental screening и обратной связи. Усиление вычислительного этапа не отменяет biosafety review и контроль нежелательных свойств.

## Практикум

1. Сравните задачу «найти известную структуру» и «предсказать неизвестный fold» по данным и критерию успеха.
2. Напишите checklist для проверки модели белкового комплекса.
3. Объясните, почему high-confidence monomer model не доказывает правильность oligomeric state.

## References

[1]: https://alphafold.ebi.ac.uk/about "AlphaFold Protein Structure Database: About"
[2]: https://www.rcsb.org/ "RCSB Protein Data Bank"
[3]: https://www.uniprot.org/ "UniProt Knowledgebase"
