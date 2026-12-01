---
title: 'traps-and-ethics'
teaching: 10
exercises: 2
---

:::::::::::::::::::::::::::::::::::::: questions 

- How do you write a lesson using R Markdown and `{sandpaper}`?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Explain how to use markdown with the new lesson template
- Demonstrate how to include pieces of code, figures, and nested challenge blocks

::::::::::::::::::::::::::::::::::::::::::::::::

De er blevet bedre. Men...

Særligt ved tidyverse funktioner har vi oplevet at de har fundet mønstret `geom_` og så navnet på hvad det er for et plot man vil lave.

Og så har botten selv opfundet nye funktioner der lyder rigtige. Men ikke eksisterer

Ofte udfordringer med at få de korrekte argumentnavne på.

Nok et udtryk for at de er trænet på de sidste 20 års materiale. Og når argumentet skiftede navn
for 2 år siden, er der 9 gange så meget træningsmateriale der nævner det gamle navn...

De fleste R-funktioner bruger na.rm = TRUE for at fjerne manglende værdier før funktionen kører.

Enkelte af dem bruger andre argumentnavne og værdier. Det kan der gå ged i.

IKKE UPLOADE DINE DATA TIL CHATTY

Undertiden er det helt uproblematisk. Undertiden fører det til en overskrift i Ekstra Bladet. 

Et trick er at generere fake data. Og den lette måde er `FakeDataR`

generate_fake_data tager en eksisterende dataframe, og returnerer en ny, med samme struktur, og data der følger (ca) samme fordeling som de oprindelige data.

The function attempts to identify personal identifiable data.

Pas på kategoriske variable der er kodet som tal. De bliver behandlet som tal...

Øh? der er noget galt med forks? ugeb=

``` r
library(FakeDataR)
generate_fake_data(mtcars) |> saveRDS(file = "/episodes/data/test.rds")
```

``` warning
Warning in gzfile(file, mode): cannot open compressed file
'/episodes/data/test.rds', probable reason 'No such file or directory'
```

``` error
Error in `gzfile()`:
! cannot open the connection
```

``` r
FakeDataR::generate_llm_prompt("test.rds", write_file = FALSE) 
```

``` output
[1] "Context:\n- The attached dataset is FAKE and privacy-safe. It mirrors the real data's structure (column types, factor levels, NA/blank rates, date/time classes) but contains no real values.\n\n\nWhat I want from you:\n1) Propose an analysis plan suitable for the real dataset that has the SAME structure.\n2) Provide reusable, parameterized R code (prefer tidyverse) for EDA, key summaries, and relevant models/tests.\n3) Do NOT draw conclusions from the FAKE values; they are placeholders.\n\nFiles:\n- Fake data: test.rds\n\n\nImportant constraints:\n- Treat column names/types and missingness patterns as true.\n- If factor labels look generic (e.g., 'Category A'), treat them as placeholders.\n\n"
```

generate_llm_prompt giver metadata på data, og en umiddelbar prompt at kaste efter 


``` r
library(tidyverse)
```

``` output
── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
✔ dplyr     1.2.1     ✔ readr     2.2.0
✔ forcats   1.0.1     ✔ stringr   1.6.0
✔ ggplot2   4.0.4     ✔ tibble    3.3.1
✔ lubridate 1.9.5     ✔ tidyr     1.3.2
✔ purrr     1.2.2     
── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
✖ dplyr::filter() masks stats::filter()
✖ dplyr::lag()    masks stats::lag()
ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors
```

``` r
mtcars |>  mutate(cyl = as.factor(cyl)) |> 
generate_fake_data()  
```

