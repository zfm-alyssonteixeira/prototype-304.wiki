We use a slightly modified schema from [Laravel](https://laravel.com/docs/9.x/controllers#actions-handled-by-resource-controller).

| HTTP Method | Path (URL)            | Action (Method) |
| ----------- | --------------------- | --------------- |
| `GET`       | /contacts             | list            |
| `POST`      | /contacts             | store           |
| `GET`       | /contacts/{contactId} | show            |
| `PUT`       | /contacts/{contactId} | update          |
| `DELETE`    | /contacts/{contactId} | destroy         |