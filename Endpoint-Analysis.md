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
        "id" : 1,
        "name" : "Pikashu"
    }
}
`

Note - you need to add the ID value for the organization involved.  You don't need to add the name of the organization as long as there's an organization with that ID.  The ID value must already exist in the organization table.

### GET /employees/{id}
The employees endpoint with GET for getting a single employee with a specific ID.

If there is no such employee with that ID, will return a 404 HTTP Status Code.

### PUT /employees/{id}

The employees endpoint which will change an employee's information for a specific ID.

In the request body, you need to include all of the items that are a part of the core employee record:
* firstName
* lastName

If either are left out, the value of that column will be changed to null.  Organization isn't a part of this endpoint - organization is accepted but doesn't actually change anything.  No validation occurs on the request body.

### DELETE /employees/{id}

The employees endpoint which will delete an employee for a specific ID.  No request body needed.