The budget spreadsheet presents calculations of **total** and **average** for month-sheets and Tags. Both numbers are affected by the **financial year** (`yyyy`), the **initial month** (`mm`) and the current date.

Both calculations use values from all months past to the current month. The value of the current month is not accounted since it is an *ongoing* value.

Table used in examples:

Month | Value
------|------
January|2.00
February|3.00
March|5.00
April|7.00
May|11.00
June|13.00
July|17.00
August|19.00
September|23.00
Outubro|29.00
November|31.00
December|37.00

### Examples

`yyyy-mm`|Current date|Total|Average
-----|-----|-----|-----
2019-05|2019-03|0.00|0.00
2019-05|2019-05|0.00|0.00
2019-05|2019-06|11.00|11.00
2019-05|2019-08|41.00|13.67
2019-05|2020-02|180.00|22.50