``` output
        mpg cyl      disp        hp     drat       wt     qsec         vs
1  27.32169   4 139.41769 156.05510 2.982889 2.111386 20.17709 0.52110084
2  12.08890   8 402.08675 328.31943 3.674409 2.846119 22.83102 0.30470291
3  31.53446   8 310.54980 285.25185 3.033797 1.806894 20.19531 0.66210388
4  28.91911   8 435.12080 329.88144 2.768188 3.730180 21.14050 0.94687627
5  22.80693   4 156.42507 321.53464 2.918315 4.893587 16.64169 0.45908480
6  16.84058   4  84.36193 122.89836 2.962167 3.949899 19.95867 0.19269592
7  24.31976   8 124.92666 320.11679 3.071917 3.465095 16.48665 0.77706565
8  20.37303   8 225.86574 191.80216 3.702974 2.737135 20.47905 0.73289418
9  13.25197   8 357.27798 222.24860 4.315686 3.590395 16.66272 0.75842135
10 18.11570   8 120.68668 270.43961 3.584827 3.057349 16.61638 0.56412162
11 29.19460   4 116.32744 195.84792 3.913913 2.743457 15.32032 0.17324845
12 15.37089   8 277.30540 228.91291 4.583650 3.014747 21.53623 0.26995407
13 29.55705   8 266.66434 177.49147 4.247817 1.709815 15.84999 0.10238434
14 22.49498   8 182.73156 124.06043 4.124899 4.181726 20.36106 0.86659635
15 15.62902   4 370.81968 330.12475 3.918810 4.515985 18.77496 0.46287592
16 11.95561   4 385.72496 228.32171 3.053241 3.932307 17.44958 0.99641684
17 30.14792   6 215.77868 332.74698 3.809825 5.140386 19.11040 0.79636884
18 17.02932   6 320.19387 297.79919 2.877696 2.041155 21.94094 0.45501689
19 31.79247   8 448.71358 114.04361 4.499329 3.073358 20.24890 0.08646917
20 18.39524   8 102.79829 202.01881 3.113453 4.750769 22.76081 0.32420438
21 19.82947   6 238.33870 153.61890 3.999699 4.692577 18.42254 0.69103244
22 27.00041   4 332.70638 130.80307 2.976046 2.769845 18.05819 0.49599943
23 20.18230   4 119.05053 218.36299 3.439572 3.255893 21.83191 0.12374892
24 12.80517   4 127.11062  91.95868 4.903875 2.982274 14.81626 0.93667820
25 33.88029   6 165.65644 143.34257 4.684356 4.169299 16.16578 0.61872692
26 18.43332   6 301.31431  93.29681 3.343842 3.348365 21.62762 0.30448631
27 33.68838   4  98.12160  92.36256 4.503552 2.945337 14.96812 0.82562297
28 15.31765   4 275.93167 186.40414 3.961852 2.300029 22.60077 0.35148137
29 15.47123   4 387.91134 199.13206 3.732575 3.475690 21.06416 0.12623573
30 16.13042   8 287.43900 254.10451 4.910432 4.416733 19.52371 0.32784742
            am     gear     carb
1  0.003154228 3.790295 1.679643
2  0.571746660 4.965635 2.818246
3  0.185958817 4.661132 4.447219
4  0.942008737 4.218050 3.578821
5  0.135614733 4.234345 3.028142
6  0.633803611 3.099441 6.390676
7  0.263808126 3.800847 3.231123
8  0.514187793 3.126996 3.193299
9  0.001116905 3.604196 2.017040
10 0.715936495 3.771470 4.609919
11 0.698929694 3.849766 6.056332
12 0.908932533 3.194769 4.382101
13 0.324881640 3.001688 3.833600
14 0.378812863 3.378080 3.897556
15 0.903949579 4.220470 4.506428
16 0.384795616 4.418010 2.809298
17 0.607487517 3.459813 3.749021
18 0.407628828 3.562617 3.258697
19 0.811296597 3.234241 1.470569
20 0.771178562 3.627193 1.057518
21 0.396942238 4.259524 2.382008
22 0.324891264 4.145648 2.635851
23 0.105533279 4.798974 1.924447
24 0.431860479 3.551224 4.109296
25 0.496736804 3.420262 4.269297
26 0.686542013 4.153740 7.168975
27 0.113407154 3.235030 6.725437
28 0.242189023 4.920147 7.810196
29 0.591206482 4.806454 5.723753
30 0.079130901 4.539919 4.633609
```


``` r
summary(mtcars)
```

``` output
      mpg             cyl             disp             hp       
 Min.   :10.40   Min.   :4.000   Min.   : 71.1   Min.   : 52.0  
 1st Qu.:15.43   1st Qu.:4.000   1st Qu.:120.8   1st Qu.: 96.5  
 Median :19.20   Median :6.000   Median :196.3   Median :123.0  
 Mean   :20.09   Mean   :6.188   Mean   :230.7   Mean   :146.7  
 3rd Qu.:22.80   3rd Qu.:8.000   3rd Qu.:326.0   3rd Qu.:180.0  
 Max.   :33.90   Max.   :8.000   Max.   :472.0   Max.   :335.0  
      drat             wt             qsec             vs        
 Min.   :2.760   Min.   :1.513   Min.   :14.50   Min.   :0.0000  
 1st Qu.:3.080   1st Qu.:2.581   1st Qu.:16.89   1st Qu.:0.0000  
 Median :3.695   Median :3.325   Median :17.71   Median :0.0000  
 Mean   :3.597   Mean   :3.217   Mean   :17.85   Mean   :0.4375  
 3rd Qu.:3.920   3rd Qu.:3.610   3rd Qu.:18.90   3rd Qu.:1.0000  
 Max.   :4.930   Max.   :5.424   Max.   :22.90   Max.   :1.0000  
       am              gear            carb      
 Min.   :0.0000   Min.   :3.000   Min.   :1.000  
 1st Qu.:0.0000   1st Qu.:3.000   1st Qu.:2.000  
 Median :0.0000   Median :4.000   Median :2.000  
 Mean   :0.4062   Mean   :3.688   Mean   :2.812  
 3rd Qu.:1.0000   3rd Qu.:4.000   3rd Qu.:4.000  
 Max.   :1.0000   Max.   :5.000   Max.   :8.000  
```

::::::::::::::::::::::::::::::::::::: keypoints 

- Avoid uploading your real data to the chat
- Use packages like FakeDataR for constructing fake data representing the structure of your data.

::::::::::::::::::::::::::::::::::::::::::::::::

