## Table of Contents

- [Description](#description)
- [Model](#model)
- [Routes](#routes)
  - [Create an experience](#create-an-experience)
  - [Get all experiences](#get-all-experiences)
  - [Get the experience](#get-the-experience)
  - [Delete the experience](#delete-the-experience)
  
 
## Description
 
Experiences for UI panels in different languages for the [codetracker](https://github.com/JetBrains-Research/codetracker) plugin.


## Model

### Model description

Field | Type | Description
---   | --- | ---
**key**      |  String         | the experience key. It must be unique
**en**       |  String          | experience in English
**...**      |  String          | experience in the _different_ languages

The public fields of settings:

Field | Type | Description
---   | --- | --- 
**key**      |  String         | the experience key. It must be unique
**en**       |  String          | experience in English
**...**      |  String          | experience in the _different_ languages

Available languages:

- **en** - English
- **ru** - Russian

#### An example of the response

```
{
    "key": "less_than_half_year",
    "ru": "Меньше полугода",
    "en": "Less than half year"
}
```

## Routes

### Create an experience

#### Route

URL | Type | Description
---   | --- | --- 
`/api/experience`     | `POST`    | create a new experience in the database


#### The query body


Parameter | Type | Description
---   | --- | --- 
**key**     | String    | key of the experience. It must be unique in the database
**descriptions**     | List of objects    | description of the experience in the different languages


#### An example of the query body

```
{
  "key": "less_than_half_year",
  "descriptions": 
  [
    {
      "language": "en",
      "value": "Less than half year"
    },
    {
      "language": "ru",
      "value": "Меньше полугода"
    }
  ]
}
```

#### Response

The public fields of the experience.

---


### Get all experiences

#### Route

URL | Type | Description
---   | --- | --- 
`/api/experience/all`     | `GET`    | get all experiences

#### The query body

Empty body.

#### Response

List of the experiences. Each experience has the public fields of the experience model.

---

### Get the experience

#### Route

URL | Type | Description
---   | --- | --- 
`/api/experience/:key`     | `GET`    | get experience by key


#### The query body

Empty body.

#### Response

The public fields of the experience.

---

### Delete the experience

#### Route

URL | Type | Description
---   | --- | --- 
`/api/experience/:key`     | `DELETE`    | delete experience by key


#### The query body

Empty body.

#### Response

The public fields of the experience.


