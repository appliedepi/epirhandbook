# 45  Dizin etkileşimleri

Bu sayfada, dizinler (klasörler) oluşturduğunuz, etkileşimde bulunduğunuz, kaydettiğiniz ve içe aktardığınız genel senaryoları ele alıyoruz.

## 45.1 Hazırlık

### **fs** paketi

**fs** paketi, dizin etkileşimlerini kolaylaştıran ve bazı **base** R fonksiyonlarını geliştiren bir **tidyverse** paketidir. Aşağıdaki bölümlerde genellikle **fs**’den gelen fonksiyonları kullanacağız.

``` r
pacman::p_load(
  fs,             # dosya/dizin etkileşimleri
  rio,            # içe/dışa aktarma
  here,           # göreceli dosya yolakları
  tidyverse)      # veri yönetimi ve görselleştirme
```

### Dizini bir dendrogram ağacı olarak yazdırın

**fs**’den `dir_tree()` fonksiyonunu kullanın.

Klasör dosya yolunu `path =` olarak sağlayın. Yalnızca bir seviyeyi göstermek için `recurse = FALSE`, tüm alt seviyelerdeki tüm dosyaları göstermek için `recurse = TRUE` kullanın. Aşağıda, R projesi için kısayol olarak `here()` kullanıyoruz ve bu el kitabının örnek verilerini içeren “data” alt klasörünü belirledik. “data” ve alt klasörlerindeki tüm dosyaları gösterecek şekilde ayarladık.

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

## 45.2 Bir dizindeki dosyaları listeleyin

Bir dizindeki yalnızca dosya adlarını listelemek için **base** R’dan `dir()` kullanabilirsiniz. Örneğin, aşağıdaki kod el kitabının yedi örnek vaka listesini **appliedepidata** paketinin `save_data()` fonksiyonuyla geçici bir “linelists” klasörüne yazar ve ardından dosya adlarını listeler. Kendi R projenizde göreli bir dosya yolunu `here()` ile, örneğin `here("data", "example", "linelists")` şeklinde verirsiniz. `here()` hakkında daha fazla bilgiyi [İçe ve dışa aktarma](importing.llms.md) sayfasında okuyabilirsiniz.

``` r
# el kitabının yedi örnek vaka listesini geçici bir "linelists" klasörüne yazın
linelists_dir <- fs::path(tempdir(), "linelists")
fs::dir_create(linelists_dir)
for (name in c("example_case_linelist_2020_10_02", "example_case_linelist_2020_10_03",
               "example_case_linelist_2020_10_04", "example_case_linelist_2020_10_05",
               "example_case_linelist20201006", "example_20201007linelist",
               "example_case_linelist_2020_10_08")) {
  appliedepidata::save_data(name = name, path = linelists_dir)
}

# dosya adları
dir(linelists_dir)
```

    [1] "example_20201007linelist.csv"         
    [2] "example_case_linelist_2020-10-02.csv" 
    [3] "example_case_linelist_2020-10-03.csv" 
    [4] "example_case_linelist_2020-10-04.csv" 
    [5] "example_case_linelist_2020-10-05.csv" 
    [6] "example_case_linelist_2020-10-08.xlsx"
    [7] "example_case_linelist20201006.csv"    

Dizin dosyalarının tam dosya yollarını listelemek için **fs**’den `dir_ls()` kullanabilirsiniz. **base** R’deki bir alternatif `list.files()`’dir.

``` r
# dosya yolları
dir_ls(linelists_dir)
```

    linelists/example_20201007linelist.csv
    linelists/example_case_linelist20201006.csv
    linelists/example_case_linelist_2020-10-02.csv
    linelists/example_case_linelist_2020-10-03.csv
    linelists/example_case_linelist_2020-10-04.csv
    linelists/example_case_linelist_2020-10-05.csv
    linelists/example_case_linelist_2020-10-08.xlsx

Bir dizindeki her dosyayla ilgili tüm meta veri bilgilerini almak için (ör. yol, değişiklik tarihi vb.), **fs**’den `dir_info()` kullanabilirsiniz.

Bu, örneğin dosyanın en son sürümünü içe aktarmak istediğinizde, dosyanın son değişiklik zamanını çıkarmak istiyorsanız özellikle yararlı olabilir. Bunun bir örneği için [İçe ve dışa aktarma](importing.llms.md) sayfasına bakın.

