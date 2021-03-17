![Schema Outline](https://github.com/W-the-V/EverNoteClone/blob/main/images/pythonschema.png)
## `Users`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|serial|not null, primary key|
|`firstName`|varchar(25)|not null|
|`lastName`|varchar(25)|not null|
|`email`|varchar(255)|not null, unique|
|`hashedPassword`|binary|not null|



* Sequelize `hasMany` `Notebooks` association
* Sequelize `hasMany` `Notes` association


## `Notebooks`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|serial|not null, primary key|
|`name`|varchar(55)|not null, unique|
|`user_id`|integer|not null, foreign key|

* Sequelize `belongsTo` `Users` association

## `Notes`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|serial|not null, primary key|
|`text`|text|not null|
|`notebook_id`|integer|not null, foreign key|
|`user_id`|integer|not null, foreign key|


* Sequelize `hasMany` `NotesToTags` association
* Sequelize `belongsTo` `Notebooks` association
* Sequelize `belongsTo` `Users` association

## `NotesToTags`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|serial|not null, primary key|
|`note_id`|integer|not null, foreign key|
|`tag_id`|integer|not null, foreign key|

* Sequelize `belongsTo` `Notes` association
* Sequelize `belongsTo` `Tags` association


## `Tags`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|serial|not null, primary key|
|`name`|varchar(55)|not null, unique|

* Sequelize `hasMany` `NotesToTags` association


### Migration order: Users -> Notebooks -> Notes -> Tags -> NotesToTags