# Table Upload

To help reduce the number of nodes needed to provide answers to similar questions, you can also upload a table where all of the possible user inputs are given in one column and the corresponding output is given in a second. To do this, open the search panel and navigate to the "Tables" tab. Here you can upload a table in .csv format.

<img width="392" alt="Bildschirm­foto 2023-02-24 um 14 07 48" src="https://user-images.githubusercontent.com/6544636/221186304-7fed6da3-416f-4d45-88e8-993b0a62d83d.png">

These values can then be accessed with the template language, explained below.

# Template Language

Anything between `{{` `}}` will be interpreted as an expression and the result of that expression will be evaluated to the user
* `{{ VAR }}` -> will output the value of the variable `VAR`
* `{{ VAR + 5 }}` -> will output the value of `VAR` plus the number 5
* `{{ VAR == 5 }}` -> will output `True` if `VAR` is equal to 5 otherwise `False`

<img width="338" alt="Bildschirm­foto 2023-02-24 um 14 33 53" src="https://user-images.githubusercontent.com/6544636/221191460-46d3487a-c141-459c-a036-3cee5d529817.png">
<img width="533" alt="Bildschirm­foto 2023-02-24 um 14 34 22" src="https://user-images.githubusercontent.com/6544636/221191565-a476340b-111e-4ffb-b972-cc3dae37e7b6.png">

The syntax language supports the creation and evaluation of arbitrarily complex expressions, but does not support assignment. 

It is important to leave a space between the braces and the input


It is important to refer to variables with the same capitalisation they were defined with.

The template syntax also supports returning information from tables.
* `{{ TABLE_NAME.RETURN_COLUMN(LOOKUP_COLUMN=VAR) }}` -> returns the value of an entry from the column `RETURN_COLUMN` from the table `TABLE_NAME` at the row where the column `LOOKUP_COLUMN` has the value stored in `VAR`.
  * For example, if you have a table called "hotel_costs", with a column "country" and a column "cost" the following expression: `{{ hotel_costs.cost(country="Spain") }}` would return the cost associated with the given country "Spain".
* `{{ TABLE_NAME.COLUMN_NAME(VAR1=VAL1, VAR2=VAL2) }}` -> returns the value of `COLUMN_NAME` from the table `TABLE_NAME` at the row where the column `VAR1` has has the value stored in `VAL1` and the column `VAR2` has the value stored in `VAL2`
  * `{{ DAILY_COSTS.PER_DIAM(COUNTRY=USER_COUNTRY, CITY=USER_CITY) }}` -> Returns the Per diam from the table daily costs, for the country and city specified by the user (via the variables `USER_COUNTRY` and `USER_CITY`)

