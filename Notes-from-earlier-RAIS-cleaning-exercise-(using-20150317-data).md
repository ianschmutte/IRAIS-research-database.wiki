# NOTES on RAIS data

Ian Schmutte

In the dominant job sample, there is some evidence of inconsistencies in age and other characteristics over the years that indicate workerids are not unique from year to year.

**Solution:** Define workers by combinations of workerid, date of birth, and gender. This strategy works because all three variables are recorded on the Carteira do Trabalho, so should be measured well.


## Input Data Issues
* For year 2002, the file RAISTOTAL.TXT does not include observations with cause of separation. It also does not include observations with plantsz (TAMANHO EMPREGO)=0. It remains to be determined whether this is because the data do not include contracts for separations in 2002, or if it does but the separations are not recorded.

## Data Preparation
We read the data into SAS from files provided by MTE. From these raw files, we prepare a stacked data set with a consistently-defined set of variables. As a general rule, the formatting of these variables remains the same from year to year, and therefore very little cleaning is required at this stage.

An exception is the variable “age”, which is not included with our data for the year 2007. In that year, we construct age using the date-of-birth variable, which is available in all years. (In fact, we get a more precise measure this way, and moving forward, use this version of the age variable for analysis).

As well, the coding for education changes slightly from year to year. However, the more disaggregated classification available in later years can be collapsed in a manner that Is directly comparable with the coding scheme used in earlier years. Our final classification uses five categories, and is consistently recorded across all years.

## Data Quality Issues with Worker Identifiers
The worker identifier, ‘workerid’, is sometimes repeated across workers with different reported characteristics. This poses a problem, because the characteristics are reported by the employer and are, as far as we are aware, not subject to any systematic quality checks or longitudinal edits. This raises the question of whether these observations really correspond to the same individuals.

Workers are required to submit documentation to their employer at the date of hire that should contain information on their date of birth and gender. Likewise, employers are required to track these fields, and we observe these variables in each year. We therefore use both as additional matching variable when linking records across years.

Focusing on date of birth, we observe that of 75158263 unique workerid, 71341166 (94.9 percent) always have the same reported date of birth. An additional 3602345 (4.8 percent) have exactly two reported dates of birth. The remaining 0.3 percent of workerids are associated with more than two years of birth.

Of the 5.8 percent with exactly two unique dates of birth, 75 percent of these birth dates differ by less than three months.

We uniquely identify workers using the following protocol:
* For workerids that are linked to exactly two dates of birth, 
  * if they are in the same year and month, we assume a miscoded day, and take the earlier of the two reports.
  * If they are in the same year and month or same year and day, and have same gender, we assume a miscoded date and take the earlier of the two reports
  * Otherwise, we assume the records correspond to distinct individuals
  * For workerids with more than two dates of birth, we assume they correspond to distinct individuals and assign a new worker identifier that combines the workerid and year of birth.

**NOTE** we also drop three workerids that do not have the correct length. These correspond to around 12,000 distinct birthdays that are very early in the 20th century.(e.g. in 1910s and 1920s). 


We construct a new workerid as the combination of workerid and the 8 digit dt_birth. Within worker, determine if all dob are really for the same person. I already know that for 94.8% of workerids there is only one DOB. For 4.7 there are only two DOB. Among this latter group, some of the distinct DOB appear to be mis-keyed months or days of birth. We correct these broken linkages using the methods described below. We also retain variables that flag observations where the workerid was ever associated with multiple DOB.
* get the workerid "count". Flag observations
* we see many cases where the same worker has two records in the same year with nearly identical dob. 
* In many such cases, the same dob 'pair' is repeated across several years. These mostly correspond to multiple jobs observed across several years. They appear to all be cases of mis-keyed month or day in the dob field. Gender is identical across observations here.
* In other cases, the dob are further apart, are not repeated over time
* we see other cases where dob changes for the same workerid, but across years. 

*Plan* For workers with only two observed dob: call the two workerid-dob pairs a "match" if they match on dob-year and
* match on dob-month and gender
* match on dob-day and gender
* if the pair is a "match", assign the modal observed dob across all observations for that workerid and declare dob_mismatch=1
* if the pair is not a "match", declare dob_mismatch=2.
* For workers with multiple observed dob (3 or more) there are too few to be bothered with sorting them out. We are going to call them different workers and declare dob_mismatch=3.

