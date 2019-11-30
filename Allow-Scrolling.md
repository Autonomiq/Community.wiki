Back to [[AIQ Commands]] | [[Home]]

---

Note: **Draft content**, work in progress, not yet reviewed or verified.

---

When we do hover we freeze the scrolling.
The freeze continue till it goes to next page or till we allow scrolling explicitly.

### Example

| Test Steps | Data | 
| - | - | 
| open website | https://www.travelers.com/ | 
| wait for 3 seconds | | 
| Hover over "FOR BUSINESS" | | 
| Wait for 3 seconds | | 
| Hover over "Claim" | | 
| Wait for 3 seconds | | 
| Verify {xpath: "//div[contains(text(),'Our Company')]"} is visible | | 
| Allow Scrolling | |  
| Wait for 3 secs | | 
| Verify {xpath: "//div[contains(text(),'Our Company')]"} is visible | | 




## See also

* [User Guide HTML](http://support.autonomiq.ai/assets/docs/User_Guide.html) (V1.3)
* [User Guide PDF](http://support.autonomiq.ai/assets/docs/Detailed_User_Guide.pdf)
* [AutonomIQ NLP commands](https://doc.autonomiq.ai/commands/) (V1.0 - Old)
* [More ...](http://support.autonomiq.ai/doc.html)
* [[AIQ Commands]] wiki (new draft)
* [[AIQ User Guide]] wiki (new draft)
* [[Release Notes]] wiki (new draft)
* [[How to Guides]]