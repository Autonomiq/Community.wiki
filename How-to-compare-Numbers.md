Back to [[Excel functions]] | [[AIQ Commands]] | [[Home]]

---

Note: **Draft content**, work in progress, not yet reviewed or verified.

---

| Test Steps  | Test Data |
| -  | - |
| open website | https://www.google.com/search?q=usa+time |
| _xl{ "9" } as var_1 | |
| _xl{ "10" } as var_2 | |
| _xl{ T( ${var_1} ) > T( ${var_2} ) } as var_3 | ## This do TEXT comparison |
| _xl{ 1 * T( ${var_1} ) > 1 * T( ${var_2} ) } as var_4 | ## This do NUMERIC comparison |
| Enter text  | ${var_1} | 
| Wait 1 secs |  | 
| Enter text  | ${var_2} | 
| Wait 1 secs |  | 
| Enter text  | ${var_3} | 
| Wait 1 secs |  | 
| Enter text  | ${var_4} | 
| Wait 1 secs |  | 
| ...  | ... | 



## Examples

* [[How to compare Dates]]

## See also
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