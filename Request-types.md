We have support for the most popular requests content type:

## SimpleRequest
for reuest the does not has a content type
- path: for the request path `Uri`
- parameters: for the path parameters return `Map`
- query: for the request path query

## FormRequest
for form content type request and contains 
- path: for the request path `Uri`
- form: for the request form body return `Map`
- parameters: for the path parameters return  `Map`
- query: for the request path query 

## iFormRequest
for multipart form content type request and contains
- path: for the request path `Uri`
- form: for the request form body return `Map`
- files: for the request body return `Map<String, FilePart>`
- parameters: for the path parameters return `Map`
- query: for the request path query

## JsonRequest
for json content type request and contains
- path: for the request path `Uri`
- body: for the request json body return `Map`
- files: for the reuest body return `Map<String, FilePart>`
- parameters: for the path parameters return `Map`
- query: for the request path query

## Notes
- All of the request types are extending `SimpleRequest` class