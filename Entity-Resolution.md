# Notes on checking entity resolution in the IRAIS files.

*Fixing repeated matches will probably help with repeated workerids. Just need to decide how to consolidate the info in the repeated matches.

## Processing

### Step 1: Unduplicate PIS x CNPJ x DOH within year. This is the fundamental unit of record moving forward.
### Step 2: Decide how to resolve multiple PIS x CNPJ within year.

## Tasks

* Duplicate records with the same PIS x CNPJ x DOH within the same year may have to do with occupation change?
* Check what changes when we have multiple observations on the same workerid X CNPJ across different DOH
* Question: Do promotions (occupation changes) typically entail a new contracts (hire date)?
* Build the following table:
  * restrict to contracts with 2 obs
  * restriction: first contract starts before current year. Second contract starts this year
  * For all such pairs, record occupation change and distance between end month of first contract and start month of second contract
  * Report crosstab of occ-change with date distance
  * Does observed number of occupation changes make sense?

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

## Eliminate short contract method
* getting rid of contracts that start and end within the same 2 month window eliminates many many repeated jobs.
* This appraoch
  * Does not eliminate repeats entirely
  * May create some artificial holes in work histories. However, the PIS in most of these must be bogus anyway (does not correspond to a single person working "normal" jobs
  *


### Need to decide how to record matches

I have some questions:

* Does occupation ever change within jobs defined by the same PIS x Firm x doh ?
* Does doh ever change within the same match without a corresponding change in occup or other job characteristics?
* Within year there are not usually too many repeat observations, so within year, not too much to do regarding entity resolution.
* Checking for number of repeated matches within year that have different doh

### Facts from data exploration

* If you look at contracts with repeat obs of same PCD,
  * there are very few instances
  * repeat obs seem to have to do with work in different occupations
  * Some records look like total duplicates, though we have not considered all possible fields.

* Contracts with lots of repeat obs of same PC but different DOH seem like
  * worker-initiated transfers
  * end of fixed-term contracts (or multiple fixed term contracts)
  * fixed term contracts layered on top of regular jobs?
  * Repeated hires and fires into the same job (termination without cause)
  * Perhaps these practices are concentrated into a few firms?
  * Basically, they just look like pretty complex situations. 
  * A lot of this seems to come from the Bank of Brazil [CHECKED THIS; IT'S not concentrated here. We just see BoB a lot because they are huge and CNPJ root is 00000000

* Contracts with 2 repeat obs of same PC but different DOH

* If you only look at contracts active on 12/31, 
  * only 300,000 duplicated pisXcnpj
  * this seems to be associated with employment in different occupations
  * Contracts repeated many many times appear to be associated with worker_linked_cei, or some other form of contracting
  * These generally look like they may be repeating payments on contracts to specific linked CEI. So this is the CNPJ accurately reporting payments on multiple contracts let over the full year.
  * The question is why is there a single PIS associated with all these contract payments?
  * Also, these don't *all* have worker_linked_CEI. 

## Brainstorm a data structure for job matches that is easy to manipulate

* Want a job match to nest
  * combination of plant x person (this is the usual definition in, eg, Woodcock)
  * within match, ability to record tenure
  * can track interruptions in the job spell
  * can identify occupation switches and track occ-specific experience
  * Other changes in contract status are recorded

* Need simple algorithms for defining the following events / concepts
  * Occupation transition across jobs
  * job change
  * multiple jobholding
  * longitudinally consistent definition of a "primary job"
  * 

* For AKM
  * Only need to follow workers across plants
  * Ideally can also attach them to occupation within each job spell

* Mainly, we just need a clear way to define an analysis at the job spell level

  