# Notes on checking entity resolution in the IRAIS files.

*Fixing repeated matches will probably help with repeated workerids. Just need to decide how to consolidate the info in the repeated matches.*

## Worker resolution

The data include several different direct worker identifiers. These are the PIS/PASEP, the CPF, and the worker name.
*Remarkably* the PIS codes are **always** valid when checked using a check-digit algorithm. CPF codes are missing, with a missing rate that declines from a maximum of around 5 percent in 2003 to almost 0 by 2017.

When PIS is repeated, we tend to see:

* The CPF code, name, date of birth, and other traits are largely the same
* There is a change in CNPJ, or same CNPJ with different month_of_sep

Hence, it is not unreasonable to conclude that most duplicated PIS codes reflect multiple job holding during the year.

The simplest solution is to choose a threshold number of jobs per year that seems "reasonable" and eliminate all observations associated with workerids with `too many' jobs in a given year.




## Match Resolution

Within year, roughly 99.8 percent of records are unique on PIS X PLANTID X DOH. Of the remainder, the key features that vary across records appear to be: earn_avg_mon and WORKER_LINKED_CEI. Hence, there is some reasonable evidence that these repeats are associated with the linked CEI contracts. Unfortunately, I don't really know exactly how these work.

  