# Документация Biochem Academy

Документация помогает изучать и развивать открытую академическую базу по химии, биохимии, биологии, биотехнологии и биоинформатике.

## Учебные документы

- [Учебный маршрут](study-guide.md) — пять траекторий: фундаментальная, молекулярная, биотехнологическая, биоинформатическая и экологическая.
- [Ресурсы](resources.md) — учебники, базы данных, курсы, инструменты и правила проверки внешних материалов.
- [Актуальные источники](research-sources.md) — базовая provenance-карта для первого расширения.
- [Источники второго расширения](research-sources-v2.md) — OpenStax, Bio OER, SciComp for Chemists, CAChemE Learn, ML for Chemistry и discovery-практики; проверены 27 августа 2026 года.
- [Глоссарий](glossary.md) — ключевые термины химии, биохимии и биологии.
- [Диаграммы](diagrams/) — редактируемые исходники и визуальные схемы процессов.

## Карта curriculum

Полная карта с 53 модулями находится в [curriculum/README.md](../curriculum/README.md). Пять направлений курса:

| Направление | Содержание |
|---|---|
| Химия | атом, связь, растворы, органика, кинетика, термодинамика, аналитика, электрохимия, medicinal chemistry, Python, ML и simulations |
| Биохимия | белки, ферменты, метаболизм, сигналинг, metabolomics, proteomics, эпигенетика и chemical biology assays |
| Биология | клетка, генетика, развитие, микробиом, иммунитет, нейробиология, экология, климат, quantitative biology и microscopy |
| Биотехнология | DBTL, CRISPR, биопроцессы, biologics, environmental biotech, biosafety и Quality by Design |
| Биоинформатика | sequence analysis, NGS, variants, transcriptomics, single-cell/spatial, structural AI, statistics и multi-omics |

## Проектирование и развитие

Файлы [vision.md](vision.md), [design.md](design.md), [architecture.md](architecture.md), [features.md](features.md), [content-map.md](content-map.md) и [roadmap.md](roadmap.md) содержат планы дальнейшего превращения статической лаборатории в более крупный интерактивный учебный сайт. Эти документы являются проектными ориентирами; фактическая доступная функциональность описана в главном [README](../README.md) и в [interactive/index.html](../interactive/index.html).

## Быстрый старт

Из корня репозитория запустите:

```bash
python3 -m http.server 8000
```

Затем откройте `http://localhost:8000/interactive/index.html` и выберите расчеты, карточки, квиз, атлас структур или базу знаний.
