We use [Laravel-activitylog](https://spatie.be/docs/laravel-activitylog/v4/introduction) package for activity logging.

## What to log?
We want to log the workflow of the following operations (and more):
- `Create/Edit/Delete` of a contact 
- `Add/Remove` of a contact to project relation 

## Where to log?
The logging has to be implemented in the services!

## How to log?
Use the `logEvent` function of the `ActivityLogRepository` for logging operations. 

To track related Models you can use the properties parameter. This parameter expects an array with the following structure:  
`['project_id' => '1']`  

You can define every key-value pair you want to log.