# 13. Машинное обучение в химии

> **Идея модуля:** полезная ML-модель — это не самая высокая метрика, а честно проверенная модель с понятной областью применимости.

## Цели обучения

Ученик сможет различать descriptor, label, train/test split, regression и classification, объяснить data leakage и applicability domain, а также составить минимальный отчет о качестве модели и ее неопределенности.

## 1. Химическое представление

Молекулу можно описывать fingerprints, физико-химическими дескрипторами, графом или learned representation. Представление влияет на то, какие закономерности доступны модели. RDKit полезен для работы со SMILES, fingerprints и descriptors, но числовой vector не является самой молекулой и не заменяет проверку структуры.

## 2. Честная проверка

Разделяйте train, validation и test до настройки модели. Если похожие аналоги одной серии попали в разные части split, метрика может быть завышена. Для временных или scaffold-разделений используйте split, соответствующий реальному будущему применению. Держите test set закрытым до финального сравнения.

## 3. Интерпретация и границы

R², RMSE, accuracy и AUROC отвечают на разные вопросы. Для imbalanced classification одной accuracy недостаточно. Проверяйте calibration, uncertainty, out-of-domain compounds, baseline и error slices. Объяснение feature importance не доказывает причинный механизм и не превращает корреляцию в лекарственную рекомендацию.

Материалы ML-for-Chemistry показывают формат двух лекций и трехсессионного workshop, распространяемого под CC-BY-4.0 [1]. Такой формат полезен как модель учебной последовательности: понятие → notebook → контролируемый эксперимент → критика результата.

## Практикум

1. Составьте план сравнения baseline, linear model и tree model без изменения test set.
2. Найдите два способа leakage в задаче предсказания растворимости.
3. Напишите model card: data scope, split, metric, uncertainty, failure cases и недопустимые интерпретации.

## Этические и практические ограничения

ML-вывод не следует выдавать за медицинскую, токсикологическую или производственную гарантию. Не используйте персональные или proprietary datasets без разрешения. Любой wet-lab follow-up требует отдельной валидации, контроля и оценки рисков.

## References

[1]: https://github.com/Edinburgh-Chemistry-Teaching/ML-for-Chemistry "ML for Chemistry, CC-BY-4.0"
[2]: https://scikit-learn.org/stable/ "scikit-learn documentation"
[3]: https://www.rdkit.org/ "RDKit cheminformatics"
[4]: https://pubchem.ncbi.nlm.nih.gov/ "PubChem"
