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

## Update Password
Purpose: Change the password of the user given the old password and the new password.

* **URL**

    `/update-password`

* **Method**

    `PUT`

* **Request Body**
    
    ```
    {
        "username" : "username",
        "oldPassword" : "oldpassword",
        "newPassword1" : "newpassword"
    }
    ```

* **Response Body**

   Status `200` for successful update. No Body.

* **Error Response**

    Error Code: `403 Forbidden` when either an incorrect username or old password is used in the request body. No 
    Request Body will be provided.

    Error Code: `400 Bad Request` when the new password does meet security criteria, e.g. a weak password:

    ```
    {
        "error" : "The new password is too weak to be stored. Please ensure you have a mix of characters and numbers and a length of 6 or more characters"
    }
    ```

## Forgot Password
Purpose: When user has forgotten their password, the user receives an email with a link to reset the password.

* **URL**

    `/forgot-password`

* **Method**

    `POST`

* **Request Body**
    
    ```
    {
        "username" : "username"
    }
    ```

* **Response Body**

   Status `200` for username that exists in the system.

    ```
    {
        "message" : "An email has been sent to the email address associated with your user account. Please use the link in the email to reset your password."
    }
    ```

* **Error Response**

    Error Code: `400 Bad Request` when the username does not exist in the system. No error body.
