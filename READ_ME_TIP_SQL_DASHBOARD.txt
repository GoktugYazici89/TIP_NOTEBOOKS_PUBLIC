 SAMPLE OF MODELS: TLS230_APPLN_TECHN_FIELD, TLS201_APPLN, TLS207_PERS_APPLN,TLS206_PERSON, TLS901_TECHN_FIELD_IPC, REG701_APPLN, REG741_APPLN_STATUS, REG101_APPLN...
 OTHER MODELS CAN BE  USED, TOO.


How to use(Use version 1.5): 

1-Write name of the tables in "Models:" and select environment and "Initialize". To reset models, click 'Reset Models'.

2-Select one of the models you wrote as "Model 1" and one of the others as "Model 2".

3-Select the joining common column(EX: table1.app_id and table2.app_id => "app_id" is common column) in "join Col 1" and "join Col 2" and join type (inner-left-right-outer).

4-If you don't need any derived results; just select the columns you want to see (with shift or ctrl), skip steps 5-6 and jump to 7. If you need derived stats, you don't need to select any columns. To select columns for preventing duplicates, tick 'Distinct (selected columns)'

5-Select the column(s) you want to group by. It is mandatory to continue further aggregation. The derived stats will be grouped according to the column(s) you select here.

6-Use "Add Aggregation" to add the first column to aggregate. Then, select the column(s) and "Func" (sum-count-avg). You may add further columns with "Add Aggregation" to work on different columns and different types of aggregations.

7-"Run Query" first. Then, you can "Order By" any columns (table originated or derived from steps 5 & 6) "Ascending" or "Descending" order.

8-Select "Filter" method and "Operator" and then enter the "Value". If you don't filter anything select/let it remain at "--All--".

    8.1-For numbers, use Booleand operators ('--', '==', '!=', '>', '>=', '<', '<=').

    8.2-For spesific values (querying publication years of 2020 and 2025 but not between e.g), use 'in' with brackets ( '[]' ). Ex: [2020, 2025].

    8.3-For texts, use 'similar' (case INsensitive, checks similar texts)

9-Enter a value in "Limit" to put limitation of results you want to get or write "all" (case INsensitive) to pull all results.

10-To roll back, use "Reset Aggregations". It resets "Group by" and "Aggregations".



EXAMPLE USAGE

Models: TLS230_APPLN_TECHN_FIELD, TLS201_APPLN, TLS207_PERS_APPLN, TLS206_PERSON, TLS901_TECHN_FIELD_IPC, REG701_APPLN, REG741_APPLN_STATUS, REG101_APPLN 

Environment: PROD

Columns: 
    .distinct(TLS201_APPLN.appln_id, 
    TLS206_PERSON.person_name,
    TLS206_PERSON.person_address,
    TLS901_TECHN_FIELD_IPC.techn_field,
    TLS201_APPLN.appln_auth,
    REG701_APPLN.status,
    REG741_APPLN_STATUS.status_text      
)
    
Joins: 
.join(
    REG101_APPLN, REG101_APPLN.appln_id == TLS201_APPLN.appln_id
).join(
    REG701_APPLN, REG701_APPLN.id == REG101_APPLN.id
).join(
    REG741_APPLN_STATUS, REG741_APPLN_STATUS.status == REG701_APPLN.status
).join(
    TLS207_PERS_APPLN, TLS201_APPLN.appln_id == TLS207_PERS_APPLN.appln_id
).join(
    TLS206_PERSON, TLS207_PERS_APPLN.person_id == TLS206_PERSON.person_id
).join(
    TLS230_APPLN_TECHN_FIELD, TLS201_APPLN.appln_id == TLS230_APPLN_TECHN_FIELD.appln_id
).join(
    TLS901_TECHN_FIELD_IPC, TLS230_APPLN_TECHN_FIELD.techn_field_nr == TLS901_TECHN_FIELD_IPC.techn_field_nr
)

Filter:
.filter(
    TLS207_PERS_APPLN.applt_seq_nr != 0,  
    TLS207_PERS_APPLN.invt_seq_nr == 0
)

Expected result is the same with the result of query (res.csv) in the Geospatial Analysis SQL query, which has 76636 rows × 7 columns. The order of rows may differ but this is not a problem. Look at 'Example screenshot' to simulate the same example.

11-"Export to CSV" to save your results. It is saved as "patstat_output.csv" in your TIP folder where this code is located.