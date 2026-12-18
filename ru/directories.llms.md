# 45  Взаимодействие директорий

На этой странице мы рассмотрим распространенные сценарии создания, взаимодействия, сохранения и импорта директорий (папок).

## 45.1 Подготовка

### пакет **fs**

Пакет **fs** - это пакет **tidyverse**, который способствует взаимодействиям директорий, улучшая некоторые функции **base** R. В разделах ниже мы часто будем использовать функции из **fs**.

``` r
pacman::p_load(
  fs,             # взаимодействия файлов/директорий
  rio,            # импорт/экспорт
  here,           # относительные пути к файлам
  tidyverse)      # управление данными и визуализация
```

### Печать директории в виде дерева дендрограмм

Используем функцию `dir_tree()` из **fs**.

Задайте путь к папке в `path =`. Используйте `recurse = FALSE`, чтобы показать только один уровень, или `recurse = TRUE`, чтобы показать все файлы на всех суб-уровнях. Ниже мы используем `here()` в качестве сокращения для проекта R и уточняем подпапку “data”, которая содержит примеры данных этого руководства. Мы задаем отображение всех файлов в “data” и подпапках.

``` r
fs::dir_tree(path = here("data"), recurse = TRUE)
```

    data
    ├── case_linelists
    │   └── linelist_cleaned.rds
    ├── example
    │   ├── central_hospital.csv
    │   ├── district_weekly_count_data.xlsx
    │   ├── fluh7n9_china_2013.csv
    │   ├── hospital_linelists.xlsx
    │   ├── military_hospital.csv
    │   ├── missing.csv
    │   ├── other.csv
    │   ├── port_hospital.csv
    │   └── st_marks_maternity_hospital.csv
    ├── flexdashboard
    │   ├── outbreak_dashboard.Rmd
    │   ├── outbreak_dashboard.html
    │   └── outbreak_dashboard_test.html
    └── malaria_app
        ├── app.R
        ├── data
        │   └── facility_count_data.rds
        ├── funcs
        │   └── plot_epicurve.R
        ├── global.R
        ├── malaria_app.Rproj
        ├── server.R
        └── ui.R

## 45.2 Список файлов в директории

Чтобы указать только имена файлов в директории, вы можете использовать `dir()` из **base** R. Например, код ниже записывает семь примеров построчных списков из руководства во временную папку “linelists” с помощью `save_data()` из пакета **appliedepidata**, а затем выводит имена их файлов. В своем проекте R вы бы задали относительный путь с помощью `here()`, например `here("data", "example", "linelists")`. О функции `here()` вы можете больше прочитать на странице [Импорт и экспорт](importing.llms.md).

``` r
# записываем семь примеров построчных списков из руководства во временную папку "linelists"
linelists_dir <- fs::path(tempdir(), "linelists")
fs::dir_create(linelists_dir)
for (name in c("example_case_linelist_2020_10_02", "example_case_linelist_2020_10_03",
               "example_case_linelist_2020_10_04", "example_case_linelist_2020_10_05",
               "example_case_linelist20201006", "example_20201007linelist",
               "example_case_linelist_2020_10_08")) {
  appliedepidata::save_data(name = name, path = linelists_dir)
}

# file names
dir(linelists_dir)
```

    [1] "example_20201007linelist.csv"         
    [2] "example_case_linelist_2020-10-02.csv" 
    [3] "example_case_linelist_2020-10-03.csv" 
    [4] "example_case_linelist_2020-10-04.csv" 
    [5] "example_case_linelist_2020-10-05.csv" 
    [6] "example_case_linelist_2020-10-08.xlsx"
    [7] "example_case_linelist20201006.csv"    

Чтобы указать полные пути к файлам для файлов директории, вы можете использовать `dir_ls()` из **fs**. Альтернативой в **base** R является `list.files()`.