``` r
# dosya bilgisi
dir_info(linelists_dir)
```

İşte döndürülen veri çerçevesi. Tüm sütunları görmek için sağa kaydırın.

## 45.3 Dosya bilgisi

Belirli bir dosya hakkında meta veri bilgilerini çıkarmak için, **fs**’den `file_info()` (veya **base** Rndan `file.info()`) kullanabilirsiniz.

``` r
file_info(here("data", "case_linelists", "linelist_cleaned.rds"))
```

Burada sonucu dizine eklemek ve yalnızca `modification_time` değerini döndürmek için `$` kullanıyoruz.

``` r
file_info(here("data", "case_linelists", "linelist_cleaned.rds"))$modification_time
```

    [1] "2026-12-18 10:32:09 UTC"

## 45.4 Var olup olmadığını kontrol edin

### R nesneleri

Bir R nesnesinin \* R içinde \* olup olmadığını kontrol etmek için **base** Rndan `exists()` kullanabilirsiniz (nesne adını tırnak içinde sağlayın).

``` r
exists("linelist")
```

    [1] FALSE

Bazı **base** R paketlerinin, sahne arkasında “data” gibi genel nesne adları kullandığını ve `inherit = FALSE` belirtilmediği sürece TRUE olarak görüneceğini unutmayın. Bu, veri kümenizi “data” olarak adlandırmamanın bir nedenidir.

``` r
exists("data")
```

    [1] TRUE

``` r
exists("data", inherit = FALSE)
```

    [1] FALSE

Bir fonksiyon yazıyorsanız, bir argümanın mevcut olup olmadığını kontrol etmek için `exists()` yerine **base** Rndan `missing()` kullanmalısınız.

### Dizinler

Bir dizinin var olup olmadığını kontrol etmek için, **fs**’den `is_dir()` dizinine dosya yolunu (ve dosya adını) sağlayın. `TRUE` yazısının yazdırıldığını görmek için sağa kaydırın.

``` r
is_dir(here("data"))
```

    data 
    TRUE 

Alternatif olarak **base** Rndan `file.exists()` kullanılabilir.

### Dosyalar

Belirli bir dosyanın var olup olmadığını kontrol etmek için **fs**’den `is_file()` kullanın. `TRUE` yazısının yazdırıldığını görmek için sağa kaydırın.

``` r
is_file(here("data", "case_linelists", "linelist_cleaned.rds"))
```

    data/case_linelists/linelist_cleaned.rds 
                                        TRUE 

**base** R’deki bir alternatif `file.exists()`tir.

## 45.5 Oluşturmak

### Dizinler

Yeni bir dizin (klasör) oluşturmak için **fs**’den `dir_create()` kullanabilirsiniz. Dizin zaten mevcutsa, üzerine yazılmaz ve hiçbir hata döndürülmez.

``` r
dir_create(here("data", "test"))
```

Bir alternatif, dizin zaten mevcutsa bir hata gösterecek olan **base** R’deki `dir.create()`dir. Buna karşılık, bu senaryoda `dir_create()` sessiz olacaktır.

### Dosyalar

**fs**’den `file_create()` ile (boş) bir dosya oluşturabilirsiniz. Dosya zaten mevcutsa, üzerine yazılmaz veya değiştirilmez.

``` r
file_create(here("data", "test.rds"))
```

**base** R’deki alternatifi `file.create()`. Ancak dosya zaten mevcutsa, bu seçenek dosyayı kesecektir. `file_create()` kullanırsanız, dosya değişmeden kalacaktır.

### Yoksa oluşturun

YAPIM AŞAMASINDA…

## 45.6 Silmek

### R nesneleri

Bir R nesnesini kaldırmak için **base** Rndan `rm()` kullanın.

### Dizinler

**fs**’den `dir_delete()` kullanın.

### Dosyalar

Dosyaları **fs** içinden `file_delete()` ile silebilirsiniz.

## 45.7 Diğer dosyaları çalıştırma

### `source()`

Bir R betiğini başka bir R betiğinden çalıştırmak için `source()` komutunu kullanabilirsiniz (**base** Rndan).

``` r
source(here("scripts", "cleaning_scripts", "clean_testing_data.R"))
```