**NOTE** This procedure finds 1,526,006 workerids with dob that should be combined. It also finds 4,152,556 records associated with workerid-dob pairs where the dob are sufficiently distinct that they appear to belong to different people. Again, 1 percent of workerids are associated with 3 or more dob, and these are treated as distinct workers. 

## Data Quality Issues with Plant Identifiers
Plant identifiers in the raw RAIS data provided by MTE are a little strange. This seems to be associated with bad output formatting that removed leading zeros (as we have seen with other variables, including date of birth).
There are two types of identifier that can be reported. The CNPJ, which is a tax identifier for legally incorporated entities, and the CEI¸which is a tax identifier for sole-proprietorships. Both have the same structure: 
The CNPJ number consists of 14 digits, for example, 12.345.678./0001-96. These digits represent three distinct elements:

* The first eight digits refer to the company registration number assigned to the company by the tax authorities.
* The next four digits comprise the business place.
* The last two digits refer to the check digits, which the system uses to perform automatic checks when you create a customer or vendor master record, to ensure that no invalid numbers are stored in the system.
See here (<http://certificard.com.br/blog/siglas-saiba-o-significado/>) for details of CEI.

Here are some links to perl and python scripts that clean CNPJ and PIS/PASEP numbers with details on how to use the checksum to validate.
* <http://search.cpan.org/~ferreira/Business-BR-Ids-0.0022/lib/Business/BR/CNPJ.pm>
* <https://github.com/poliquin/brazilnum>

A lot of information on each establishment can be obtained by inputting the valid CNPJ number through the Finance Ministry’s web form: http://www.receita.fazenda.gov.br/PessoaJuridica/CNPJ/cnpjreva/Cnpjreva_Solicitacao.asp

## Data Preparation: Record-level cleaning
After stacking RAIS data for years 2003—2010, we carry out some minor cleaning and within-record data quality edits. Specifically, several fields are missing leading zeros, including plantid (CNPJ number), date of birth, date of hire, and we fix these. Later, we validate the corrected CNPJ numbers using their check digit following the method outlined in (xxx). In a couple of years, we carry information on firm type across from a “label” variable. Finally, and most crucially, we calculate age and tenure from the reported date of birth and date of hire variables. Age is not reported in the source data in 2003 and tenure is not reported in 2007, but the relevant date variables are available in all years. We verify that our calculation of age is exactly the same as the value in the age field when date of birth is recorded correctly. For tenure, we lack information on the exact day of separation, but still match the reported tenure value when it is available to within one or two weeks. Lastly, because the number of education categories changes over the years, becoming more disaggregated over time, we collapse education into six categories that are consistently coded. In summary, only a small amount of editing is required to obtain data that are consistent and complete within-record.

## Identifying Matches
An individual job should be uniquely identified by the combination of workerid, plantid, and date of hire. We expect to see one record per year for a given combination of these three variables. **This appears, indeed, to be the case.** 

We first define matchid as the concatenation workerid, plantid, and date of hire. Of 196 million unique matchids, 

* 99.79 percent appear at most once in any given year. 
* 410,000 matchids are duplicated within year. 
* Reassuringly, when we look across years, 99.99 percent of all matchids are observed 8 times or fewer across the 8 year panel.

### Disambiguating Matches
We have to decide how to deal with the repeated observations on the 410,000 ambiguous matchids, some of which are observed as many as 115 times in a single year. Our protocol for valid matchids is to:
* If workerid=00000000000 then reassign workerid = “ZZZ”||dt_birth
* Take the record with the highest observed earnings level
* Impose a consistency edit on admission and separation indicators.
* If the year is the year from date of hire, then take any non-zero admission indicator
* If the year is after the recorded date of hire, then set admission indicator = 0
* If the year is the last observed year, and not 2010, then take any non-zero separation indicator and associated month of separation
* If the year is before the recorded date of hire, then set a flag
* The preserved record should have the “best” separation, admission indicators along with the maximum reported average monthly wage and maximum December wage. All other match characteristics (occupation, work hours, contract type, dob) are taken from the max wage observation.

For invalid workerids (‘00000000000’), we retain all available matches so they can be included in plant-level and economy-level summaries of the data. We will not use invalid workerids in our analysis of individual work histories.
We note this procedure is somewhat ad hoc. Our only rationale is the absence of credible information on the source of duplicate records, and their small number. An alternative would be to sum earnings across duplicate records, but our review of the data suggests that would result in excessively high reported wages relative to the rest of the work history.

## Consistency of Plant-Level Information

We expect two variables to be constant for a given plant in a particular year: industry and municipality. Of 23 million plant-years, all but 5000 are such that a single industry is reported for all observations in that plant, in that year. Likewise, all but 6000 have a single municipality reported for all observations in that plant in that year. On the basis of these observations, we assign each plant-year the modal industry and municipality across all observed matches.
Across years, most plants maintain the same industry and municipality, but there is a non-trivial amount of time-series variation. Among all plants, approximately 20 percent change industry at least once across the 8 years. Looking at the two-digit industry, this number falls to 10 percent. When we restrict the sample to plants with more observed employment, the number that share that change industry at least once actually increases. 

The share that change municipality is much better behaved. Less than 4 percent ever change municipality, and fewer than 0.25 percent change state. All these figures are approximately the same when the data are weighted by average employment across years, suggesting that the propensity of a plant to change industry is not systematically associated with its average employment. 

To deal with these issues, we measure the modal industry and modal municipality as a non-varying plant-specific characteristic. We also measure the industry of the plant for each year. This leaves us some flexibility in deciding how to handle industry. Our preference is to treat industry as a fixed characteristic of the plant, but it is not a priori clear that changes in industry coding do not reflect changes in the type of business being conducted.
We can also flag plants that ever change industry.

We also observe that some plants come in and out of the sample, but this is concentrated among small plants. That is, the observability of plants is consistent with true entry and exit dynamics for small employers.

Processing
1. 04_01_build_match_files.sas
    1. INPUTS: FASTWRK.RAIS_STACK
    2. OUTPUT: RAIS.MCF RAIS.MHF; INTERWRK.PHF_Raw
2. Description
    1. Assign matchid = PIS+CNPJ+dt_hire or PIS+CEI+dt_hire
    2. Within matchid get modal values for
        1. dt_birth
        2. race
        3. sex
        4. age
        5. educ
        6. occup?
    3. Find first observed and last observed year. In those years, find the admission type, cause of separation and month of separation (if they all exist). Create flags to indicate missing values on any of these variables.
    4. Construct variables to indicate left and right censoring
    5. Construct eightyear_obs_pattern to measure pattern of observed positive earnings
    6. Within year, record the highest observed earnings, December earnings, and contracted hours. 
    7. Output matchid year workhours and earnings variables to the MHF; plantid year industry muni plantsz legal_form plant_type type_adm tenure and cause_sep to PHF_Raw
    8.	within matchid output matchid dt_birth race sex age occup educ to MCF
	
2. Construct plant history file (PHF) and plant characteristics file (PCF) from PHF_Raw
    1. Within plantid-year, get modal values for industry and municipality. Output one record per plantid-year. Also construct indicators for whether there are were any ongoing matches at the start of the year, and whether there were any ongoing matches at the end of the year. This is the PHF
    2. From PHF, within each plantid, get modal values for industry and municipality. Also construct a tenyear_plant_window that records whether the plant has employment in each of the 10 relevant years. Output as the PCF
3. Construct worker characteristics file (WCF) from the MCF
    1. Get unique workerid dt_birth combinations
    2. Unduplicate workerid dt_birth pairs that share common workerid as follows
        1. Assume obs with same birth year and month are miskeyed
        2. Obs with same birth year and day and sex are miskeyed
        3. Obs with different year are distinct
    3. Generate unique key workerid_aug
    4. Construct indicator for number of workerid dt_birth pairs assigned to each workerid_aug key. Should always be 1 or 2.
    5. Construct indicator for number of records associated with the workerid in the workerid_aug. This number may be very large.


After cleaning
Some issues remain. First, we have workerids associated with a large number of unique matches in a specific year. 99.5 percent of workerids have at most 3 unique matches. However, there are some workerids for which we observe, say 70 or 90 matches in a given year (max of 118). This appears to arise from workers exiting and being reemployed in the same plant repeatedly over the year, perhaps for the purpose of accessing money from the social security account.
Start and end dates appear to be properly recorded in these (and most other) matches.  As such, it appears to be sufficient to eliminate matches with extremely short tenure in cases of concern. For our analysis, short duration jobs are not of interest anyway.

Somewhat relatedly, we check to see whether the variables that record whether a job started or ended in the current year, and if so, document the nature of the transition, are consistent with match observability. It appears that for roughly 9 percent of matches, the last year the match is observed it is not flagged as a separation. For 6 percent of matches, the first year it is observed, it is not flagged as an admission. The probability of this case is constant from year to year, 
