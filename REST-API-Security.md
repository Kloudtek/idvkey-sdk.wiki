When submitting an API request to our servers, you need to use your API Key to sign the HTTP request. 

In order to do that, you will need to add three headers to your HTTP request:

**X-NOUNCE**: This should a different string for every request (whatever the string is doesn't matter). We highly recommend using a (UUID)[https://en.wikipedia.org/wiki/Universally_unique_identifier] algorithm.

**X-TIMESTAMP**: This should be a timestamp in (ISO 8601)[https://en.wikipedia.org/wiki/ISO_8601] format, using UTC timezone. So for example: `2014-12-30T23:54:46` . Please note it is important that your time is accurate, otherwise the requests will fail authentication.

**X-IDENTITY**: This will need to be set to the value of the api key "id"

**X-SIGNATURE**: This will need to be set to the generated signature for this request.

In order to generate the signature, you will need to concatenate various elements of data from the request, before using the API key to sign that data (`\n` = NEWLINE).

```
HTTP METHOD (in upper case) + \n + URI + \n + NOUNCE + \n + ISOTIMESTAMP + \n IDENTITY (value of X-IDENTITY header) + \n ( + BASE64_POSTED_DATA (if sending a POST request) )
```

So for example, assuming you have been assigned the following HMAC-256 key (raw key base64 encoded with the id `somekeyid`):

```
9vY7UUGRlpuk4MxXdTPPbqqFwcKVvpMbFwbGv+b/V2c=
```