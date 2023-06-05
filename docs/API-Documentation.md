We document our API using the **OpenApi 3.0.0** standard in a `.yaml` file. The file is located in the repository. As editor we use [StoplightStudio for Mac](https://stoplight.io/).


## Documenting an API endpoint

- on all tenant routes you always have to set the `X-Tenant` header for tenant identification. Within the documentation you find it as a `$ref`.
- include all query params. Usually you do not need to describe them. Do not forget the `page` param.


## Generating from JSON

After generating the response object from JSON you have to verify the defined types of each property. Especially for pagination you always have to check the properties `prev_page_url` and `next_page_url` which should be `string or null`.

With the generation of the object you automatically generate an `x-example` with the given data which is not visible in the documentation. Switch to `</> Code` vie, search for `x-example` and delete this section.


## Examples

You can use as blueprint:

- contacts
- organizations
- projects
- selectiondates
