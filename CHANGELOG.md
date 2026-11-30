# Changelog

\# Changelog



All notable changes to this project will be documented in this file.



The format is based on \[Keep a Changelog](https://keepachangelog.com/en/1.1.0/),

and this project adheres to \[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Все значимые изменения проекта документируются в этом файле.

Формат основан на [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/),
проект придерживается [Semantic Versioning](https://semver.org/lang/ru/).

## [Unreleased]

## [7.0.0] - 2026-11-30

### Added
- Отчёт по лабораторной работе №7 «Введение в работу с данными»
  (`report.md`, `image/`, `references.bib`).
- Презентация по лабораторной работе №7 в формате Quarto/reveal.js
  (`presentation.md`).
- Листинги кода на Julia для всех заданий:
  - считывание и запись CSV/текстовых файлов;
  - работа со словарями и `DataFrame`;
  - обработка `missing`;
  - кластеризация k-средних (`Clustering.jl`);
  - метод k ближайших соседей (`NearestNeighbors.jl`);
  - метод главных компонент (`MultivariateStats.jl`);
  - линейная регрессия.
- Скрипт сохранения всех изображений лабораторной (`save_figures.jl`).
- 8 рисунков в каталоге `image/` (fig1–fig8).
- Файл библиографии `references.bib` с 8 источниками.

### Fixed
- Заменена удалённая в DataFrames ≥ 1.0 функция `by(...)` на
  `combine(groupby(...), ...)`.
- Заменён неработающий `convert(Matrix{Float64}, df)` на
  конструктор `Matrix{Float64}(df)`.
- Исправлен вызов `reconstruct(M, F)` → `reconstruct(M, predict(M, F))`
  в разделе PCA.
- Устранена неоднозначность `transform` (DataFrames vs MultivariateStats)
  через `predict(M, F)`.

### Changed
- Все комментарии и выводы в листингах кода переведены на английский.
- Структура отчёта приведена к шаблону методических указаний.

[Unreleased]: https://github.com/vparbatova/study_2024-2025_computer-practice/compare/v7.0.0...HEAD
[7.0.0]: https://github.com/vparbatova/study_2024-2025_computer-practice/releases/tag/v7.0.0


\## \[Unreleased]



\## \[6.0.0] - 2026-11-16



\### Added



\- Лабораторная работа №6: решение моделей в непрерывном и дискретном времени на Julia.

\- Примеры из методички: экспоненциальный рост, система Лоренца, модель Лотки–Вольтерры.

\- Задания 1–8: Мальтус, логистическая модель, SIR, SEIR, дискретная Лотки–Вольтерра, конкуренция, гармонические осцилляторы.

\- Графики и фазовые портреты сохранены в папку `images/`.

\- Для анимаций приведены листинги кода (GIF не включены в презентацию).

\- Отчёт оформлен по шаблону (Markdown/Pandoc).

\- Презентация оформлена по шаблону (Quarto/reveal.js + beamer).



\[Unreleased]: https://github.com/ВАШ\_НИК/lab06/compare/v1.0.0...HEAD

\[1.0.0]: https://github.com/ВАШ\_НИК/lab06/releases/tag/v1.0.0



\## \[4.0.0] - 2026-10-13



\### Added

\- Лабораторная работа №4: решение и отчёт



\## \[3.0.0] - 2026-09-21



\### Added

\- Лабораторная работа №3: решение и отчёт



\## \[2.0.0] - 2026-09-14



\### Added

\- Лабораторная работа №2: решение и отчёт



\## \[1.0.0] - 2026-09-12



\### Added

\- Лабораторная работа №1: решение, отчёт и презентация



\## \[2.0.0] - 2026-09-14



\### Added

\- Лабораторная работа №2: решение и отчёт

