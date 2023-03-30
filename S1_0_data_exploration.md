# Data Cleaning and Quality Control

## Load required libraries


```r 
knitr::opts_chunk$set(echo = TRUE)

library(lubridate)
library(dplyr)
library(sf)
library(ggplot2)
``` 

## Explore the statistics from EFLALO to get fleet statistics and characterisation

```{r explore eflalo, include=FALSE}

# Explore vessels nationality in the EFLALO records 
  
eflalo%>%distinct(VE_COU)
eflalo%>%distinct(VE_FA)
eflalo%>%distinct(FT_DCOU)

```