# 13. Микроскопия и количественная визуализация клеток

> **Идея модуля:** изображение — это измерение с optical system, sampling, noise и segmentation assumptions, а не прозрачное окно в клетку.

## Цели обучения

Ученик сможет различать brightfield, fluorescence и confocal concepts, объяснить resolution и signal-to-noise, описать flat-field/background correction и перечислить риски автоматической segmentation.

## 1. Что измеряет микроскоп

Magnification увеличивает изображение, но не гарантирует resolution. Resolution зависит от optical design, wavelength, numerical aperture, sample preparation и detector. Pixel size и field of view определяют sampling; слишком редкий sampling может скрыть детали, а слишком плотный не создаст информацию из воздуха.

## 2. Fluorescence и артефакты

Контролируйте background, autofluorescence, bleaching, saturation, bleed-through и illumination nonuniformity. Negative control помогает понять background, positive control — наличие ожидаемого signal, а reference marker — сопоставить localization. Один яркий кадр не доказывает изменение abundance.

## 3. Image analysis

До segmentation зафиксируйте preprocessing. Thresholding, object counting и intensity extraction чувствительны к blur, focus, overlap и selection bias. Для ML segmentation нужен validation set с понятной разметкой, а метрика должна отражать задачу: pixel overlap и object detection отвечают на разные вопросы.

## Практикум

1. Подпишите pipeline: acquisition → metadata → background correction → segmentation → QC → summary.
2. Сравните, как saturation и background меняют mean intensity.
3. Напишите three-point QC checklist для автоматического cell counting.

## Безопасность и этика

Лазеры, UV, фиксирующие агенты и биологические образцы требуют обучения и локальных SOP. Не загружайте изображения пациентов или доноров в публичные модели без правового основания и de-identification.

## References

[1]: https://openlab.citytech.cuny.edu/bio-oer/ "Biology Open Educational Resources, City Tech"
[2]: https://www.ebi.ac.uk/training/ "EMBL-EBI Training"
[3]: https://imagej.net/ "ImageJ"
