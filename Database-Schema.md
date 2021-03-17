![Schema Outline](https://github.com/W-the-V/EverNoteClone/blob/main/images/pythonschema.png)
## `Users`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|serial|not null, primary key|
|`firstName`|varchar(20)|not null|
|`lastName`|varchar(20)|not null|
|`email`|varchar(255)|not null, unique|
|`hashedPassword`|binary|not null|
|`profilePicture`|varchar(255)|null|
|`joinedAt`|date|not null|


* Sequelize `hasMany` `Bookings` association
* Sequelize `hasMany` `Reviews` association


## `Spots`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|serial|not null, primary key|
|`name`|varchar(55)|not null|
|`description`|text|not null|
|`price`|money|not null|
|`address`|varchar(100)|not null|
|`availabilityDate`|daterange|null|
|`type`|string|not null|
|`stateId`|integer|not null, foreign key|
|`cityId`|integer|not null, foreign key|


* Sequelize `hasMany` `Bookings` association
* Sequelize `hasMany` `Reviews` association
* Sequelize `hasMany` `Images` association
* Sequelize `hasMany` `Joins` association
* Sequelize `belongsTo` `States` association
* Sequelize `belongsTo` `Cities` association



## `Bookings`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|serial|not null, primary key|
|`bookingDate`|date|not null|
|`time`|time|not null|
|`totalPrice`|money|not null|
|`spotId`|integer|not null, foreign key|
|`userId`|integer|not null, foreign key|
|`createdAt`|date|not null|
|`updatedAt`|date|not null|

* Sequelize `hasMany` `Reviews` association
* Sequelize `belongsTo` `Spots` association
* Sequelize `belongsTo` `Users` association

## `Reviews`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|serial|not null, primary key|
|`rating`|smallint|not null|
|`body`|text|not null|
|`spotId`|integer|not null, foreign key|
|`userId`|integer|not null, foreign key|
|`bookingId`|integer|not null, foreign key|
|`createdAt`|date|not null|
|`updatedAt`|date|not null|

* Sequelize `belongsTo` `Spots` association
* Sequelize `belongsTo` `Users` association
* Sequelize `belongsTo` `Bookings` association

## `States`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|serial|not null, primary key|
|`name`|varchar(25)|not null, unique|

* Sequelize `hasMany` `Spots` association
* Sequelize `hasMany` `Cities` association

## `Cities`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|serial|not null, primary key|
|`name`|varchar(25)|not null|
|`stateId`|integer|not null|

* Sequelize `hasMany` `Spots` association
* Sequelize `belongsTo` `States` association


## `Joins`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|serial|not null, primary key|
|`amenitiesId`|integer|not null|
|`spotId`|integer|not null|

* Sequelize `hasMany` `Spots` association
* Sequelize `hasMany` `Amenities` association

## `Amenities`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|serial|not null, primary key|
|`name`|varchar(30)|not null, unique|
|`image`|varchar(255)|not null, unique|

* Sequelize `belongsTo` `Joins` association

### Migration order: Users-> Types -> States -> Cities -> Spots -> Images -> Bookings -> Reviews -> Amenities -> Joins