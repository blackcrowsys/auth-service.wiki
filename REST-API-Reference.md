## Authenticate user
Purpose: Authenticates a user given a username and password.

* **URL**

    `/authenticate`

* **Method**

    `POST`

* **Request Body**
    
    ```
    {
        "username" : "username",
        "password" : "password"
    }
    ```

* **Success Response**

   ```
   {
       "username", "username",
       "jwtToken", "JWT k830eAndkJ2oAjmassd9KAs256A",
       "isAuthenticated", true,
       "permissions" : {
           "Residents":"R",
           "Incidents":"R",
           "MealBookings":"W"
       }
   }
   ```

* **Error Response**

    Error Code: `401 Unauthorized`