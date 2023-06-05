## General
From General to individual like `ContactProjectEdit`.

## PHP
For _Properties_ we use `snake_case`.  
For _Functions_ we use `camelCase`.

## MySQL
We are naming our tables inspired by Laravel.

| Name | Syntax | Description |
| ------ | ------ | ------ |
|`contacts`|_plural_|All contacts|
|`contact_optin`|_singular_singular_|1:1 relation from contact to optin|
|`mail_account_folders`|_singular_plural_|1:N relation from mail accounts to folders|
|`contacts_notes`|_plural_plural_|N:M relation from contact to notes|

Columns which describe a boolean value like `is_deactivated` should have a verb like _is_ in front of the status, separated with an underscore and followed by the verb. The column should have the default value `0`.

## JavaScript
For _Properties_ we use `camelCase`.
For _Functions_ we use `UpperCamelCase`.
For _Types_ we use `UpperCamelCase` with one letter in front of (G - Generic, T for Type, Z for Zod schema).