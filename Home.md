Welcome to the grubbank API Documentation wiki.

### Recipe Entity Model

Field | Type | Description
 ---| ---|---|
id | int | the unique id of the recipe|
name | String | the name of the recipe 
numberOfServings | int | the number of servings of the recipe  
instructions|String | the instructions needed to cook the recipe
ingredientList | List of Ingredient | the list of ingredients needed for the recipe 
preparationTime | Duration | the preparation time of the recipe in seconds(greater than 0)
totalTime|Duration| the total cooking time of the recipe in seconds(greater than 0)
nutritionalValue |NutritionalValue|the object that has nutritionalValue properties like id, calories, fat, carbs and proteins
recipeType |recipeType|enum|the type of the recipe like VEGAN, VEGETARIAN etc

### Ingredient Entity Model

Field | Type | Description
 ---| ---|---|
id | int | the unique id of the Ingredient | auto generated 
name | String | name of the recipe
recipeList | List of Recipe | the list of recipes which has the same ingredient/s 

### NutrionalValue Entity Model

Field | Type | Description
 ---| ---|---|
id | int | the unique id of the Ingredient | auto generated 
calories|Calorie| the number of calories of the recipe per serving
fat| Nutrient| the amount of fat in the recipe per serving
carbs| Nutrient| the amount of carbs in the recipe per serving
proteins| Nutrient| the amount of proteins in the recipe per serving

### Calorie Entity Model

Field | Type | Description
 ---| ---|---|
value| Number| the value part of the calories
unit | enum| the enum which specifies the unit part of the calories

### Nutrient Entity Model

Field | Type | Description
 ---| ---|---|
value| Number| the value part of the nutrients like - fat, carbs and protein
unit | enum| the enum which specifies the unit part of the nutrients like - fat, carbs and protein

### API URL List 
If grubbank application is run locally with default port 8080
API | localhost URL | example
---|---|---|
Add Recipe API | http://localhost:8080/grubbank/addRecipe| http://localhost:8080/grubbank/addRecipe
Get All Recipes API| http://localhost:8080/grubbank/getRecipeList|http://localhost:8080/grubbank/getRecipeList
Get Recipe by recipeName| http://localhost:8080/grubbank/getRecipeByName/{recipeName}|http://localhost:8080/grubbank/getRecipeByName/kheer
Update Recipe by recipeId|http://localhost:8080/grubbank/updateRecipeById/{recipeId}|http://localhost:8080/grubbank/updateRecipeById/9
Delete Recipe by recipeId|http://localhost:8080/grubbank/deleteRecipeById/{recipeId}|http://localhost:8080/grubbank/deleteRecipeById/8
Fetch recipe/s based on fields : numberOfServings, recipeType, ingredientExcludeList, instructionContains|http://localhost:8080/grubbank/search|http://localhost:8080/grubbank/search

Find more details about the API request and response body below :

API URL 
### Add recipe
Add a recipe based on the request body parameters

URL 
POST /grubbank/addRecipe

### Add Request Body

Parameter | Type | Description | Requirement Type
---| ---| ---|---|
name | String | the name of the recipe to be added | required
numberOfServings | int | the number of servings of the recipe | required
instructions | String | the instructions needed to cook the recipe | not required
ingredientList | List of Ingredient | the list of ingredients needed for the recipe | required
preparationTime | Duration | the preparation time of the recipe in seconds(greater than 0). Represents seconds in PT00H00M00S format. | required
totalTime|Duration|the total cooking time of the recipe in seconds(greater than 0). Represents seconds in PT00H00M00S format.| not required
recipeType|enum|the type of the recipe like VEGAN, VEGETARIAN etc|not required
nutritionalValue|NutritionalValue| the nutritional value of the recipe specifying calories, fat, carbs and proteins|not required


