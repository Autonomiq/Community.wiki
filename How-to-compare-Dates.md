Back to [[Excel functions]] | [[AIQ Commands]] | [[Home]]

---

Note: **Draft content**, work in progress, not yet reviewed or verified.

---

## Examples

| Test Steps  | Test Data |
| -  | - |
| open website  | https://www.google.com/ |
| Save it as date_from_screen  | {Today - 1{mm}, yyyy/MM/dd} |
| Enter text  | ${date_from_screen} |
| _xl{IF(TEXT(TODAY(),"yyyy/mm/dd") > ${date_from_screen}, "before today", "today or future") } as var_when_date  |  |
| Enter text  | ${var_when_date} |
| ## another test  |  |
| Save it as date_from_screen  | {Today + 1{dd}, yyyy/MM/dd} |
| Enter text  | ${date_from_screen} |
| _xl{IF(TEXT(TODAY(),"yyyy/mm/dd") > ${date_from_screen}, "before today", "today or future") } as var_when_date  |  |
| Enter text  | ${var_when_date} |
| ## another test  |  |
| Save it as date_from_screen  | {Today - 1{yy}, yyyy/MM/dd} |
| Enter text  | ${date_from_screen} |
| _xl{IF(TEXT(TODAY(),"yyyy/mm/dd") > ${date_from_screen}, "before today", "today or future") } as var_when_date  |  |
| Enter text  | ${var_when_date} |
| ## another test  |  |
| Save it as date_from_screen  | {Today, yyyy/MM/dd} |
| Enter text  | ${date_from_screen} |
| _xl{IF(TEXT(TODAY(),"yyyy/mm/dd") > ${date_from_screen}, "before today", "today or future") } as var_when_date  |  |
| Enter text  | ${var_when_date} |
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