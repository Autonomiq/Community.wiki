Back to [[AIQ Commands]] | [[Home]]

---

Note: **Draft content**, work in progress, not yet reviewed or verified.

---

## Examples


  {Today, dd/mm/yy}
  {Today, mm/dd/yy}
  {Today, yy/mm/dd}

This format is enable to get today's date in the specified format note that you can use yyyy format rather than yy like below {Today, MM/dd/yyyy}

    {Today + 2{dd}, MM/dd/yyyy}

  {Today + 2{dd}, MM/dd/yyyy}

As of today (11/24/2018), expected result is (11/26/2018)

    {Today - 2{dd}, MM/dd/yyyy}

  {Today - 2{dd}, MM/dd/yyyy}

As of today (11/24/2018), expected result is (11/22/2018)

    {Today - 1{mm}, MM/dd/yyyy}

  {Today - 1{mm}, MM/dd/yyyy}

As of today (11/24/2018), expected result is (10/24/2018)

    {Today - 1{yy}, MM/dd/yyyy}

  {Today - 1{yy}, MM/dd/yyyy}

As of today (11/24/2018), expected result is (11/24/2017)

    {Today + 1{yy}, MM/dd/yyyy}

  {Today + 1{yy}, MM/dd/yyyy}

As of today (11/24/2018), expected result is (11/24/2019)






## See also


* [[How to compare Dates]]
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