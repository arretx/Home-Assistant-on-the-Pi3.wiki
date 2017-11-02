### Time Tests

#### Test against a specific hour

- Tests to see if it's midnight.  Returns a string value.  Result is delivered as `true` or nothing.  
`{% if now().hour | string == '0' %}true{% endif %}`

- Tests to see if it's 12:40 AM.  
`{% if now().hour | string == '0' and now().minute | string == '40'  %}true{% endif %}`


**_Failed Template Attempts_**

`{% if now().hour | string == '00' and now().minute | string == '24' %}true{% endif %}`

- `now().hour` during the 12AM hour returns a single '0'.  That is why this one failed.

#### Display Examples

- Display the current hour and minute with a colon between the two.  
`{{ now().hour }}:{{ now().minute }}`
