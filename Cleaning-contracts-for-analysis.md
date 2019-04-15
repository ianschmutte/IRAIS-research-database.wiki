For most labor market applications, it is helpful to alter the raw data so there is one PIS-CNPJ match per year.

## The procedure (15 April 2019)

1. Purge all CEI-linked contracts
2. Find duplicated PISxCNPJ records within year
3. Among duplicates, select the record with the greatest implied earnings (monthly earnings * number of months).
4. Attach variables that indicate whether there were records showing the PISxCNPJ combination was alive at the start of the year and at the end of the year.