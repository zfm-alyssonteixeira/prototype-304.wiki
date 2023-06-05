Simple run tests via `php artisan test`.

### What to test?
We write feature tests.  

In general you have to write tests to cover the basic actions.  

For example you want to write tests for the endpoint `favorites/{model}/{modelId}/check`. Therefor you have to write two tests in which you get back `true` (resource set as favorite) and another where you get back `false` (resource not set as favorite). Both cases should assert the status code (_200_, _201_, _422_) and compare the result with the database, to cover wether the endpoints have the correct behavior. 

### Additional information
Instead of just requesting the resource as http we have to request with the json header enabled (`getJson`, `postJson`, ...).

```
$this->actingAs($this->user, 'sanctum')
    ->withHeader('x-Tenant', tenant('id'))
    ->getJson(
        $this->base_route . "/favorites/{$model}/{$model_id}/check"
     );
```