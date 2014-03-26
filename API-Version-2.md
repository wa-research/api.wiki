The version 2 Api is a JSON api supporting both server-to-server integration and client-to-server applications. 

All requests to the API should include `Accept: application/json` header.

## Endpoints

Each community has its own API endpoint, accessible at `{/community/path}/__api/v2/{operation-group/operation}`.

## Authentication

The API expects all requests to be signed. The signature is a hash of your api key, the secret, a request path, and a request time. To sign a request, concatenate the path to the API operation, api key, secret, and the request time (in ISO format) and hash with SHA1. Concatenation of values should be without any delimiters, and should be in this order:

    Authorization = SHA1(operation_path + api_key + secret + request_time)

Supplied time parameter must be within 2 minutes of the server time, otherwise the request will fail. The robust way to send requests is to request the server time before signing and issuing each API operation.

A signed request must contain the following HTTP headers:

    Authorization
    Path
    X-ECS-Api-Key
    X-ECS-Api-RequestTime


### Example

A server application has been assigned an api key `app1` with secret `3a9a833ff71`, and wants to access basic statistics for a community `/community1`. The request happens on December 1, 2013 at 3.12pm UTC. The signature is calculated as follows:

    SHA1(/community1/__api/v2/stats/basicapp13a9a8333ff712013-12-01T15:12:20) -> 564103ddca2c289f7c67d55dfd7793a4aba53a69

The application will then issue the request with the following headers in the request:

    GET /community1/__api/v2/stats/basic
    Accept: application/json 
    Authorization: 564103ddca2c289f7c67d55dfd7793a4aba53a69
    Path: /community1/__api/v2/stats/basic
    X-ECS-Api-Key: app1
    X-ECS-Api-RequestTime: 2013-12-01T15:12:20
   
The server will authenticate the api and return the result similar to this (without formatting newlines):

    {
        "DisplayName": "Community1",
        "Uri": "/community1",
        "Age": "540",
        "Members": "1369",
        "Contributions": "365",
        "Contributors": "89",
        "Countries": "81",
        "FirstContribution": "2012-06-14T16:26:47.023Z",
        "LastContribution": "2013-11-26T10:51:55.15Z" 
    }

