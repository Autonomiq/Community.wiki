Back to [[Excel functions]] | [[AIQ Commands]] | [[Home]]

---

Note: **Draft content**, work in progress, not yet reviewed or verified.

---

## Examples

| Test Steps  | Test Data |
| -  | - |
| open website | https://www.google.com/search?q=usa+time |
| _xl{EOMONTH(TODAY(),0) } as var_date_slno | |
| enter text | ${var_date_slno} |
| _xl{TEXT(DATE(YEAR(${var_date_slno}), MONTH(${var_date_slno}), DAY(${var_date_slno})) , "mm/dd/yyyy")} as var_date | |
| enter text|${var_date}  | |
| _xl{ EDATE(TODAY(), 1) } as var_date_slno | | 
| enter text | ${var_date_slno} | 
| _xl{TEXT(DATE(YEAR(${var_date_slno}), MONTH(${var_date_slno}), DAY(${var_date_slno})) , "mm/dd/yyyy")} as var_date | |
| enter text|${var_date}  |
| _xl{ DAY(TODAY()) } as var_day | |
| enter text | ${var_day}   |
| _xl{TEXT(TODAY(), "mm/dd/yy")} as var_date | |
| enter text | ${var_date} | |
| wait 1 sec | |
| ...  | ... |



## See also

* [[How to compare Numbers]]
* [[Excel functions]]
* [[Get Today]]

* [User Guide HTML](https://support.autonomiq.ai/assets/docs/User_Guide.html) (V1.3)
* [User Guide PDF](https://support.autonomiq.ai/assets/docs/Detailed_User_Guide.pdf)
* [AutonomIQ NLP commands](https://doc.autonomiq.ai/commands/) (V1.0 - Old)
* [More ...](https://support.autonomiq.ai/doc.html)
* [[AIQ Commands]] wiki (new draft)
* [[AIQ User Guide]] wiki (new draft)
* [[Release Notes]] wiki (new draft)
* [[How to Guides]]