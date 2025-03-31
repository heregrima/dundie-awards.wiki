# Synopsis

This article is designed to illustrate the endpoints of this sample Spring Boot application.  It's intended for an audience that has expertise in working with REST frameworks.

# Summary
There are 2 endpoints:
* Employees
    * GET /employees
    * POST /employees
    * GET /employees/{id}
    * PUT /employees/{id}
    * DELETE /employees/{id}

* Index ("/")
    * GET

# Details

## Employees

### GET /employees
The employees endpoint with GET is for getting all employees that are stored in the system.  No request body is needed.

### POST /employees
The employees endpoint with POST is for creating a new employee.  Sample body:
`
{
    "firstName" : "John",
    "lastName" : "Smith",
    "organization" : {
        "name" : "Pawnee Parks and Recreation"
    }
}
`
