# CountPrevalence

## Context

CountPrevalence is meant to be used in studies where point and/or period prevalence of one or more conditions, or prevalence of use of a medicinal product, need to be computed in multiple points or spans of times (years, or months, ...), possibly across strata of categorical variables such as age band and/or sex. 

## Purpose
CountPrevalence takes as input a dataset where a cohort of persons (or other units of observations, UoO) is recorded with covariates. Covariates may be time-dependent, and in this case multiple records per UoO are included, each with disjoint observation windows. The function associates to each point or period of time in study the number of UoOs observed (denominator) and the number of prevalent UoOs (numerator), possibly across the strata of the covariates. Point and period prevalence are intended to refer to a condition, which may either be chronic or have a start and end date; prevalence of use is the proportion of the population who uses a medicinal product during a span of time, and this may refer either to the date when the use starts, or to the whole duration of use of the product.

## Input

- Structure of input data: 
  - a “cohort” dataset with
    - a UoO identifier
    - a key (optional): if the linkage between cohort and consitions dataset is not via the UiO
    - start and end date of validity of the information of each record
    - birth date of the person (optional); if multiple record for the same person are available, this date should be the same across all records of the person
    - a list of (possibly time-dependent) variables (optional)
  - a “conditions” dataset with possibly many records per person
    - the UoO identifier
    - a variable date
    - possibly, a variable 'end date'
    - a variable containing name of the condition

<i>Note that in the “cohort” dataset, there may be multiple observations per UoO, but the time intervals cannot overlap; whenever a time-dependent variable changes value, this is recorded in a separate record. On the contrary, in the “conditions” dataset, time intervals for the same condition may overlap (this may often be the case when the condition is use of a medicine)</i>