``` r
# file paths
dir_ls(linelists_dir)
```

    linelists/example_20201007linelist.csv
    linelists/example_case_linelist20201006.csv
    linelists/example_case_linelist_2020-10-02.csv
    linelists/example_case_linelist_2020-10-03.csv
    linelists/example_case_linelist_2020-10-04.csv
    linelists/example_case_linelist_2020-10-05.csv
    linelists/example_case_linelist_2020-10-08.xlsx

Чтобы получить всю информацию о метаданных для каждого файла в директории, (например, путь, дата изменения и т.п.) вы можете использовать `dir_info()` из **fs**.

Это может быть особенно полезным, если вы хотите извлечь время последнего изменения из файла, например, если вы хотите импортировать наиболее последнюю версию файла. Для примера см. страницу [Импорт и экспорт](importing.llms.md).

``` r
# file info
dir_info(linelists_dir)
```

Вот выдан датафрейм. Пролистайте вправо, чтобы увидеть все столбцы.

## 45.3 Информация о файле

Чтобы извлечь информацию о метаданных о конкретном файле, вы можете использовать `file_info()` из **fs** (или `file.info()` из **base** R).

``` r
file_info(here("data", "case_linelists", "linelist_cleaned.rds"))
```

Здесь мы используем `$`, чтобы индексировать результат и выдать только значение времени изменения `modification_time`.

``` r
file_info(here("data", "case_linelists", "linelist_cleaned.rds"))$modification_time
```

    [1] "2026-12-18 10:32:10 UTC"

## 45.4 Проверка существования

### Объекты R

Вы можете использовать `exists()` из **base** R, чтобы проверить, существует ли объект R *внутри* R (задайте имя объекта в кавычках).

``` r
exists("linelist")
```

    [1] FALSE

Обратите внимание, что некоторые пакеты **base** R используют общие имена объектов, такие как “data” фоново, они будут отражены как TRUE (ИСТИНА), если не уточнить `inherit = FALSE`. Это одна из причин, почему не стоит называть ваш набор данных “data”.

``` r
exists("data")
```

    [1] TRUE

``` r
exists("data", inherit = FALSE)
```

    [1] FALSE

Если вы пишите функцию, вам следует использовать `missing()` из **base** R, чтобы проверить наличие аргумента вместо `exists()`.

### Директории

Чтобы проверить, существует ли директория, задайте путь к файлу (и имя файла) в `is_dir()` из **fs**. Пролистайте вправо, чтобы увидеть, что напечатано `TRUE`.

``` r
is_dir(here("data"))
```

    data 
    TRUE 

Альтернативой будет `file.exists()` из **base** R.

### Файлы

Чтобы проверить, существует ли конкретный файл, используйте `is_file()` из **fs**. Пролистайте вправо, чтобы увидеть, что напечатано `TRUE`.

``` r
is_file(here("data", "case_linelists", "linelist_cleaned.rds"))
```

    data/case_linelists/linelist_cleaned.rds 
                                        TRUE 

Альтернативой из **base** R будет `file.exists()`.

## 45.5 Создание

### Директории

Чтобы создать новую директорию (папку), вы можете использовать `dir_create()` из **fs**. Если директория уже существует, она не будет перезаписана сверу, и не будет выдаваться ошибка.

``` r
dir_create(here("data", "test"))
```

Альтернативой является `dir.create()` из **base** R, которая выдаст ошибку, если директория уже существует. Наоборот, `dir_create()` в этом сценарии не выдаст никаких сообщений.

### Файлы

вы можете создать (пустой) файл с помощью `file_create()` из **fs**. Если файл уже существует, он не будет перезаписан или изменен.

``` r
file_create(here("data", "test.rds"))
```

Альтернативой из **base** R является `file.create()`. Но если файл уже существует, эта опция его обрезан. Если вы используете `file_create()`, файл останется неизменным.

### Создание, если не существует

В РАЗРАБОТКЕ

## 45.6 Удаление

### Объекты R

