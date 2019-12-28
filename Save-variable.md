Back to [[AIQ Commands]] | [[Home]]

---

Note: **Draft content**, work in progress, not yet reviewed or verified.

---

## Examples
### Save text to a variable for later use

| Test Steps | Data |
| - | - |
| open website | https://www.google.com/ |
| Save it as search_text | New York |
| Enter | ${search_text} |
| Hit enter | |
| ... | ... |
| ... | ... |

### Save text from a field on the screen to a variable

| Test Steps | Data |
| - | - |
| open website | https://www.google.com/ |
| Enter	| Atlanta |
| Hit enter | |
| Save _xpath{ "//*[@title='Search']" } as from_google_input |
| Wait 1 sec | |
| ... | ... |
| ... | ... |


### Save text to a variable when typing in to a text field

| Test Steps | Data |
| - | - |
| open website | https://www.google.com/search?q=usa+time | |
| Enter text and save it as my_var_place | London |
| Enter text in "search" and save it as my_other_place | Paris |
| Enter|${my_var_place} | |
| Wait 1 secs | |
| Enter|${my_other_place} | |
| Wait 1 secs | |
| ... | ... |
| ... | ... |



## See also

* [User Guide HTML](http://support.autonomiq.ai/assets/docs/User_Guide.html) (V1.3)
* [User Guide PDF](http://support.autonomiq.ai/assets/docs/Detailed_User_Guide.pdf)
* [AutonomIQ NLP commands](https://doc.autonomiq.ai/commands/) (V1.0 - Old)
* [More ...](http://support.autonomiq.ai/doc.html)
* [[AIQ Commands]] wiki (new draft)
* [[AIQ User Guide]] wiki (new draft)
* [[Release Notes]] wiki (new draft)
* [[How to Guides]]