### Add Example Request 
```json
{
    "name": "noodles",
    "numberOfServings": 4,
    "instructions": "boil noodles in a pan, add the masala",
    "ingredientList": [
        {
            "name": "noodles"
        },
        {
            "name": "masala"
        }
    ],
    "preparationTime": 1500,
    "totalTime": 1500,
    "recipeType": "VEGETARIAN",
    "nutritionalValue": {
        "calories": {
            "value": 100,
            "unit": "JOULE"
        },
        "fat": {
            "value": 100,
            "unit": "GM"
        },
        "carbs": {
            "value": 100,
            "unit": "GM"
        },
        "proteins": {
            "value": 500,
            "unit": "GM"
        }
    }
}
```

### Add Response parameters 

Parameter | Type | Description 
---| ---| ---|
name | String | the name of the recipe to be added 
id|int| the unique identifier of the corresponding object
numberOfServings | int | the number of servings of the recipe 
instructions | String | the instructions needed to cook the recipe 
ingredientList | List of Ingredient | the list of ingredients needed for the recipe 
preparationTime | Duration | the preparation time of the recipe in seconds(greater than 0).Represents seconds in PT00H00M00S format.
totalTime|Duration| the total cooking time of the recipe in seconds(greater than 0).Represents seconds in PT00H00M00S format.
recipeType|enum|the type of the recipe like VEGAN, VEGETARIAN etc
nutritionalValue|NutritionalValue| the nutritional value of the recipe specifying calories,fat,carbs and proteins

### Add Example Response
```json
{
    "message": "Successfully saved the recipe !!",
    "payload": {
        "id": 4,
        "numberOfServings": 4,
        "name": "noodles",
        "instructions": "boil noodles in a pan, add the masala",
        "ingredientList": [
            {
                "id": 1,
                "name": "noodles"
            },
            {
                "id": 2,
                "name": "masala"
            }
        ],
        "preparationTime": "PT25M",
        "totalTime": "PT25M",
        "nutritionalValue": {
            "id": 3,
            "calories": {
                "value": 100,
                "unit": "JOULE"
            },
            "fat": {
                "value": 100,
                "unit": "GM"
            },
            "carbs": {
                "value": 100,
                "unit": "GM"
            },
            "proteins": {
                "value": 500,
                "unit": "GM"
            }
        },
        "recipeType": "VEGETARIAN"
    }
}
```
### Notes
Status code| Description
---|---|
200|The recipe is successfully added to the grubbank db
400|When an empty or no json is sent as request body
400|When 'name' field is empty or is not sent in the response body 
400|When 'numberOfServings' field is 0 or negative
400|When 'instructions' field is an empty String.
400|When 'ingredientList' field is an empty list.
400|When 'recipeType' field contains anything other than defined types - VEGAN, NON_VEGETARIAN, VEGETARIAN, SEA_FOOD
400|When 'unit' field contains anything other than than defined types - JOULE, GM, MG, ML
404|Incorrect URL
500|Internal Server error
500|Temporarily unable to connect to DB

***

### Get all recipes
Get all the recipes in the grub bank db.

URL 
GET /grubbank/getRecipeList

### GetAll Response Body
Parameter | Type | Description 
---| ---| ---|
name | String | the name of the recipe to be added 
id|int| the unique identifier of the corresponding object
numberOfServings | int | the number of servings of the recipe 
instructions | String | the instructions needed to cook the recipe 
ingredientList | List of Ingredient | the list of ingredients needed for the recipe 
preparationTime | Duration | the preparation time of the recipe in seconds(greater than 0).Represents seconds in PT00H00M00S format.
totalTime|Duration| the total cooking time of the recipe in seconds(greater than 0).Represents seconds in PT00H00M00S format.
recipeType|enum|the type of the recipe like VEGAN, VEGETARIAN etc
nutritionalValue|NutritionalValue| the nutritional value of the recipe specifying calories, fat, carbs and proteins

### GetAll Example Response