- **Main parameters**
  - **parameters describing design**: 
    - **Type_prevalence (str: 'point'/'period'/'of use')**: if 'point': the function computes point prevalence, that is, the condition must have started before the date of interest (and, in case there is an end date, the event must not have ended yet); if 'period: the function computes period prevalence, that is, the condition must overlap the period of interest: the condition must have started before the end of the period of interest (and, in case there is an end date, the condition must not have ended yet at the start of the period of interest); if 'of use': the function computes prevalence of use, that is, the condition is medicine use and must have been recorded at any time during the period of interest, or, if there is an end date, it may have ended during the period of interest;
  - **parameters describing time if Type_prevalence == "point"**, one and only one of the following options must be specified: 
    - **Points_in_time (list of dates, optional)**: this is a list of dates, or a list of date variables in the -Dataset_events- dataset; example: Points_in_time = c(study_entry_date, date_first_hospitalisation) 
    - **Increment (year/month/week/day, optional)**: this specifies that point prevalence must be calculated, respectively, every year, every month, every week, every day from Start_study_time to End_study_time; by default, the prevalence is computed on the first day of the period
  - **parameters describing time if Type_prevalence == "period"** or **Type_prevalence == "of use"**, one and only one of the following options must be specified: 
    - **Periods_of_time (list of pairs of dates, optional)**: this is a list of pairs of dates, or a list of pairs date variables in the -Dataset_events- dataset; example: Periods_of_time = list(list(start_first_trimester,end_first_trimester),list(start_second_trimester,end_second_trimester),list(start_third_trimester,end_third_trimester))
    - **Increment_period (year/month/week/day, optional)**: this specifies that period prevalence must be computed, respectively, every calendar year, every calendar month, every calendar week, every day from Start_study_time to End_study_time;
  - **parameters describing datasets**: 
    - **Dataset_conditions (str)**: name of the data.table dataset containing conditions or treatment episodes: it must be in memory
    - **Dataset_cohort (str)**: name of the data.table dataset containing the cohort: it must be in memory
  - **parameters describing variables**: 
    - **UoO_id (str)**: name of the variable containing the identifier of the UoO in the cohort datasets
    - **key (str)**: name of the variable containing the linkage variable between the two datasets; if this is missing, it is intended that it coincided with UoO_id;
    - **Start_date (date)**:  variable name of the Dataset_cohort containing the date when the information recorded in record starts to be valid (in particular the first value of the UoO is the date of cohort entry of thet UoO)
    - **End_date (date)**:  variable name of the Dataset_cohort containing the date when the information recorded in the record ends to be valid; if this is missing, end_study_time is assumed to be the end of the record; end_record must be a date occurring after start_date; the same person cannot have overlapping intervals  start_date- end_date (in particular the last value of the UoO is the date of cohort exit of thet UoO);
    - **Birth_date (date)**: (optional) variable name containing the birth date of the person in Dataset_cohort; if this is specified, the option Age_bands is required
    - **Strata (list of strings)**: (optional) list of names of variables of Dataset_cohort, each associated to a categorical variable; 
    - **Name_condition (string)**: name of the variable of Dataset_events containing  the labels of the conditions to be observed (listed in the parameter -Conditions- below) 
    - **Date_condition (date)**: name of the variable of Dataset_events containing  the date of the events to be observed
    - **Date_end_condition (str, optional)**: date of end of the condition, or of duration of a drug exposure;
  - **Other parameters**: 
    - **Conditions (list of strings)**: list of label names, each associated to a condition whose prevalence must be calculated (they must be values of the variable -Name_condition-); 
    - **Start_study_time (date, format string yyyymmdd)**: date when the study starts (it is a fixed parameter); 
    - **End_study_time (date, format string yyyymmdd)**: date when the study ends for the unit of observation (it is a fixed parameter);
    - **Age_bands (list of integers)**: (optional, but required if birth_date is specified) list of integers representing the left limit of age bands: eg c(0,20,40,80) means 0-19, 20-29,40-79,80+ (the last is missing if include_remaning_ages=FALSE)
    - **Unit_of_age (list of strings ’days’, ‘months’ ,’years’)**: (optional) list of as many strings as the agebands list. It specifies whether the corresponding ageband is expressed in days, months, or years. If this parameter is not specified, ‘years’ is assumed for all agebands
    - **include_remaning_ages (bool)**: (optional) default TRUE: if TRUE, an additional ageband is created, containing all ages after the last one 
    - **Aggregate (bool)**: (optional) default FALSE: if TRUE, the prevalence of all events are aggregated per timeframe and, if specified, by Age_bands and/or Strata
    - **drop_not_in_population (bool)**: (optional) default FALSE: to be used only if Aggregate == FALSE: if drop_not_in_population  == TRUE, records are removed from the output if the UoO is not in the population, (i.e, if in_population == 0)

##	Action
- Remove records of dataset that don’t overlap the window between Start_study_time and End_study_time
- Compute statistics of censored persons which have spells ending before the end of the period or the point prevalence date.
- Check all the assumptions are correct, otherwise throw an error
- Associate to each person their ageband in all the observations, if there are multiple agebands create as many records as are the agebands, with start corresponding to the birthdays and end dates to the day before, of each record.
- ...

##	Structure of output
- If aggregate is FALSE:
  - UiO identifier (same name as in the input)
  - key identifier (same name as in the input)
  - timeframe: 
    - if the timeframe was a list of dates/periods, this variable contains the date/periods as listed in the input (if they are variables, this is the variable name)
    - if timeframe was ‘yearly’, this contains the list of calendar years from start_study_time to end_study_time; 
    - if timeframe was ‘monthly’, this contains the list of calendar months from start_study_time to end_study_time; 
    - if timeframe was ‘weekly’, this contains the list of calendar weeks from start_study_time to end_study_time; 
    - if timeframe was ‘daily’, this contains the list of days from start_study_time to end_study_time
  - strata (if specified): contains the values of the strata observed by the person in the timeframes
  - ageband (if specified): contains the values of the agebands observed by the person in the timeframes
  - in_population: contains a binary variable of the record: 1 if the record is in the denominator of the prevalence, and 0 otherwise
  - for each condition, a binary variable prev__condition_, containing 1 if the person was prevalent during that timeframe