Используйте `rm()` из **base** R, чтобы удалить объект R.

### Директории

Используйте `dir_delete()` из **fs**.

### Файлы

Вы можете удалить файлы с помощью `file_delete()` из **fs**.

## 45.7 Выполнение других файлов

### `source()`

Чтобы выполнить один скрипт R из другого скрипта R, вы можете использовать команду `source()` (из **base** R).

``` r
source(here("scripts", "cleaning_scripts", "clean_testing_data.R"))
```

Это эквивалентно просмотру приведенного выше скрипта R и нажатию кнопки “Source” в правом верхнем углу скрипта. Это приведет к выполнению скрипта, но сделает это незаметно (без вывода на консоль R), если это не предусмотрено специально. См. страницу \[Интерактивная консоль\], где есть примеры использования source() для взаимодействия с пользователем через консоль R в режиме вопросов и ответов.

[![](images/source_button.png)](images/source_button.png)

### `render()`

`render()` - вариация `source()`, наиболее часто используемая для скриптов R markdown. Вы задаете `input =`, который является файлом R markdown, а также `output_format =` (как правило, “html_document”, “pdf_document”, “word_document”, ““)

См. дополнительные детали на странице [Отчеты с помощью R Markdown](rmarkdown.llms.md). Также см. документацию по `render()` [тут](https://rmarkdown.rstudio.com/docs/reference/render.html) или введя `?render`.

### Выполнение файлов в директории

Вы можете создать *цикл for* и использовать его для `source()` для каждого файла в директории, указанного в `dir()`.

``` r
for(script in dir(here("scripts"), pattern = ".R$")) {   # для каждого имени скрипта в папке проекта R "scripts" (с расширением .R)
  source(here("scripts", script))                        # запрос файла с соответствующим именем, который существует в папке скриптов
}
```

Если вы хотите выполнить только определенные скрипты, вы можете определить их по имени следующим образом:

``` r
scripts_to_run <- c(
     "epicurves.R",
     "demographic_tables.R",
     "survival_curves.R"
)

for(script in scripts_to_run) {
  source(here("scripts", script))
}
```

Вот [сравнение](https://cran.r-project.org/web/packages/fs/vignettes/function-comparisons.html) функций **fs** и **base** R.

### Импорт файлов в директорию

По вопросам импорта и экспорта отдельных файлов см. страницу [Импорт и экспорт](importing.llms.md).

Также см. на странице [Импорт и экспорт](importing.llms.md) методы автоматического импорта наиболее свежего файла на основе даты в имени файла *или* с помощью рассмотрения мета-данных файла.

См. страницу [Итерации, циклы и списки](iteration.llms.md) для примера с пакетом **purrr**, демонстрирующего:

- Разделение датафрейма и сохранение его как нескольких файлов CSV  
- Разделения датафрейма и сохранения каждой части как отдельного листа в рабочей книге Excel  
- Импорта нескольких файлов CSV и объединения их в один датафрейм  
- Импорта рабочей книги Excel с несколькими листами и объединения их в один датафрейм

## 45.8 **base** R

См. функции ниже `list.files()` и `dir()`, которые проводят те же операции создания списка файлов в указанной директории. Вы можете задать `ignore.case =` или конкретную последовательность, которую надо найти. `pattern =` принимает регулярное выражение, а не файловый шаблон (glob), поэтому `"\\.csv$"` означает “заканчивается на .csv”.

``` r
list.files(path = here("data"))

list.files(path = here("data", "example"), pattern = "\\.csv$")
# dir(path = here("data", "example"), pattern = "\\.csv$")

list.files(path = here("data", "example"), pattern = "hospital", ignore.case = TRUE)
```

Если файл в настоящее время “открыт”, он будет отображаться в вашей папкой с тильдой в начале, например, “~\$hospital_linelists.xlsx”.

## 45.9 Ресурсы

https://cran.r-project.org/web/packages/fs/vignettes/function-comparisons.html
