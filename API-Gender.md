## Table of Contents

- [Description](#description)
- [Model](#model)
- [Routes](#routes)
  - [Create a gender](#create-a-gender)
  - [Get all genders](#get-all-genders)
  - [Get the gender](#get-the-gender)
  - [Delete the gender](#delete-the-gender)
  
 
## Description
 
Genders for UI panels in different languages for the [TaskTracker](https://github.com/JetBrains-Research/task-tracker-plugin) plugin.


## Model

### Model description

Field | Type | Description
---   | --- | ---
**key**      |  String         | the gender key. It must be unique
**en**       |  String          | gender in English
**...**      |  String          | gender in the _different_ languages

The public fields of settings:

Field | Type | Description
---   | --- | --- 
**key**      |  String         | the gender key. It must be unique
**translation**|  List of objects  | gender in different languages. Seen an example of the response bellow

Available languages:

- **en** - English
- **ru** - Russian

#### An example of the response

```
{
    "key": "male",
    "translation": 
    [
      { "key":"en" },
      "Male",
      { "key":"ru" },
      "Мужской"
    ]
}
```

## Routes

### Create a gender

#### Route

URL | Type | Description
---   | --- | --- 
`/api/gender`     | `POST`    | create a new gender in the database


#### The query body


Parameter | Type | Description
---   | --- | --- 
**key**     | String    | key of the gender. It must be unique in the database
**descriptions**     | List of objects    | description of the gender in the different languages


#### An example of the query body

```
{
  "key": "male",
  "descriptions": 
  [
    {
      "language": "en",
      "value": "Male"
    },
    {
      "language": "ru",
      "value": "Мужской"
    }
  ]
}
```

#### Response

The public fields of the gender.

---


### Get all genders

#### Route

URL | Type | Description
---   | --- | --- 
`/api/gender/all`     | `GET`    | get all genders

#### The query body

Empty body.

#### Response

List of the genders. Each gender has the public fields of the gender model.

---

### Get the gender

#### Route

URL | Type | Description
---   | --- | --- 
`/api/gender/:key`     | `GET`    | get gender by key


#### The query body

Empty body.

#### Response

The public fields of the gender.

---

### Delete the gender

#### Route

URL | Type | Description
---   | --- | --- 
`/api/gender/:key`     | `DELETE`    | delete gender by key


#### The query body

Empty body.

#### Response

The public fields of the gender.


