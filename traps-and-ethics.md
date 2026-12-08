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
        mpg cyl      disp        hp     drat       wt     qsec          vs
1  18.73781   8 318.96209 286.23736 3.962744 3.508776 19.49748 0.053318657
2  26.51394   6 185.85969 115.69612 3.188529 5.317203 17.69226 0.754769574
3  23.51959   4 350.96259 110.46922 4.262996 5.082709 21.45150 0.303820392
4  20.73942   8 421.70403 177.80175 3.714364 4.692252 15.73139 0.530955797
5  12.96808   6 374.98107 184.66391 2.869393 4.658780 17.68758 0.106789243
6  33.02980   8 103.05753  58.37680 3.505882 4.377963 16.09780 0.987055754
7  17.91418   8 447.68244 216.33123 4.097283 4.946069 19.38217 0.811881231
8  22.06955   4 377.20623 250.52898 4.169183 2.484064 17.85708 0.522945362
9  28.41408   8 339.61613  80.50487 4.155637 3.432169 20.75256 0.386836372
10 12.13820   4 197.86140  59.46898 3.749794 4.997923 19.18505 0.883726890
11 30.51131   8 357.53948 198.39881 3.912199 4.733374 21.45867 0.115447820
12 26.00810   8 203.13321 281.99805 3.476502 3.443454 19.72272 0.569444566
13 22.59284   8 124.06690 185.68590 3.965655 3.825606 14.51371 0.930876588
14 12.47641   8 153.04244 197.25794 3.788065 4.767259 16.88310 0.587860907
15 12.13681   8 439.02278  85.75719 4.627131 5.405683 22.39130 0.482938444
16 23.74656   8 297.65107 157.19022 3.279641 2.192973 15.12683 0.005344474
17 11.09941   8 254.84316 231.79360 3.170318 2.282152 19.42909 0.118773893
18 31.95863   4  90.57415 137.79398 4.297919 2.940829 21.57314 0.423652412
19 28.00439   4 238.60338 299.61180 3.440311 2.766923 16.37544 0.197557957
20 13.39826   8 383.67359 238.39669 2.888676 2.820361 15.40709 0.618071332
21 16.22102   8 241.10070 246.96584 3.088239 4.623598 20.63853 0.081980458
22 25.39905   6 436.96930 147.06957 3.055337 5.172190 16.03629 0.450827741
23 21.08205   4 389.61145 130.14091 3.979199 3.298353 22.79958 0.193982742
24 21.44922   4 222.71427  88.39554 3.427843 2.680702 17.34103 0.837884808
25 31.49090   6 139.92591 163.79999 3.829018 5.368130 22.19259 0.491856204
26 12.17995   8 185.47746 332.66607 3.850055 3.693890 18.82362 0.080002649
27 25.34919   6 228.60879  84.74704 4.093703 3.768843 22.04547 0.677687109
28 15.62058   4 465.22716 121.44144 2.968561 3.306185 19.52142 0.558216533
29 27.52086   8 385.35787 322.29358 4.286246 3.440053 21.15276 0.522607815
30 24.47905   8  88.40440 296.47638 3.450112 2.274763 21.24561 0.475879062
           am     gear     carb
1  0.47272835 4.786073 3.653575
2  0.37402464 3.912609 3.436391
3  0.54210723 4.610269 2.804757
4  0.15609726 4.857558 2.057917
5  0.17772659 3.283460 2.428132
6  0.08426098 3.295010 4.820039
7  0.55876639 3.865690 4.259750
8  0.44039921 3.563610 1.319573
9  0.98947780 4.652280 1.840447
10 0.20147058 4.731547 7.331908
11 0.76013893 4.081869 5.050069
12 0.22438726 3.791210 5.054346
13 0.48151869 3.612815 6.212410
14 0.84637776 4.536188 6.562618
15 0.48302693 4.825305 6.852633
16 0.75543589 3.670403 2.452947
17 0.66681476 3.199456 5.658555
18 0.94987798 3.084824 1.099423
19 0.58353228 4.622447 3.703160
20 0.92744713 3.529008 7.725488
21 0.40162309 4.443837 2.546119
22 0.44221497 3.765919 5.589876
23 0.26518418 4.713012 4.170889
24 0.16931754 3.912271 1.686708
25 0.14107510 4.299025 6.241005
26 0.58946948 3.953967 4.282374
27 0.67702767 3.235601 4.072381
28 0.48203286 3.327335 7.365647
29 0.94798617 3.734928 3.853495
30 0.37908955 4.996586 5.447768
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

