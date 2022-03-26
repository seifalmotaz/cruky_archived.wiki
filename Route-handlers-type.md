
## Introduction

There are two types of method handler `InDirect` and `Direct` handler. we will know here what is the difference between them.

## InDirect handler `This type will discontinue for a while for updates`

InDirect handler is the easiest way to handle route requests, this handler makes a lot of work for you. Let's take an example:

```dart
@Route.get('/')
Future<List> todoUpdate(int id, String task) async {
    // your code here...
    return [];
}
```

This is an indirect handler that passes the id and task parameters from the JSON body or path query, this method here accept JSON content-type request.

This way makes you have a body validator for the id and task, you can make the task nullable or you can pass the `FilePart` file in parameters and the request content type will change from JSON to multipart form.

## Direct handler

Direct handler is the simple way to handle requests and maybe a little bit faster than InDirect handler because Direct handler does not use `dart:mirrors` to call the method. An example:

```dart
@Route.get('/')
Future<List> todoUpdate(JsonReq req) async {
    // your code here...
    return [];
}
```

Here you can get the id and the task with `req['id']` or you can specify the field location with `req.body['id']`.

## Notes
- We recommend you to use the `Direct` methods for more performance and the `InDirect` method is still in dev mode