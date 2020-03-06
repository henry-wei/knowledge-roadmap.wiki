**1. knowledge_node: basic info about knowledge nodes in knowledge map**

| data     | type | size      | desc                            |
| -------- | ---------- | --------- | ------------------------------- |
| id       | number     |           | key path                        |
| title    | string     | <10 words | name of knowledge node          |
| path     | string     |           | route of knowledge node         |
| mastered | number     | 0 or 1    | whether be marked to “mastered” |
| category | array      |           | class of knowledge node         |

**2. relation: the relations of each knowledge nodes in recipe**

| data   | type | size | desc                              |
| ------ | ---------- | ---- | --------------------------------- |
| id     | number     |      | key path                          |
| itemId | number     |      | the id in items                   |
| parent | number     |      | the parent node of knowledge node |

**3. knowledge_introduction: the details info of knowledge nodes**

| data       | type | size       | desc                                                   |
| ---------- | ---------- | ---------- | ------------------------------------------------------ |
| id         | number     |            | key path                                               |
| itemId     | number     |            | the id in items                                        |
| title      | string     | <20 words  | name of knowledge details                              |
| introduce  | string     | <300 words | the basic information about knowledge node             |
| popularity | string     |            | the image to describe the popularity of knowledge node |
| moreInfo   | array      |            | the useful websites address about the knowledge node   |

**4. Role: user roles**

| data | type | size | desc          |
| ---- | ---------- | -------- | ------------- |
| id   | number     |          | key path      |
| name | string     | <5 words | the role name |