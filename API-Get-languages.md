# List interface languages

## Description

Use this operation to view the interface languages in which the UI panels and tasks can be written.

## Operation

Endpoint | Method | Description
---   | --- | --- 
`/api/language/all`     | `GET`    | Get all available interface languages.

## Request parameters

Empty body.

### Request example in Postman

<img src="./images/all_language_get.png">

## Response

Array of language keys.

### Response example

```
[
  { "key":"en" },
  { "key":"ru" },
]
```