- If aggregate is TRUE:
  - The same as before, but the in_population and prev_ variables are aggregated per timeframe and, if specified, per ageband and/or strata

## Example 1: yearly point prevalence

In this example, a 4 people enter and exit a dynamic cohort, and their diagnoses of diagnosis of hypertension and cardiovascular disease are observed. We want to compute the prevalence of the two conditions on the 1st January of each study year, the stdy period goes from 1st January of 2019 to 31st December 2022. The example is available as a program [here](https://github.com/IMI-ConcePTION/CountPrevalence/tree/main/examples/example_01).

- Input: **cohort**

```
person_id,entry_date,exit_date
P00000001,2005-07-05,2021-01-25
P00000002,2018-05-02,2022-12-31
P00000003,1999-11-01,2019-11-03
```

- Input: **conditions**
```
person_id,cond_date,cond_name
P00000001,2020-05-03,hypertension
P00000003,2009-05-13,hypertension
P00000003,2015-10-25,hypertension
P00000003,2018-03-17,cardiovascular diseaese
```

- Command

```
prevalent_individual = CountPrevalence(Dataset_cohort = cohort,
                                       Dataset_events = conditions,
                                       UoO_id = c("person_id"),
                                       Type_prevalence = "point",
                                       Increment_period = "year",
                                       Start_study_time = "20190101",
                                       End_study_time = "20221231",
                                       Start_date = "entry_date",
                                       End_date = "exit_date",
                                       Name_condition = "cond_name",
                                       Date_condition = "cond_date",
                                       Conditions = c("hypertension","cardiovascular disease"),
                                       Aggregate = FALSE
                                       )

```

- The individual-level output is as follows. Note that: 
    - P00000001 exits the cohort before 2022 starts, so they are not in the population in the last year, and as a consequence also their prevalence of hypertension is 0 (even though they had started being prevalent for this condition in 2021). 
    - P00000002 is in the population during all the 4 years but has no diagnosis, so their prevalence variables are always 0
    - P00000003 is in the population during the first 3 years, has multiple diagnoses of hypertension before that date so is prevalent for hypertension throughout that period, and on the third year is also prevalent for cardiovascular disease. Before 1st January 2022 P00000003 exits the cohort therefore all the variables for that point in time are 0.

```
person_id,entry_date,exit_date,timeframe,in_population,prev_hyprtension,prev_cardiovasculardisease
P00000001,2005-07-05,2021-01-25,20190101,1,0,0
P00000001,2005-07-05,2021-01-25,20200101,1,0,0
P00000001,2005-07-05,2021-01-25,20210101,1,1,0
P00000001,2005-07-05,2021-01-25,20220101,0,0,0
P00000002,2018-05-02,2022-12-31,20190101,1,0,0
P00000002,2018-05-02,2022-12-31,20200101,1,0,0
P00000002,2018-05-02,2022-12-31,20210101,1,0,0
P00000002,2018-05-02,2022-12-31,20220101,1,0,0
P00000003,1999-11-01,2019-11-03,20190101,1,1,1
P00000003,1999-11-01,2019-11-03,20200101,0,0,0
P00000003,1999-11-01,2019-11-03,20210101,0,0,0
P00000003,1999-11-01,2019-11-03,20220101,0,0,0


```

## Example 2: prevalence of use during pregnancy trimesters

In this example, 5 pregnancies are recorded with start and end of pregnancy and of each pregnancy trimester. The second pregnancy PREG_02, ends during the second trimester. Two pregnancies, PREG_04 and PREG_05, are associated with the same person, P00000004. A categorical variable (region of residence at start of pregnancy) is recorded as well. A list of medicine dispensings is recorded in another file, associated with the same personal identifier. Each pregnancy is observed only from start to end, and prevalence of use of three medicines (antiepileptics, antidepressants, and antiasthma) are observed during each trimester. This example is available as a program [here](https://github.com/IMI-ConcePTION/CountPrevalence/tree/main/examples/example_02).

- Input: **cohort**

```
preg_id,person_id,preg_start,tri1_end,tri2_start,tri2_end,tri3_start,tri3_end,preg_end,region_at_pregnancy_start
PREG_01,P00000001,2018-12-02,2019-03-01,2019-03-02,2019-06-06,2019-06-07,2019-08-31,2019-08-31,A
PREG_02,P00000002,2018-10-30,2019-01-27,2019-01-28,2019-01-31,,,2019-01-31,A          
PREG_03,P00000003,2016-08-18,2016-11-15,2016-11-16,2017-02-20,2017-02-21,2017-04-26,2017-04-26,B
PREG_04,P00000004,2016-10-29,2017-01-26,2017-01-27,2017-05-03,2017-05-04,2017-08-11,2017-08-11,B
PREG_05,P00000004,2018-06-08,2018-09-05,2018-09-06,2018-12-11,2018-12-12,2019-02-21,2019-02-21,B
```

- Input: **medicines**
```
person_id,date_dispensing,type_of_medicine
P00000001,2015-11-01,antiepileptic
P00000001,2018-12-18,antiepileptic
P00000001,2018-12-29,antidepressant
P00000001,2019-03-24,antiepileptic
P00000001,2019-06-09,antiepileptic
P00000002,2019-03-13,antidepressant
P00000004,2019-01-23,antiasthma
P00000004,2019-01-25,analgesic
```
- Command

```
prevalent_individual = CountPrevalence(Dataset_cohort = cohort,
                                       Dataset_events = medicines,
                                       UoO_id = c("preg_id"),
                                       key = c("person_id"),
                                       Type_prevalence = "of use",
                                       Periods_of_time = Periods_of_time = list(
                                                                                list("preg_start","tri1_end"),
                                                                                list("tri2_start","tri2_end"),
                                                                                list("tri3_start","tri3_end")
                                                                                ),
                                       Start_date = "preg_start",
                                       End_date = "preg_end",
                                       Start_study_time = "20100101",
                                       End_study_time = "20211231",
                                       Name_condition = "type_of_medicine",
                                       Date_condition = "date_dispensing",
                                       Conditions = c("antiepileptic","antidepressant","antiasthma"),
                                       strata = c("region_at_pregnancy_start"),
                                       Aggregate = FALSE
                                       )
```

- The individual-level output is as follows. Note that 
   - P000001 was dispensed both with antiepileptic and antidepressant medications during the first trimester, and antiepileptic during the second and third
   - P000002 has no non-zero prevalence of use variable, because her dispensing fo antidepressant took place after the end of her pregnancy
   - one of the medications of P000004is an analgesic that is not among the studies drugs, so the record is ignored 
```
preg_id,person_id,preg_start,preg_end,timeframe,region,in_population,prev_use_antiepileptic,prev_use_antidepressant,prev_use_antiasthma,region_at_pregnancy_start
PREG_01,P00000001,2018-12-02,2019-08-31,preg_start-tri1_end,1,1,1,0,A
PREG_01,P00000001,2018-12-02,2019-08-31,tri1_start-tri2_end,1,1,0,0,A
PREG_01,P00000001,2018-12-02,2019-08-31,tri2_start-tri3_end,1,1,0,0,A
PREG_02,P00000002,2018-10-30,2019-01-31,preg_start-tri1_end,1,0,0,0,A          
PREG_02,P00000002,2018-10-30,2019-01-31,tri2_start-tri2_end,1,0,0,0,A          
PREG_03,P00000003,2016-08-18,2017-04-26,preg_start-tri1_end,1,0,0,0,B
PREG_03,P00000003,2016-08-18,2017-04-26,tri2_start-tri2_end,1,0,0,0,B
PREG_03,P00000003,2016-08-18,2017-04-26,tri3_start-tri3_end,1,0,0,0,B
PREG_04,P00000004,2016-10-29,2017-08-11,preg_start-tri1_end,1,0,0,0,B
PREG_04,P00000004,2016-10-29,2017-08-11,tri2_start-tri2_end,1,0,0,0,B
PREG_04,P00000004,2016-10-29,2017-08-11,tri3_start-tri3_end,1,0,0,0,B
PREG_05,P00000004,2018-06-08,2019-02-21,preg_start-tri1_end,1,0,0,0,B
PREG_05,P00000004,2018-06-08,2019-02-21,tri2_start-tri2_end,1,0,0,0,B
PREG_05,P00000004,2018-06-08,2019-02-21,tri3_start-tri3_end,1,0,0,1,B
```                                                        

## Example 3: period prevalence

In this example, one person born at the beginning of 1978 enters a cohort end of 2008 and exits in early 2016. In early 2011 P000001 is recorded with a diagnosis of multiple sclerosis. The yearly period prevalence of the condition must be computed between 2005 and 2019, stratified per 5-years agebands. This example is available as a program [here](https://github.com/IMI-ConcePTION/CountPrevalence/tree/main/examples/example_03).

- Input: **cohort**

```
person_id,entry_date,exit_date,birth_date
P000001,2008-11-30,2016-06-30,1978-02-01
```

- Input: **conditions**

```
person_id,cond_date,cond_name
P00000001,2011-01-22,multiple sclerosis
```

- Command

```
prevalent_individual = CountPrevalence(Dataset_cohort = cohort,
                                       Dataset_events = conditions,
                                       UoO_id = c("person_id"),
                                       Type_prevalence = "period",
                                       Increment_period = "year",
                                       Start_study_time = "20050101",
                                       End_study_time = "20191231",
                                       Start_date = "entry_date",
                                       End_date = "exit_date",
                                       Birth_date = "birth_date",
                                       Age_bands = c(15, 20, 25, 30, 35, 40, 45),
                                       include_remaning_ages = FALSE,
                                       Name_condition = "cond_name",
                                       Date_condition = "cond_date",
                                       Conditions = c("multiple sclerosis"),
                                       Aggregate = FALSE
                                       )

```
- The individual-level output is as follows. Note that 
   - P000001 contributes to the period 20180101-2011231, even though they participated in the cohort just for few days in the period
   - P000001 contributes to the period 20130101-2013231 twice, once in the age band 20-24 and once in the age band 25-29
   - P000001 is prevalent starting from the period 20110101-20111231, even though during hat specific period they were free from the diagnosis for a while 
 
```
person_id,entry_date,exit_date,timeframe,ageband,in_population,prev_period_multiplesclerosis
P000001,2008-11-30,2016-06-30,20080101-20081231,20-24,1,0
P000001,2008-11-30,2016-06-30,20090101-20091231,20-24,1,0
P000001,2008-11-30,2016-06-30,20100101-20101231,20-24,1,0
P000001,2008-11-30,2016-06-30,20110101-20111231,20-24,1,1
P000001,2008-11-30,2016-06-30,20120101-20121231,20-24,1,1
P000001,2008-11-30,2016-06-30,20130101-20131231,20-24,1,1
P000001,2008-11-30,2016-06-30,20130101-20131231,25-29,1,1
P000001,2008-11-30,2016-06-30,20140101-20141231,25-29,1,1
P000001,2008-11-30,2016-06-30,20150101-20151231,25-29,1,1
P000001,2008-11-30,2016-06-30,20160101-20161231,25-29,1,1
```

## Other examples

See other examples in the code tab at [this link](https://github.com/IMI-ConcePTION/CountPrevalence/tree/main/examples/). To execute the examples, run the to_run.R script in each subfolder
