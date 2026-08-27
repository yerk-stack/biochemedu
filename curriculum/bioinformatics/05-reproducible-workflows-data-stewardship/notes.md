# 05. Воспроизводимые workflow и управление данными

> **Идея модуля:** воспроизводимость — это возможность восстановить, что было сделано, с какими данными, версиями и параметрами, а не только повторно запустить финальную команду.

## Цели обучения

Ученик сможет организовать проект с Git, environment lockfile и metadata schema, объяснить provenance и FAIR, построить workflow с промежуточными QC и сравнить локальный pipeline с Galaxy.

## 1. Четыре слоя воспроизводимости

1. **Данные:** accession, checksum, reference и metadata.
2. **Код:** версия скрипта, review и тестовые fixtures.
3. **Среда:** версия языка, библиотек, инструментов и базы данных.
4. **Логика:** workflow, параметры, критерии фильтрации и статистический план.

## 2. Galaxy и workflow

Galaxy описывает себя как open-source платформу для доступного, воспроизводимого и прозрачного анализа; histories сохраняют инструменты, версии и параметры, а workflow можно повторно использовать [1]. Это полезно для обучения и передачи pipeline, но provenance теряет смысл, если reference и input metadata не сохранены.

## 3. FAIR и отчетность

FAIR — Findable, Accessible, Interoperable, Reusable. Доступность не означает, что все данные должны быть открыты: человеческие данные могут требовать controlled access. Хороший отчет отдельно показывает QC, exclusions, intermediate outputs, negative results и uncertainty.

## Практикум

1. Создайте минимальный `README` анализа: вопрос, входы, версии, команды, output, ограничения.
2. Составьте schema для sample metadata и перечислите запрещенные неоднозначные значения.
3. Объясните, почему «у меня работает» не является достаточным доказательством воспроизводимости.

## References

[1]: https://training.galaxyproject.org/ "Galaxy Training Network"
[2]: https://training.galaxyproject.org/training-material/topics/introduction/tutorials/galaxy-reproduce/tutorial.html "Galaxy Training: How to reproduce published analyses"
[3]: https://www.ncbi.nlm.nih.gov/datasets/ "NCBI Datasets"
