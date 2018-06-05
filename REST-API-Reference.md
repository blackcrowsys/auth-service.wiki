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

   200 Response with body.

   ```
   {
       "username", "username",
       "jwtToken", "JWT k830eAndkJ2oAjmassd9KAs256A",
       "isAuthenticated", true,
       "type" : "Staff|Room",
       "permissions" : {
           "Residents":"R",
           "Incidents":"R",
           "MealBookings":"W"
       }
   }
   ```

* **Error Response**

    Error Code: `401 Unauthorized`

## Change Password
Purpose: Change the password of the user given the old password and the new password.

* **URL**

    `/change-password`

* **Method**

    `PUT`

* **Request Body**
    
    ```
    {
        "username" : "username",
        "oldPassword" : "oldpassword",
        "newPassword1" : "newpassword",
        "newPassword2" : "newpassword"
    }
    ```