```json
{
    "message": "Successfully fetched the recipe(s) !!",
    "payload": [
        {
            "id": 4,
            "numberOfServings": 4,
            "name": "noodles",
            "instructions": "boil noodles in a pan, add the masala",
            "ingredientList": [
                {
                    "id": 1,
                    "name": "noodles"
                },
                {
                    "id": 2,
                    "name": "masala"
                }
            ],
            "preparationTime": "PT25M",
            "totalTime": "PT25M",
            "nutritionalValue": {
                "id": 3,
                "calories": {
                    "value": 100,
                    "unit": "JOULE"
                },
                "fat": {
                    "value": 100,
                    "unit": "GM"
                },
                "carbs": {
                    "value": 100,
                    "unit": "GM"
                },
                "proteins": {
                    "value": 500,
                    "unit": "GM"
                }
            },
            "recipeType": "VEGETARIAN"
        },
        {
            "id": 17,
            "numberOfServings": 2,
            "name": "kheer",
            "instructions": "boil milk in a vessel, add fried semolina and sugar to it",
            "ingredientList": [
                {
                    "id": 13,
                    "name": "50 gm sugars"
                },
                {
                    "id": 14,
                    "name": "100gm semolina"
                },
                {
                    "id": 15,
                    "name": "300ml milk"
                }
            ],
            "preparationTime": "PT33M20S",
            "totalTime": "PT33M20S",
            "nutritionalValue": {
                "id": 16,
                "calories": {
                    "value": 100,
                    "unit": "JOULE"
                },
                "fat": null,
                "carbs": {
                    "value": 100,
                    "unit": "GM"
                },
                "proteins": {
                    "value": 100,
                    "unit": "GM"
                }
            },
            "recipeType": "VEGETARIAN"
        }
    ]
}
```
### Notes
Status code| Description
---|---|
200|The recipe/s successfully fetched from the grubbank db. If no recipes available in the db yet, an empty list is returned
404|Incorrect URL
500|Internal Server error
500|Temporarily unable to connect to DB
***

### Get Recipe
Get all recipes whose recipeName contains the requested recipe name in it.

URL 
GET /grubbank/getRecipeByName/{recipeName}

### Get Response Body
Parameter | Type | Description 
---| ---| ---|
name | String | the name of the recipe to be added 
id|int| the unique identifier of the corresponding object
numberOfServings | int | the number of servings of the recipe 
instructions | String | the instructions needed to cook the recipe 
ingredientList | List of Ingredient | the list of ingredients needed for the recipe 
preparationTime | Duration | the preparation time of the recipe in seconds(greater than 0).Represents seconds in PT00H00M00S format.
totalTime|Duration| the total cooking time of the recipe in seconds(greater than 0).Represents seconds in PT00H00M00S format.
recipeType|enum|the type of the recipe like VEGAN, VEGETARIAN etc
nutritionalValue|NutritionalValue| the nutritional value of the recipe specifying calories, fat, carbs and proteins
### Get Example Request - /grubbank/getRecipeByName/kheer
### Get Example Response
```json
{
    "message": "Successfully fetched the recipe(s) !!",
    "payload": [
        {
            "id": 17,
            "numberOfServings": 2,
            "name": "kheer",
            "instructions": "boil milk, add sugar and fried semolina",
            "ingredientList": [
                {
                    "id": 18,
                    "name": "milk"
                },
                {
                    "id": 19,
                    "name": "sugar"
                },
                {
                    "id": 20,
                    "name": "semolina"
                }
            ],
            "preparationTime": "PT25M"
        }
    ]
}
```
### Notes
Status code| Description
---|---|
200|The recipe/s successfully fetched from the grubbank db. If no recipes available in the db with the specified recipeName, an empty list is returned
404|If the path parameter recipeName is not passed
404|Incorrect URL
500|Internal Server error
500|Temporarily unable to connect to DB
***

### Update recipe
Update a recipe based on the path parameter recipeId and the request body parameters.

URL 
POST /grubbank/updateRecipeById/{recipeId}

### Update Path parameter

