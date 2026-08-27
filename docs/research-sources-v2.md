# Источники для второго расширения curriculum

Проверено 27 августа 2026 года. В этот файл заносится не копируемый текст источников, а краткая provenance-карта: что доступно, какой scope полезен для курса и какие ограничения нужно соблюдать.

| Источник | Проверенный scope | Лицензия или ограничение | Как использовать в репозитории |
|---|---|---|---|
| [OpenStax Biology bundle](https://github.com/openstax/osbooks-biology-bundle) | Biology 2e, Concepts of Biology и Biology for AP; репозиторий содержит исходные материалы и обновляется | CC BY-NC-SA; требуется attribution и соблюдение NonCommercial/ShareAlike | давать ссылки на чтение, mapping по темам и задания; не копировать главы целиком |
| [learn-biology](https://github.com/davbl/learn-biology) | directory курсов, kits, MOOCs, видео и книг по molecular biology/synthetic biology | лицензия каталога и каждого внешнего ресурса проверяются отдельно | использовать как discovery directory, разделять open/paid/third-party |
| [Bio OER](https://openlab.citytech.cuny.edu/bio-oer/) | General Biology 1 и Molecular & Cell Biology: microscopy, chemistry of water, chromatography, genetics, electrophoresis, PCR, DNA fingerprinting, Hardy–Weinberg | CC BY-NC-SA; attribution и ShareAlike обязательны | вдохновлять безопасные virtual labs и practice sequence; не переносить защищенные изображения без проверки |
| [Scientific Computing for Chemists](https://github.com/weisscharlesj/SciCompforChemists) | Python/Jupyter, NumPy, Pandas, plotting, signal/noise, simulations, spectroscopy, ML, RDKit, Biopython и ChemPy | README указывает на свободную книгу; instructor answer keys отдельно ограничены copyright | ссылаться на главы и проектировать собственные exercises по данным, не копируя answer keys |
| [ML for Chemistry](https://github.com/Edinburgh-Chemistry-Teaching/ML-for-Chemistry) | две лекции и трехсессионный workshop; notebooks, datasets и environment files | в репозитории указана CC-BY-4.0 | добавить концептуальный AI/ML-for-chemistry track с train/test split, leakage, uncertainty и applicability domain |
| [Chemistry Education GitHub topic](https://github.com/topics/chemistry-education) | постоянно меняющийся каталог teaching repos, notebooks и interactive tools | лицензия проверяется для каждого проекта | использовать как периодический discovery feed, а не как единственный источник фактов |

## Метод интеграции

Репозиторий сохраняет собственные объяснения и задания, а внешние проекты используются как ссылки, comparison points и источники идей для новых практикумов. Каждое импортируемое или адаптированное содержимое должно иметь attribution, ссылку на оригинал, дату доступа и проверку лицензии.

Текстовые claims подтверждаются первичным учебником или официальной базой; GitHub topic pages используются для discovery и не считаются peer-reviewed evidence. Для computational chemistry учащийся должен фиксировать версии Python-пакетов, входные данные, random seed, split strategy, метрики и ограничения модели.

| [CAChemE/learn](https://github.com/CAChemE/learn) | интерактивные Jupyter simulations по reactors, adsorption, scale-up и process engineering; README указывает MIT | MIT; внешние Binder/nbviewer links требуют проверки доступности | дать ссылку на parameter-sweep practice и использовать как источник идей для process modeling |
| [Interactive Python Notebooks for Physical Chemistry](https://github.com/Abravene/Python-Notebooks-for-Physical-Chemistry) | browser-based exercises по kinetics, Maxwell–Boltzmann distribution, numerical/analytical solutions и Van der Waals | лицензия должна быть проверена перед копированием отдельных notebooks; answer keys ограничены автором | добавить безопасные virtual investigations без копирования ответов |
| [GitHub chemistry-education topic](https://github.com/topics/chemistry-education) | live discovery page с periodic-table tools, reaction simulators, chemistry notes, datasets и educational apps | topic catalog не гарантирует качество, безопасность или лицензию каждого repo | использовать как ежеквартальный список кандидатов для ручного review |

## Implementation check

Локальная smoke-проверка 27 августа 2026 года подтвердила, что интерактивный навигатор показывает 53 модуля, а фильтр «Биоинформатика» показывает семь карточек, включая «Визуализация и статистика биоданных» и «Интеграция multi-omics данных».
