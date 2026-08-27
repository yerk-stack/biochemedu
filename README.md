# Biochem Academy (БиоХим Академия)

### Расширенная открытая платформа по химии, биохимии, биологии, биотехнологии и биоинформатике

[![Version](https://img.shields.io/badge/version-3.0.0-blue.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE.md)
[![Interactive Class](https://img.shields.io/badge/Interactive_Class-Live-darkviolet.svg)](interactive/index.html)
[![Language](https://img.shields.io/badge/Language-Russian-red.svg)]()

> **Biochem Academy** — это открытая академическая база знаний и практическая лаборатория для старшеклассников, студентов, олимпиадников и самостоятельных исследователей.
>
> Новая версия расширяет классический курс до пяти направлений: от химической основы и молекулярных механизмов до биопроцессов, геномного анализа, single-cell данных и AI-поддержанной структурной биологии.

---

## Что нового в версии 3.0

Проект вырос с 23 до **44 учебных модулей**. Добавлены отдельные треки [биотехнологии](curriculum/biotechnology/README.md) и [биоинформатики](curriculum/bioinformatics/README.md), а существующие разделы дополнены темами развития, микробиома, климата, аналитической и медицинской химии, сигналинга, метаболомики, протеомики, эпигенетики и структурного AI.

| Трек | Новое покрытие |
|---|---|
| Биология | развитие и регенерация, organoids, микробиом и вирусы, eDNA, климат и биоразнообразие |
| Химия | аналитическая химия, спектроскопия, электрохимия, биосенсоры, medicinal chemistry и molecular design |
| Биохимия | клеточный сигналинг, metabolomics, flux analysis, proteomics, structural biology, epigenetics и epitranscriptomics |
| Биотехнология | DBTL, CRISPR и gene therapy, биопроцессы, вакцины и biologics, plant/environmental biotech, biosafety |
| Биоинформатика | sequence analysis, NGS/variants, RNA-seq, single-cell/spatial, structural AI, FAIR и reproducible workflows |

---

## Интерактивная лаборатория

Файл [`interactive/index.html`](interactive/index.html) — самостоятельная HTML5/CSS3/JavaScript-лаборатория без сборки и зависимостей. В ней доступны шесть расчетных инструментов, транслятор ДНК, график Михаэлиса–Ментен, карточки с прогрессом, квиз с разбором, каталог структур RCSB PDB и поиск по учебным модулям.

Чтобы запустить ее локально из корня репозитория:

```bash
python3 -m http.server 8000
```

Откройте [`http://localhost:8000/interactive/index.html`](http://localhost:8000/interactive/index.html). Сервер нужен для переходов к локальным Markdown-конспектам.

---

## Учебные направления

### Химия

[Полная карта химии](curriculum/chemistry/README.md) содержит 11 модулей: квантовые основы, связь, стехиометрия, кислотно-основные равновесия, органические механизмы, кинетика, термодинамика, координационная химия, аналитическая химия и спектроскопия, электрохимия и медицинская химия.

### Биохимия

[Полная карта биохимии](curriculum/biochemistry/README.md) содержит 11 модулей: белки и ферменты, биоэнергетика, центральный метаболизм, дыхательная цепь, липиды, нуклеиновые кислоты, клеточный сигналинг, метаболомика, протеомика, структурная биология, эпигенетика и эпитранскриптомика.

### Биология

[Полная карта биологии](curriculum/biology/README.md) содержит 11 модулей: клетка, генетика, эволюция, физиология, экология, иммунология, нейробиология, развитие и регенерация, микробиология и вирусология, микробиом, климат и сохранение биоразнообразия.

### Биотехнология

[Новый трек биотехнологии](curriculum/biotechnology/README.md) проходит через цикл Design–Build–Test–Learn, редактирование генома и gene therapy, биопроцессы и GMP, вакцины и клеточные продукты, plant/environmental biotech и biosafety/biosecurity/ethics.

### Биоинформатика

[Новый трек биоинформатики](curriculum/bioinformatics/README.md) учит работать с FASTA/FASTQ, базами и аннотацией, NGS и VCF, transcriptomics, single-cell и spatial data, PDB/AlphaFold и воспроизводимыми workflow.

---

## Открытые источники и актуальность

Новые материалы опираются на [EMBL-EBI Training](https://www.ebi.ac.uk/training/), [NCBI Datasets](https://www.ncbi.nlm.nih.gov/datasets/), [Galaxy Training Network](https://training.galaxyproject.org/), [AlphaFold Protein Structure Database](https://alphafold.ebi.ac.uk/about), [RCSB PDB](https://www.rcsb.org/), [WHO Laboratory Biosafety Manual](https://www.who.int/publications/i/item/9789240011311), [FDA CASGEVY](https://www.fda.gov/vaccines-blood-biologics/casgevy), [IUPAC Gold Book](https://goldbook.iupac.org/) и [NIST Chemistry WebBook](https://webbook.nist.gov/chemistry/). Краткая таблица источников и дата проверки находятся в [docs/research-sources.md](docs/research-sources.md).

Текущие регуляторные статусы, количественные показатели баз данных и клинические применения меняются. Такие сведения в конспектах сопровождаются ссылкой и датой проверки; медицинские и лабораторные действия требуют профильного надзора и местных правил.

---

## Навигация по репозиторию

| Раздел | Содержание |
|---|---|
| [Curriculum](curriculum/README.md) | 44 модуля в пяти направлениях |
| [Interactive lab](interactive/index.html) | расчеты, карточки, квиз, атлас и поиск |
| [Assessments](assessments/README.md) | олимпиадные кейсы, задачи и тесты |
| [Docs](docs/README.md) | учебные маршруты, глоссарий, ресурсы, диаграммы и исследовательские источники |
| [Templates](templates/) | шаблоны конспектов и заданий |

## Вклад в проект

Академический вклад приветствуется. Перед изменением материалов ознакомьтесь с [CONTRIBUTING.md](CONTRIBUTING.md), используйте шаблоны и указывайте источники, уровень уверенности, ограничения метода и способ проверки.

## Лицензия

Проект распространяется по открытой лицензии **MIT**. Полный текст доступен в [LICENSE.md](LICENSE.md).