Parameter | Type | Description | Requirement Type
---| ---| ---|---|
recipeId | integer | the id of the recipe to be updated | required


### Update Request Body
Parameter | Type | Description | Requirement Type
---| ---| ---|---|
name | String | the name of the recipe to be added | required
numberOfServings | int | the number of servings of the recipe | required
instructions | String | the instructions needed to cook the recipe | not required
ingredientList | List of Ingredient | the list of ingredients needed for the recipe | required
preparationTime | Duration | the preparation time of the recipe in seconds(greater than 0).Represents seconds in PT00H00M00S format. | required
totalTime|Duration|the total cooking time of the recipe in seconds(greater than 0).Represents seconds in PT00H00M00S format.| not required
recipeType|enum|the type of the recipe like VEGAN, VEGETARIAN etc|not required
nutritionalValue|NutritionalValue| the nutritional value of the recipe specifying calories, fat, carbs and proteins|not required

### Update Example Request - /grubbank/updateRecipeById/17
```json
{
            "id": 17,
            "numberOfServings": 2,
            "name": "kheer",
            "instructions": " boil milk in a vessel, add fried semolina and sugar to it",
            "ingredientList": [
                {
                    "id": 13,
                    "name": "sugars"
                },
                {
                    "id": 14,
                    "name": "semolina"
                },
                {
                    "id": 15,
                    "name": "milk"
                }
            ],
            "preparationTime": 1500,
            "totalTime": 1500,
            "nutritionalValue": {
                "id": 16,
                "calories": {
                    "value": 100,
                    "unit": "JOULE"
                },
                "fat": {
                    "value": 200,
                    "unit":"GM"
                },
                "carbs": {
                    "value": 100,
                    "unit": "GM"
                },
                "proteins": {
                    "value": 100,
                    "unit": "GM"
                }
            },
            "recipeType": "VEGETARIAN"
        }
```
### Update Response Body
Parameter | Type | Description 
---| ---| ---|
name | String | the name of the recipe to be added 
id|int| the unique identifier of the corresponding object
numberOfServings | int | the number of servings of the recipe 
instructions | String | the instructions needed to cook the recipe 
ingredientList | List of Ingredient | the list of ingredients needed for the recipe 
preparationTime | Duration | the preparation time of the recipe in seconds(greater than 0).Represents seconds in PT00H00M00S format.
totalTime|Duration| the total cooking time of the recipe in seconds(greater than 0).Represents seconds in PT00H00M00S format.
recipeType|enum|the type of the recipe like VEGAN, VEGETARIAN etc
nutritionalValue|NutritionalValue| the nutritional value of the recipe specifying calories, fat, carbs and proteins

### Update Example Response
```json
{
    "message": "Successfully updated the recipe with recipe id : 17",
    "payload": {
        "id": 17,
        "numberOfServings": 2,
        "name": "kheer",
        "instructions": " boil milk in a vessel, add fried semolina and sugar to it",
        "ingredientList": [
            {
                "id": 13,
                "name": "50 gm sugars"
            },
            {
                "id": 14,
                "name": "100gm semolina"
            },
            {
                "id": 15,
                "name": "300ml milk"
            }
        ],
        "preparationTime": "PT25M",
        "totalTime": "PT25M",
        "nutritionalValue": {
            "id": 16,
            "calories": {
                "value": 100,
                "unit": "JOULE"
            },
            "fat": {
                "value": 200,
                "unit": "GM"
            },
            "carbs": {
                "value": 100,
                "unit": "GM"
            },
            "proteins": {
                "value": 100,
                "unit": "GM"
            }
        },
        "recipeType": "VEGETARIAN"
    }
}
```
Status code| Description
---|---|
200|The recipe is successfully updated 
400|When an empty or no json is sent as request body
400|When 'name' field is empty or is not sent in the response body 
400|When 'numberOfServings' field is 0 or negative
400|When 'instructions' field is an empty String.
400|When 'ingredientList' field is an empty list.
400|When 'recipeType' field contains anything other than defined types - VEGAN, NON_VEGETARIAN, VEGETARIAN, SEA_FOOD
400|When 'unit' field contains anything other than than defined types - JOULE, GM, MG, ML
404|Incorrect URL
500|Internal Server error
500|Temporarily unable to connect to DB
***

