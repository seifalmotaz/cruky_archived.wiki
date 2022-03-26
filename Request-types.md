We have support for the most popular requests content type:

## SimpleReq
for reuest the does not has a content type
- path: for the request path `Uri`
- parameters: for the path parameters return `Map`
- query: for the request path query

## FormReq
for form content type request and contains 
- path: for the request path `Uri`
- form: for the request form body return `Map`
- parameters: for the path parameters return  `Map`
- query: for the request path query 

## iFormReq
for multipart form content type request and contains
- path: for the request path `Uri`
- form: for the request form body return `Map`
- files: for the request body return `Map<String, FilePart>`
- parameters: for the path parameters return `Map`
- query: for the request path query

## JsonReq
for json content type request and contains
- path: for the request path `Uri`
- body: for the request json body return `Map`
- files: for the reuest body return `Map<String, FilePart>`
- parameters: for the path parameters return `Map`
- query: for the request path query

## Notes
- `Req` is abbreviation for Request
- All of the request types are extending `SimpleReq` class