Bu, yukarıdaki R komut dosyasını görüntülemeye ve komut dosyasının sağ üst köşesindeki “Kaynak” düğmesine tıklamaya eşdeğerdir. Bu, betiği çalıştıracak, ancak özellikle istenmedikçe sessizce yapacak (R konsoluna çıktı yok). Soru-cevap modunda R konsolu aracılığıyla bir kullanıcıyla etkileşim kurmak için source() kullanma örnekleri için \[Etkileşimli konsol\] sayfasındaki sayfaya bakabilirsiniz.

[![](images/source_button.png)](images/source_button.png)

### `render()`

`render()`, en sık R işaretleme komut dosyaları için kullanılan `source()`’un bir varyasyonudur. R işaretleme dosyası olan `input =` ve ayrıca `output_format =` (tipik olarak “html_document”, “pdf_document”, “word_document”, ““) sağlamaktadır.

Daha fazla ayrıntı için [R Markdown ile Raporlar](rmarkdown.llms.md) hakkındaki sayfaya bakabilirsiniz. Ayrıca `render()` belgelerine [buradan](https://rmarkdown.rstudio.com/docs/reference/render.html) veya `?render` girerek bakabilirsiniz.

### Dosyaları dizinde çalıştırın

Bir *for loop* oluşturabilir ve bunu `dir()` ile tanımlanan bir dizindeki her dosyayı `source()` için kullanabilirsiniz.

``` r
for(script in dir(here("scripts"), pattern = ".R$")) {   # R Project'in "scripts" klasöründeki her bir komut dosyası adı için (.R uzantılı)
  source(here("scripts", script))                        # dosyayı, komut dosyaları klasöründe bulunan eşleşen adla kaynaklayın
}
```

Yalnızca belirli komut dosyalarını çalıştırmak istiyorsanız, bunları şu şekilde adlarıyla tanımlayabilirsiniz:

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

**fs** ve **base** R fonksiyonlarının [karşılaştırması](https://cran.r-project.org/web/packages/fs/vignettes/function-comparisons.html)

### Dosyaları dizine aktarın

Tek tek dosyaları içe ve dışa aktarmak için [İçe ve dışa aktarma](importing.llms.md) hakkındaki sayfaya bakabilirsiniz.

Ayrıca dosya meta verilerine bakarak *veya* dosya adındaki bir tarihe dayalı olarak en son dosyayı otomatik olarak içe aktarma yöntemleri için [İçe ve dışa aktarma](importing.llms.md) sayfasına bakabilirsiniz.

**purrr** paketinin aşağıdakileri gösterdiği bir örnek için [Yineleme, döngüler ve listeler](iteration.llms.md) hakkındaki sayfaya bakabilirsiniz:

- Bir veri çerçevesini bölme ve birden çok CSV dosyası olarak kaydetme
- Bir veri çerçevesini bölme ve her bir parçayı tek bir Excel çalışma kitabında ayrı bir sayfa olarak kaydetme
- Birden fazla CSV dosyasını içe aktarma ve bunları tek bir veri çerçevesinde birleştirme
- Birden çok sayfa içeren bir Excel çalışma kitabını içe aktarma ve bunları tek bir veri çerçevesinde birleştirme

## 45.8 **base** R

Belirtilen bir dizindeki dosyaları listelemekle aynı işlemi gerçekleştiren `list.files()` ve `dir()` fonksiyonlarına aşağıda bakın. `ignore.case =` veya aranacak belirli bir desen belirtebilirsiniz. `pattern =` bir dosya glob’u değil, düzenli ifade alır; bu nedenle `"\\.csv$"`, “.csv ile biter” anlamına gelir.

``` r
list.files(path = here("data"))

list.files(path = here("data", "example"), pattern = "\\.csv$")
# dir(path = here("data", "example"), pattern = "\\.csv$")

list.files(path = here("data", "example"), pattern = "hospital", ignore.case = TRUE)
```

Bir dosya şu anda “açık” ise, klasörünüzde “~\$hospital_linelists.xlsx” gibi bir yaklaşık işareti olacak şekilde görüntülenir.

## 45.9 Kaynaklar

https://cran.r-project.org/web/packages/fs/vignettes/function-comparisons.html
