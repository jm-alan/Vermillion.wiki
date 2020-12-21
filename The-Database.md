## Users

| qualifier(default): | id | userName | email | hashedPassword |
|-:|:-:|:-:|:-:|:-:|
|datatype:|serial|varChar(30)|varChar(255)|binary string|
|PK/FK(def: N/A):|PK||||
|unique(def: false):|true|true|true||
|null?(def: false):|||||
***

## Posts

| qualifier(default): | id | userId | title | body | hearts | reblogs | isReply | replyTo | isReblog  | reblogOf |
|-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| datatype: | serial | int | varchar(100)| text | int | int | bool | int | bool | int |
| PK/FK(def: N/A): |PK | FK: Users(id) |  |  |  |  |  | FK: Posts(id) |  | FK: Posts(id) |
| unique(def: false): | true |  |  |  |  |  |  |  |  |  |
|null?(def: false):||||||||true||true
***

## Hearts
| qualifier(default): | id | userId | postId |
|-:|:-:|:-:|:-:|
|datatype:|serial|int|int|
|PK/FK(def: N/A):|PK|FK: Users(id)|FK: Posts(id)|
|null?(def: false):||||
***

## Follows
| qualifier(default): | id | follower | follwing |
|-:|:-:|:-:|:-:|
|datatype:|serial|int|int|
|PK/FK(def: N/A):|PK|FK: Users(id)|FK: Users(id)|
|null?(def: false):||||
***

## Tags
| qualifier(default): | id | tag | postId |
|-:|:-:|:-:|:-:|
|datatype:|serial|int|int|
|PK/FK(def: N/A):|PK|FK: Users(id)|FK: Users(id)|
|null?(def: false):||||
***

<img src='https://imgur.com/FaMneJ9.png' max-width='1000px'/>
