---
title: 'traps-and-ethics'
teaching: 10
exercises: 2
---

:::::::::::::::::::::::::::::::::::::: questions 

- What are some common pitfalls in working with chatbots?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Explain some issues that are inherent in working with prediction machines
- Demonstrate how to generate realistic exampledata for providing context for the chatbot

::::::::::::::::::::::::::::::::::::::::::::::::


## Hallucinating functions

Part of the way LLMs functions is by finding patterns. And the more popular R-packages are popular in part
because of their systematic naming conventions for functions. Or - there is a pattern in their names.

Our favorite example is the `geom_` functions in `ggplot2` where all functions defining a specific type of plot
begin by `geom_`. A common pitfall for LLMs is that they have recognized this pattern, and are now suggesting
functions beginning with `geom_` that does not exist.

## Chosing correct arguments

LLMs have been trained on 20 years of examples. A consequence is that when arguments in functions changes name, the 
history of the now defunct argument name weighs more heavy than the new documentation. 

A similar problem can occur when the pattern `na.rm = TRUE` is recognized for a lot of R-functions (for handling missing values). And 
then suggested as the correct way of handling missing values for functions that do not use this pattern.

## DO NOT UPLOAD YOUR DATA TO THE CHAT!

This is a general rule. Of course it is safe and unproblematic to upload data to the chatbot in certain cases. But if there are any trace of
clinical data, personally identifiable data, or proprietary, commercially valuable, information in your dataset, do not upload it to the chatbot.

It is however tempting to give the chatbot some data. If we want to have it suggest ways of analysing data, it is useful to be able to provide
example data, with the correct types of data in the columns, and values that are representative for our actual data.

### How to get around that

One trick is to generate fake data - based on your real data. Fake data with the same structure and similar values, but anonymized.

An easy way to do that is to use the package `FakeDataR`. Other packages exist, but this one is nice.

The function `generate_fake_data` take an existing dataframe, and return a new dataframe, with similar structure and data that follow approximately
the same distribution as the original data.

This new fake dataframe can then safely be uploaded to the chatbot, and act as a basis for further analysis.

Make sure that categorical variables are actually stored in the original dataframe as categorical variables.

Note that it is recommended to provide the fake data to the chatbot as an `rds` file, which preserves datatypes. Otherwise categorical data might be misintepreted as numeric data. It is easy to save the data as such, using the `saveRDS` function:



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

`FakeDataR` provides other functions that can be useful. One is `generatge_llm_prompt` which provide an intial prompt describing the data to the chatbot:

``` r
generate_llm_prompt("test.rds", write_file = FALSE) 
```

``` output
[1] "Context:\n- The attached dataset is FAKE and privacy-safe. It mirrors the real data's structure (column types, factor levels, NA/blank rates, date/time classes) but contains no real values.\n\n\nWhat I want from you:\n1) Propose an analysis plan suitable for the real dataset that has the SAME structure.\n2) Provide reusable, parameterized R code (prefer tidyverse) for EDA, key summaries, and relevant models/tests.\n3) Do NOT draw conclusions from the FAKE values; they are placeholders.\n\nFiles:\n- Fake data: test.rds\n\n\nImportant constraints:\n- Treat column names/types and missingness patterns as true.\n- If factor labels look generic (e.g., 'Category A'), treat them as placeholders.\n\n"
```


## Hvad må man dele med en chatbot?

Never share personally identifiable data with the chatbot. You can of course tell it as much about yourself as you wish,
but the moment you share information about other people, you are breaking the rules.

This include clinical data, and be careful: Even with anonymized data, it is surprisingly easy to extract information that 
can be used to identify individuals.


:::: callout
In october 2006 Netflix launched the "Netflix Prize" where they offerede 1 million USD in a contest to improve its 
recommendation algorithm. They released a public datasat containing 100 million movie ratings from a little under 500.000
subscribers. Subscriber names were replaced with random custoomer IDs and rating dates were pertubed.

By matching ratings in the Netflix dataset with ratings on IMDB, researchers from University of Texas were able to 
identify two specific persons from a sample of 50 users, and make implications about their political stances.

:::: 

Also note that it is not, as a general rule, legal to share copyrighted material, like journal papers, with a chatbot.

If you are working with commercially sensitive data, you should also be careful. There have been reports, where 
information shared with a chatbot by one user, appears to have shown up for unrelated users.

## Hvad er forskellen på at få en chatbot til at give en resultatet frem for at give koden så man selv kører det?

Consider two situations. In one, you provide data to a chatbot and ask about the correlation between two variables.

The chatbot replies with the exact correlation. 

In the other situation the chatbot replies with code that take your data as input, and returns the correlation.

In the first example, you are not able to verify the result. Depending on the size of your dataset, and the architecture
of the chatbot, you may also have used up a significant portion of your daily allowance of tokens.

In the second you are able to read the code, convince yourself that it is correct - even though you may not have been able
to write it yourself, and run it. With a new dataset, or a larger dataset, you are now able to calculate the correlation 
without using tokens in your chatbot, and you have a verifiable way of doing it.

::::::::::::::::::::::::::::::::::::: keypoints 

- Avoid uploading your real data to the chat
- Use packages like FakeDataR for constructing fake data representing the structure of your data.

::::::::::::::::::::::::::::::::::::::::::::::::

