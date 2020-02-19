Back to [[AIQ Commands]] | [[Home]]

---

Note: **Draft content**, work in progress, not yet reviewed or verified.

---

## Sample REST API Call

|  Test Step          | Test Data |
|  -                  | -         |
|  open website   |      https://www.google.com/     |
|  save _api{CURL("POST", "https://reqbin.com/echo/post/json", "{'login':'login','password':'password'}")} as post_response |           |
|  Enter Search      |    ${post_response}       |
|  save _api{GET(CURL("POST", "https://reqbin.com/echo/post/json", "{'login':'login','password':'password'}"), "success")} as post_response_success |           |
|  Enter Search      |    ${post_response_success}       |
|  wait for 1 secs    |           |




## See also

* [[AIQ Commands]] wiki (new draft)
* [[AIQ User Guide]] wiki (new draft)
* [[Release Notes]] wiki (new draft)
* [[How to Guides]]