### Delete Recipe
Delete a recipe based on the recipeId

URL 
DELETE /grubbank/deleteRecipeById/{recipeId}

### Delete Path parameter

Parameter | Type | Description | Requirement Type
---| ---| ---|---|
recipeId | integer | the id of the recipe to be deleted | required

### Delete Example Response
{
    "message": "Successfully deleted the recipe with recipeId!! : 1"
}
### Notes
Status code| Description
---|---|
200|Successfully deleted the recipe
400|Failed to delete as the recipe with recipeId does not exist in the grubbank db or if the db is empty
404|If the path parameter recipeId is not passed
404|Incorrect URL
500|Internal Server error
500|Temporarily unable to connect to DB

***

### Search Recipe
Search recipe/s based on the search criteria like recipeType, ingredients included , ingredients excluded, text in the instruction and number of servings.

URL 
POST /grubbank/search

### Search Request Body
Parameter | Type | Description |Requirement Type
---| ---| ---|---|
numberOfServings | int | the number of servings of the recipe | not required
instructionContains | String | the text that needs to be searched in the recipe instructions| not required
ingredientExcludeList | List of Ingredient | the ingredient/s list that needs to be included in the search response| not required
ingredientIncludeList | List of Ingredient | the ingredient/s list that needs to be excluded in the search response| not required
recipeTypeList|List of RecipeType|the list of recipeType/s like VEGAN, VEGETARIAN etc to be included in the search response|not required

### Search Example Request 
```json
{
    "numberOfServings": 4,
    "recipeTypeList": [
        "VEGETARIAN"
    ],
    "ingredientExcludeList": [
        {
            "name": "chicken"
        }
    ],
    "instructionContains": "boil"
}
```

### Search Response Body
Parameter | Type | Description
---| ---| ---|
id|int| the unique identifier of the corresponding object
numberOfServings | int | the number of servings of the recipe
instructionContains | String | the text that needs to be searched in the recipe instructions
ingredientExcludeList | List of included Ingredient | the ingredient/s list that needs to be included in the search response
ingredientIncludeList | List of excluded Ingredient | the ingredient/s list that needs to be excluded in the search response
recipeTypeList|enum|the recipeType/s like VEGAN, VEGETARIAN etc to be included in the search response

### Search Example Response 
```json
{
    "message": "Successfully fetched the recipe(s) !!",
    "payload": [
        {
            "id": 1,
            "numberOfServings": 4,
            "name": "kheer",
            "instructions": "boil milk and add semolina and sugar",
            "ingredientList": [
                {
                    "id": 1,
                    "name": "semolina"
                },
                {
                    "id": 2,
                    "name": "milk"
                }
            ],
            "preparationTime": "PT1H23M20S",
            "totalTime": "PT1H23M20S",
            "nutritionalValue": {
                "id": 1,
                "calories": {
                    "value": 100,
                    "unit": "JOULE"
                },
                "fat": null,
                "carbs": {
                    "value": 100,
                    "unit": "GM"
                },
                "proteins": {
                    "value": 100,
                    "unit": "GM"
                }
            },
            "recipeType": "VEGETARIAN"
        }
    ]
}
```
### Notes
Status code| Description
---|---|
200|The recipe/s successfully fetched from the grubbank db. If no recipes available in the db or no recipe/s for the specified request body then returns and empty list as response.
400|When the noOfServings is 0 or negative 
400|When 'recipeType' field contains anything other than defined types - VEGAN, NON_VEGETARIAN, VEGETARIAN, SEA_FOOD
404|Incorrect URL
500|Internal Server error
500|Temporarily unable to connect to DB









