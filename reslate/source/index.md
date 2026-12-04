---
title: Messaging APIs v1.0 - 2026-12-04 11:36 UTC
language_tabs:
  - shell: Shell
  - http: HTTP
  - javascript: JS
  - python: Python
  - ruby: Ruby
  - php: PHP
  - java: Java
  - go: Go
  - csharp: C#
language_clients:
  - shell: ""
  - http: ""
  - javascript: ""
  - python: ""
  - ruby: ""
  - php: ""
  - java: ""
  - go: ""
  - csharp: ""
toc_footers: []
includes: []
search: true
highlight_theme: darkula
headingLevel: 2

---

<!-- Generator: Widdershins v4.0.1 -->

<h1 id="messaging-apis">Messaging APIs v1.0 - 2026-12-04 11:36 UTC</h1>

> Scroll down for code samples, example requests and responses. Select a language for code samples from the tabs above or the mobile navigation menu.

All the requests are required to be authorized using an API Key authentication. 
 Adding *x-api-key* in the header with your unique API Key as a value will grant access.
 To get your *x-api-key* [visit documentation](/server-xms/)

Base URLs:

* <a href="//api.mehery.io/xms">//api.mehery.io/xms</a>

License: <a href="https://www.apache.org/licenses/LICENSE-2.0">Apache License Version 2.0</a>

# Authentication

* API Key (X_API_KEY)
    - Parameter Name: **x-api-key**, in: header. 

<h1 id="messaging-apis-configuration">Configuration</h1>

API's for configuration management

## Channels List

<a id="opIdgetChannelsUsingGET"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api.mehery.io/xms/api/v1/config/channels \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
GET /api.mehery.io/xms/api/v1/config/channels HTTP/1.1

Accept: */*
x-api-key: string
x-api-id: string

```

```javascript

const headers = {
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/api/v1/config/channels',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.get('/api.mehery.io/xms/api/v1/config/channels', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.get '/api.mehery.io/xms/api/v1/config/channels',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api.mehery.io/xms/api/v1/config/channels', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/v1/config/channels");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api.mehery.io/xms/api/v1/config/channels", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    /// Make a dummy request
    public async Task MakeGetRequest()
    {
      string url = "/api.mehery.io/xms/api/v1/config/channels";
      var result = await GetAsync(url);
    }

    /// Performs a GET Request
    public async Task GetAsync(string url)
    {
        //Start the request
        HttpResponseMessage response = await Client.GetAsync(url);

        //Validate result
        response.EnsureSuccessStatusCode();

    }
    
    
    
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`GET /api/v1/config/channels`

List of all the configured channelsPass sandbox=true if you want sandbox channels also to be part of list

<h3 id="channels-list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|sabdnox|query|boolean|false|sabdnox|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|

> Example responses

> 200 Response

<h3 id="channels-list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResultsMetaCompactResponse_MsgChannel_object_](#schemaapiresultsmetacompactresponse_msgchannel_object_)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

## Global Vars

<a id="opIdgetGlobalVarsUsingGET"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api.mehery.io/xms/api/v1/config/global/vars \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
GET /api.mehery.io/xms/api/v1/config/global/vars HTTP/1.1

Accept: */*
x-api-key: string
x-api-id: string

```

```javascript

const headers = {
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/api/v1/config/global/vars',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.get('/api.mehery.io/xms/api/v1/config/global/vars', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.get '/api.mehery.io/xms/api/v1/config/global/vars',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api.mehery.io/xms/api/v1/config/global/vars', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/v1/config/global/vars");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api.mehery.io/xms/api/v1/config/global/vars", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    /// Make a dummy request
    public async Task MakeGetRequest()
    {
      string url = "/api.mehery.io/xms/api/v1/config/global/vars";
      var result = await GetAsync(url);
    }

    /// Performs a GET Request
    public async Task GetAsync(string url)
    {
        //Start the request
        HttpResponseMessage response = await Client.GetAsync(url);

        //Validate result
        response.EnsureSuccessStatusCode();

    }
    
    
    
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`GET /api/v1/config/global/vars`

List of global variables

<h3 id="global-vars-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|channelId|query|string|false|channelId|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|

> Example responses

> 200 Response

<h3 id="global-vars-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResponse_CompanyVarsConfigDoc_object_](#schemaapiresponse_companyvarsconfigdoc_object_)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

## HSM Templates

<a id="opIdgetHSMTemplatesUsingGET"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api.mehery.io/xms/api/v1/config/tmpl/hsm \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
GET /api.mehery.io/xms/api/v1/config/tmpl/hsm HTTP/1.1

Accept: */*
x-api-key: string
x-api-id: string

```

```javascript

const headers = {
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/api/v1/config/tmpl/hsm',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.get('/api.mehery.io/xms/api/v1/config/tmpl/hsm', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.get '/api.mehery.io/xms/api/v1/config/tmpl/hsm',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api.mehery.io/xms/api/v1/config/tmpl/hsm', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/v1/config/tmpl/hsm");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api.mehery.io/xms/api/v1/config/tmpl/hsm", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    /// Make a dummy request
    public async Task MakeGetRequest()
    {
      string url = "/api.mehery.io/xms/api/v1/config/tmpl/hsm";
      var result = await GetAsync(url);
    }

    /// Performs a GET Request
    public async Task GetAsync(string url)
    {
        //Start the request
        HttpResponseMessage response = await Client.GetAsync(url);

        //Validate result
        response.EnsureSuccessStatusCode();

    }
    
    
    
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`GET /api/v1/config/tmpl/hsm`

List of all the configured templatesPass channelId=<channelId> if you want templates approved for specific channels

<h3 id="hsm-templates-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|channelId|query|string|false|channelId|
|channelStatus|query|string|false|channelStatus|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|

> Example responses

> 200 Response

<h3 id="hsm-templates-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResponse_HSMTemplateDoc_object_](#schemaapiresponse_hsmtemplatedoc_object_)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

## Set Webhook

<a id="opIdsetWebhookUrlUsingPOST"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api.mehery.io/xms/api/v1/config/webhook \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
POST /api.mehery.io/xms/api/v1/config/webhook HTTP/1.1

Content-Type: application/json
Accept: */*
x-api-key: string
x-api-id: string

```

```javascript
const inputBody = '{
  "url": "https://www.example.com/webhook"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/api/v1/config/webhook',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.post('/api.mehery.io/xms/api/v1/config/webhook', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.post '/api.mehery.io/xms/api/v1/config/webhook',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api.mehery.io/xms/api/v1/config/webhook', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/v1/config/webhook");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api.mehery.io/xms/api/v1/config/webhook", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    
    /// Make a dummy request
    public async Task MakePostRequest()
    {
      string url = "/api.mehery.io/xms/api/v1/config/webhook";
      
      string json = @"{
  ""url"": ""https://www.example.com/webhook""
}";
      WebhookUrlRequest content = JsonConvert.DeserializeObject(json);
      await PostAsync(content, url);
      
      
    }

    /// Performs a POST Request
    public async Task PostAsync(WebhookUrlRequest content, string url)
    {
        //Serialize Object
        StringContent jsonContent = SerializeObject(content);

        //Execute POST request
        HttpResponseMessage response = await Client.PostAsync(url, jsonContent);
    }
    
    
    
    /// Serialize an object to Json
    private StringContent SerializeObject(WebhookUrlRequest content)
    {
        //Serialize Object
        string jsonObject = JsonConvert.SerializeObject(content);

        //Create Json UTF8 String Content
        return new StringContent(jsonObject, Encoding.UTF8, "application/json");
    }
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`POST /api/v1/config/webhook`

You must configure a callback (Webhook URL) to receive messages.
To deploy a live webhook that can receive webhook events, your code must have the following* HTTPS support* A valid SSL certificate

> Body parameter

```json
{
  "url": "https://www.example.com/webhook"
}
```

<h3 id="set-webhook-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|
|body|body|[WebhookUrlRequest](#schemawebhookurlrequest)|true|req|

> Example responses

> 200 Response

<h3 id="set-webhook-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResponse_ClientApp_object_](#schemaapiresponse_clientapp_object_)|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

<h1 id="messaging-apis-contact-management">Contact Management</h1>

Contact API can be used:
* to modify contact details and prefs.

## Contact Lookup

<a id="opIdcontactLookUpUsingGET_1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api.mehery.io/xms/api/v1/contact/looup?value=string \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
GET /api.mehery.io/xms/api/v1/contact/looup?value=string HTTP/1.1

Accept: */*
x-api-key: string
x-api-id: string

```

```javascript

const headers = {
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/api/v1/contact/looup?value=string',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.get('/api.mehery.io/xms/api/v1/contact/looup', params={
  'value': 'string'
}, headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.get '/api.mehery.io/xms/api/v1/contact/looup',
  params: {
  'value' => 'string'
}, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api.mehery.io/xms/api/v1/contact/looup', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/v1/contact/looup?value=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api.mehery.io/xms/api/v1/contact/looup", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    /// Make a dummy request
    public async Task MakeGetRequest()
    {
      string url = "/api.mehery.io/xms/api/v1/contact/looup";
      var result = await GetAsync(url);
    }

    /// Performs a GET Request
    public async Task GetAsync(string url)
    {
        //Start the request
        HttpResponseMessage response = await Client.GetAsync(url);

        //Validate result
        response.EnsureSuccessStatusCode();

    }
    
    
    
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`GET /api/v1/contact/looup`

<h3 id="contact-lookup-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|key|query|string|false|key|
|value|query|string|true|value|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|

> Example responses

> 200 Response

<h3 id="contact-lookup-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResultsMetaCompactResponse_PBContactDoc_object_](#schemaapiresultsmetacompactresponse_pbcontactdoc_object_)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

## Contact Preferences

<a id="opIdsessionRoutingUsingPOST"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api.mehery.io/xms/api/v1/contact/prefs/lang \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
POST /api.mehery.io/xms/api/v1/contact/prefs/lang HTTP/1.1

Content-Type: application/json
Accept: */*
x-api-key: string
x-api-id: string

```

```javascript
const inputBody = '{
  "contactId": "fb:12121212121",
  "lang": "en_US"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/api/v1/contact/prefs/lang',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.post('/api.mehery.io/xms/api/v1/contact/prefs/lang', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.post '/api.mehery.io/xms/api/v1/contact/prefs/lang',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api.mehery.io/xms/api/v1/contact/prefs/lang', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/v1/contact/prefs/lang");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api.mehery.io/xms/api/v1/contact/prefs/lang", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    
    /// Make a dummy request
    public async Task MakePostRequest()
    {
      string url = "/api.mehery.io/xms/api/v1/contact/prefs/lang";
      
      string json = @"{
  ""contactId"": ""fb:12121212121"",
  ""lang"": ""en_US""
}";
      ContactPrefsUpdate content = JsonConvert.DeserializeObject(json);
      await PostAsync(content, url);
      
      
    }

    /// Performs a POST Request
    public async Task PostAsync(ContactPrefsUpdate content, string url)
    {
        //Serialize Object
        StringContent jsonContent = SerializeObject(content);

        //Execute POST request
        HttpResponseMessage response = await Client.PostAsync(url, jsonContent);
    }
    
    
    
    /// Serialize an object to Json
    private StringContent SerializeObject(ContactPrefsUpdate content)
    {
        //Serialize Object
        string jsonObject = JsonConvert.SerializeObject(content);

        //Create Json UTF8 String Content
        return new StringContent(jsonObject, Encoding.UTF8, "application/json");
    }
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`POST /api/v1/contact/prefs/lang`

Update language prefs for Contact	

> Body parameter

```json
{
  "contactId": "fb:12121212121",
  "lang": "en_US"
}
```

<h3 id="contact-preferences-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|
|body|body|[ContactPrefsUpdate](#schemacontactprefsupdate)|true|req|

> Example responses

> 200 Response

<h3 id="contact-preferences-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResultsMetaCompactResponse_InBoundEvent_object_](#schemaapiresultsmetacompactresponse_inboundevent_object_)|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

## Message Preferences

<a id="opIdupdateSubscriptionPrefsUsingPOST"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api.mehery.io/xms/api/v1/contact/prefs/subscriptions?channelId=string&messageType=string&optIn=true \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
POST /api.mehery.io/xms/api/v1/contact/prefs/subscriptions?channelId=string&messageType=string&optIn=true HTTP/1.1

Accept: */*
x-api-key: string
x-api-id: string

```

```javascript

const headers = {
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/api/v1/contact/prefs/subscriptions?channelId=string&messageType=string&optIn=true',
{
  method: 'POST',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.post('/api.mehery.io/xms/api/v1/contact/prefs/subscriptions', params={
  'channelId': 'string',  'messageType': 'string',  'optIn': 'true'
}, headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.post '/api.mehery.io/xms/api/v1/contact/prefs/subscriptions',
  params: {
  'channelId' => 'string',
'messageType' => 'string',
'optIn' => 'boolean'
}, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api.mehery.io/xms/api/v1/contact/prefs/subscriptions', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/v1/contact/prefs/subscriptions?channelId=string&messageType=string&optIn=true");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api.mehery.io/xms/api/v1/contact/prefs/subscriptions", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    
    /// Make a dummy request
    public async Task MakePostRequest()
    {
      string url = "/api.mehery.io/xms/api/v1/contact/prefs/subscriptions";
      
      
      await PostAsync(null, url);
      
    }

    /// Performs a POST Request
    public async Task PostAsync(undefined content, string url)
    {
        //Serialize Object
        StringContent jsonContent = SerializeObject(content);

        //Execute POST request
        HttpResponseMessage response = await Client.PostAsync(url, jsonContent);
    }
    
    
    
    /// Serialize an object to Json
    private StringContent SerializeObject(undefined content)
    {
        //Serialize Object
        string jsonObject = JsonConvert.SerializeObject(content);

        //Create Json UTF8 String Content
        return new StringContent(jsonObject, Encoding.UTF8, "application/json");
    }
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`POST /api/v1/contact/prefs/subscriptions`

Update message preference (opt-in/opt-out) for a contact on a channel. Pass channelId, messageType, optIn and exactly one of contactId, profileCode, profilePhone, profileEmail.

<h3 id="message-preferences-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|channelId|query|string|true|channelId|
|messageType|query|string|true|messageType|
|optIn|query|boolean|true|optIn|
|contactId|query|string|false|contactId|
|profileCode|query|string|false|profileCode|
|profilePhone|query|string|false|profilePhone|
|profileEmail|query|string|false|profileEmail|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|

> Example responses

> 200 Response

<h3 id="message-preferences-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResultsMetaCompactResponse_object_object_](#schemaapiresultsmetacompactresponse_object_object_)|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

<h1 id="messaging-apis-data-management">Data Management</h1>

Data Management

## Push Profile Updates

<a id="opIdupdateProfileUsingPOST"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api.mehery.io/xms/data/api/v1/profile/update \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
POST /api.mehery.io/xms/data/api/v1/profile/update HTTP/1.1

Content-Type: application/json
Accept: */*
x-api-key: string
x-api-id: string

```

```javascript
const inputBody = '{
  "empty": true,
  "first": {},
  "list": true,
  "map": true
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/data/api/v1/profile/update',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.post('/api.mehery.io/xms/data/api/v1/profile/update', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.post '/api.mehery.io/xms/data/api/v1/profile/update',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api.mehery.io/xms/data/api/v1/profile/update', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/data/api/v1/profile/update");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api.mehery.io/xms/data/api/v1/profile/update", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    
    /// Make a dummy request
    public async Task MakePostRequest()
    {
      string url = "/api.mehery.io/xms/data/api/v1/profile/update";
      
      string json = @"{
  ""empty"": true,
  ""first"": {},
  ""list"": true,
  ""map"": true
}";
      MapModel content = JsonConvert.DeserializeObject(json);
      await PostAsync(content, url);
      
      
    }

    /// Performs a POST Request
    public async Task PostAsync(MapModel content, string url)
    {
        //Serialize Object
        StringContent jsonContent = SerializeObject(content);

        //Execute POST request
        HttpResponseMessage response = await Client.PostAsync(url, jsonContent);
    }
    
    
    
    /// Serialize an object to Json
    private StringContent SerializeObject(MapModel content)
    {
        //Serialize Object
        string jsonObject = JsonConvert.SerializeObject(content);

        //Create Json UTF8 String Content
        return new StringContent(jsonObject, Encoding.UTF8, "application/json");
    }
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`POST /data/api/v1/profile/update`

This API can be used to upload profile details

> Body parameter

```json
{
  "empty": true,
  "first": {},
  "list": true,
  "map": true
}
```

<h3 id="push-profile-updates-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|
|body|body|[MapModel](#schemamapmodel)|true|profileUpdate|

> Example responses

> 200 Response

<h3 id="push-profile-updates-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResponse_MapModel_object_](#schemaapiresponse_mapmodel_object_)|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

<h1 id="messaging-apis-digital-analytics">Digital Analytics</h1>

Analytics APIS

## Push Customer Data

<a id="opIddataPushUsingPOST"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api.mehery.io/xms/api/v1/data/push \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
POST /api.mehery.io/xms/api/v1/data/push HTTP/1.1

Content-Type: application/json
Accept: */*
x-api-key: string
x-api-id: string

```

```javascript
const inputBody = '{
  "data": {},
  "id": "string",
  "links": [
    {
      "linkName": "string",
      "linkType": "string",
      "linkValue": "string"
    }
  ],
  "type": "string"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/api/v1/data/push',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.post('/api.mehery.io/xms/api/v1/data/push', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.post '/api.mehery.io/xms/api/v1/data/push',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api.mehery.io/xms/api/v1/data/push', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/v1/data/push");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api.mehery.io/xms/api/v1/data/push", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    
    /// Make a dummy request
    public async Task MakePostRequest()
    {
      string url = "/api.mehery.io/xms/api/v1/data/push";
      
      string json = @"{
  ""data"": {},
  ""id"": ""string"",
  ""links"": [
    {
      ""linkName"": ""string"",
      ""linkType"": ""string"",
      ""linkValue"": ""string""
    }
  ],
  ""type"": ""string""
}";
      DigitalObjectDto content = JsonConvert.DeserializeObject(json);
      await PostAsync(content, url);
      
      
    }

    /// Performs a POST Request
    public async Task PostAsync(DigitalObjectDto content, string url)
    {
        //Serialize Object
        StringContent jsonContent = SerializeObject(content);

        //Execute POST request
        HttpResponseMessage response = await Client.PostAsync(url, jsonContent);
    }
    
    
    
    /// Serialize an object to Json
    private StringContent SerializeObject(DigitalObjectDto content)
    {
        //Serialize Object
        string jsonObject = JsonConvert.SerializeObject(content);

        //Create Json UTF8 String Content
        return new StringContent(jsonObject, Encoding.UTF8, "application/json");
    }
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`POST /api/v1/data/push`

This API can be used to upload customer details

> Body parameter

```json
{
  "data": {},
  "id": "string",
  "links": [
    {
      "linkName": "string",
      "linkType": "string",
      "linkValue": "string"
    }
  ],
  "type": "string"
}
```

<h3 id="push-customer-data-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|
|body|body|[DigitalObjectDto](#schemadigitalobjectdto)|true|digitalObjectDto|

> Example responses

> 200 Response

<h3 id="push-customer-data-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResponse_DigitalObjectDto_object_](#schemaapiresponse_digitalobjectdto_object_)|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

## Push Customer Event

<a id="opIddataEventUsingPOST"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api.mehery.io/xms/api/v1/event/push \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
POST /api.mehery.io/xms/api/v1/event/push HTTP/1.1

Content-Type: application/json
Accept: */*
x-api-key: string
x-api-id: string

```

```javascript
const inputBody = '{
  "eventName": "CUSTOMER_CREATED",
  "id": 1234567,
  "links": [
    {
      "linkName": "string",
      "linkType": "string",
      "linkValue": "string"
    }
  ]
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/api/v1/event/push',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.post('/api.mehery.io/xms/api/v1/event/push', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.post '/api.mehery.io/xms/api/v1/event/push',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api.mehery.io/xms/api/v1/event/push', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/v1/event/push");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api.mehery.io/xms/api/v1/event/push", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    
    /// Make a dummy request
    public async Task MakePostRequest()
    {
      string url = "/api.mehery.io/xms/api/v1/event/push";
      
      string json = @"{
  ""eventName"": ""CUSTOMER_CREATED"",
  ""id"": 1234567,
  ""links"": [
    {
      ""linkName"": ""string"",
      ""linkType"": ""string"",
      ""linkValue"": ""string""
    }
  ]
}";
      DigitalEventDto content = JsonConvert.DeserializeObject(json);
      await PostAsync(content, url);
      
      
    }

    /// Performs a POST Request
    public async Task PostAsync(DigitalEventDto content, string url)
    {
        //Serialize Object
        StringContent jsonContent = SerializeObject(content);

        //Execute POST request
        HttpResponseMessage response = await Client.PostAsync(url, jsonContent);
    }
    
    
    
    /// Serialize an object to Json
    private StringContent SerializeObject(DigitalEventDto content)
    {
        //Serialize Object
        string jsonObject = JsonConvert.SerializeObject(content);

        //Create Json UTF8 String Content
        return new StringContent(jsonObject, Encoding.UTF8, "application/json");
    }
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`POST /api/v1/event/push`

This API can be used to upload customer event

> Body parameter

```json
{
  "eventName": "CUSTOMER_CREATED",
  "id": 1234567,
  "links": [
    {
      "linkName": "string",
      "linkType": "string",
      "linkValue": "string"
    }
  ]
}
```

<h3 id="push-customer-event-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|
|body|body|[DigitalEventDto](#schemadigitaleventdto)|true|digitalEventDto|

> Example responses

> 200 Response

<h3 id="push-customer-event-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResponse_DigitalEventDto_object_](#schemaapiresponse_digitaleventdto_object_)|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

<h1 id="messaging-apis-inbound-requests">Inbound Requests</h1>

Inbound Request (Webhooks) can be used for:
* Inbound Message Notifications: Use it to get a notification you when you have received a message.
* Message Status Notifications: Monitor the status of sent messages.
Webhook must be implemented by client and should be available on public internet

## Contact Information

<a id="opIdonProfileCallbackUsingPOST"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api.mehery.io/xms/api/v1/contact/info \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'x-verify-token: s1agenttoken$$$'

```

```http
POST /api.mehery.io/xms/api/v1/contact/info HTTP/1.1

Content-Type: application/json
Accept: */*
x-verify-token: s1agenttoken$$$

```

```javascript
const inputBody = '{
  "businessProfile": {
    "email": "abc@xyz.com",
    "name": "John Doe",
    "phone": 919988776655,
    "profileId": "C34567"
  },
  "channelId": "wa360:919988776655",
  "contactId": 1234567,
  "contactType": "WHATSAPP",
  "csid": "91YOURNUMBER",
  "lane": 919999998888,
  "profile": {
    "email": "abc@xyz.com",
    "name": "John Doe",
    "phone": 919988776655
  }
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*',
  'x-verify-token':'s1agenttoken$$$'
};

fetch('/api.mehery.io/xms/api/v1/contact/info',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': '*/*',
  'x-verify-token': 's1agenttoken$$$'
}

r = requests.post('/api.mehery.io/xms/api/v1/contact/info', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => '*/*',
  'x-verify-token' => 's1agenttoken$$$'
}

result = RestClient.post '/api.mehery.io/xms/api/v1/contact/info',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => '*/*',
    'x-verify-token' => 's1agenttoken$$$',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api.mehery.io/xms/api/v1/contact/info', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/v1/contact/info");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"*/*"},
        "x-verify-token": []string{"s1agenttoken$$$"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api.mehery.io/xms/api/v1/contact/info", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    
    /// Make a dummy request
    public async Task MakePostRequest()
    {
      string url = "/api.mehery.io/xms/api/v1/contact/info";
      
      string json = @"{
  ""businessProfile"": {
    ""email"": ""abc@xyz.com"",
    ""name"": ""John Doe"",
    ""phone"": 919988776655,
    ""profileId"": ""C34567""
  },
  ""channelId"": ""wa360:919988776655"",
  ""contactId"": 1234567,
  ""contactType"": ""WHATSAPP"",
  ""csid"": ""91YOURNUMBER"",
  ""lane"": 919999998888,
  ""profile"": {
    ""email"": ""abc@xyz.com"",
    ""name"": ""John Doe"",
    ""phone"": 919988776655
  }
}";
      InBoundContact content = JsonConvert.DeserializeObject(json);
      await PostAsync(content, url);
      
      
    }

    /// Performs a POST Request
    public async Task PostAsync(InBoundContact content, string url)
    {
        //Serialize Object
        StringContent jsonContent = SerializeObject(content);

        //Execute POST request
        HttpResponseMessage response = await Client.PostAsync(url, jsonContent);
    }
    
    
    
    /// Serialize an object to Json
    private StringContent SerializeObject(InBoundContact content)
    {
        //Serialize Object
        string jsonObject = JsonConvert.SerializeObject(content);

        //Create Json UTF8 String Content
        return new StringContent(jsonObject, Encoding.UTF8, "application/json");
    }
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`POST /api/v1/contact/info`

Contact Information : Use to respond with contact information for incoming message

> Body parameter

```json
{
  "businessProfile": {
    "email": "abc@xyz.com",
    "name": "John Doe",
    "phone": 919988776655,
    "profileId": "C34567"
  },
  "channelId": "wa360:919988776655",
  "contactId": 1234567,
  "contactType": "WHATSAPP",
  "csid": "91YOURNUMBER",
  "lane": 919999998888,
  "profile": {
    "email": "abc@xyz.com",
    "name": "John Doe",
    "phone": 919988776655
  }
}
```

<h3 id="contact-information-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|x-verify-token|header|string|false|Callback Verification Token|
|body|body|[InBoundContact](#schemainboundcontact)|true|contactInfoRequest|

> Example responses

> 200 Response

<h3 id="contact-information-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ContactInfoUpdate](#schemacontactinfoupdate)|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="success">
This operation does not require authentication
</aside>

## Receive Notifications

<a id="opIdonMessageCallbackUsingPOST"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api.mehery.io/xms/api/v1/message/receive \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'x-verify-token: s1agenttoken$$$'

```

```http
POST /api.mehery.io/xms/api/v1/message/receive HTTP/1.1

Content-Type: application/json
Accept: */*
x-verify-token: s1agenttoken$$$

```

```javascript
const inputBody = '{
  "actions": [
    {
      "actionCode": "SEND_INVOICE"
    }
  ],
  "contacts": [
    {
      "businessProfile": {
        "email": "abc@xyz.com",
        "name": "John Doe",
        "phone": 919988776655,
        "profileId": "C34567"
      },
      "channelId": "wa360:919988776655",
      "contactId": 1234567,
      "contactType": "WHATSAPP",
      "csid": "91YOURNUMBER",
      "lane": 919999998888,
      "profile": {
        "email": "abc@xyz.com",
        "name": "John Doe",
        "phone": 919988776655
      }
    }
  ],
  "events": [
    {
      "checksum": "string",
      "contact": {
        "channelType": "string",
        "contactId": "string",
        "contactType": "string",
        "csid": "string",
        "email": "string",
        "lane": "string",
        "name": "string",
        "phone": "string"
      },
      "contactId": "string",
      "eventCode": "string",
      "eventId": "string",
      "messageId": "string",
      "messageTimestamp": 0,
      "route": {
        "queueCode": "string",
        "routerId": "string",
        "sendMode": "string",
        "senderApp": "string",
        "senderCode": "string",
        "senderType": "string"
      },
      "session": {
        "agent": "string",
        "bot": "string",
        "dept": "string",
        "firstMessage": true,
        "initMessage": true,
        "mode": "string",
        "queue": "string",
        "resolved": true,
        "routingId": "string",
        "sessionStamp": 0,
        "status": "string",
        "ticketHash": "string"
      },
      "sessionAssigned": {
        "newAgent": "string",
        "newBot": "string",
        "newDept": "string",
        "oldAgent": "string",
        "oldBot": "string",
        "oldDept": "string"
      },
      "sessionBulkId": "string",
      "sessionId": "string",
      "sessionIds": [
        "string"
      ],
      "sessionRouted": {
        "params": {},
        "routingId": "string",
        "sessionStart": true,
        "sourceQueue": "string",
        "targetQueue": "string"
      },
      "timeout": {
        "delivery": 0,
        "read": 0,
        "reply": 0
      },
      "timestamp": 0,
      "trace": [
        {}
      ],
      "triggerType": "MESSAGE",
      "type": "SESSION_ROUTED"
    }
  ],
  "messages": [
    {
      "attachments": [
        {
          "caption": "document-caption",
          "filename": "document-filename",
          "id": 2121212,
          "link": "http(s)://link-to-media-file-url",
          "linkSecure": "https://link-to-media-file-url",
          "mime_type": "video/mp4",
          "sha256": "m3232kaoe4belrr",
          "type": "image"
        }
      ],
      "audio": {
        "caption": "document-caption",
        "filename": "document-filename",
        "id": 2121212,
        "link": "http(s)://link-to-media-file-url",
        "linkSecure": "https://link-to-media-file-url",
        "mime_type": "video/mp4",
        "sha256": "m3232kaoe4belrr",
        "type": "image"
      },
      "contactId": "wa919988776655_918828218374",
      "document": {
        "caption": "document-caption",
        "filename": "document-filename",
        "id": 2121212,
        "link": "http(s)://link-to-media-file-url",
        "linkSecure": "https://link-to-media-file-url",
        "mime_type": "video/mp4",
        "sha256": "m3232kaoe4belrr",
        "type": "image"
      },
      "form": {
        "reply_desc": "string",
        "reply_id": "ACCEPT",
        "reply_json": {},
        "reply_title": "I Accept"
      },
      "from": 919988776655,
      "id": 1234567,
      "image": {
        "caption": "document-caption",
        "filename": "document-filename",
        "id": 2121212,
        "link": "http(s)://link-to-media-file-url",
        "linkSecure": "https://link-to-media-file-url",
        "mime_type": "video/mp4",
        "sha256": "m3232kaoe4belrr",
        "type": "image"
      },
      "location": {
        "address": "1 Hacker Way, Menlo Park, CA, 94025",
        "latitude": 12.90909,
        "longitude": 6.90808,
        "name": "Main Building",
        "url": "Location URL"
      },
      "messageIdExt": 1234567,
      "originalMessage": {},
      "referral": {
        "body": "string",
        "bulkId": "string",
        "channelId": "string",
        "imageUrl": "string",
        "info": {},
        "mediaCaption": "string",
        "mediaName": "string",
        "mediaType": "string",
        "mediaUrl": "string",
        "messageId": "string",
        "messageIdExt": "string",
        "sessionId": "string",
        "sourceCategory": "campaign",
        "sourceId": "string",
        "sourceType": "feedback",
        "sourceUrl": "string",
        "templateCode": "string",
        "thumbUrl": "string",
        "title": "string"
      },
      "session": {
        "assignedToAgent": "SUPPORT",
        "assignedToDept": "SUPPORT",
        "routingId": "xsds34434-323-232",
        "sessionId": "xsds34434"
      },
      "tags": {
        "categories": [
          "string"
        ],
        "cities": [
          "string"
        ],
        "countries": [
          "string"
        ],
        "langs": [
          "string"
        ],
        "locations": [
          "string"
        ],
        "organizations": [
          "string"
        ],
        "persons": [
          "string"
        ],
        "sentimentScore": 0,
        "sentiments": [
          "string"
        ],
        "weights": {
          "property1": 0,
          "property2": 0
        }
      },
      "text": {
        "body": "your-text-message-content",
        "type": "image"
      },
      "timestamp": 156753339076,
      "type": "text",
      "video": {
        "caption": "document-caption",
        "filename": "document-filename",
        "id": 2121212,
        "link": "http(s)://link-to-media-file-url",
        "linkSecure": "https://link-to-media-file-url",
        "mime_type": "video/mp4",
        "sha256": "m3232kaoe4belrr",
        "type": "image"
      },
      "voice": {
        "caption": "document-caption",
        "filename": "document-filename",
        "id": 2121212,
        "link": "http(s)://link-to-media-file-url",
        "linkSecure": "https://link-to-media-file-url",
        "mime_type": "video/mp4",
        "sha256": "m3232kaoe4belrr",
        "type": "image"
      }
    }
  ],
  "meta": {
    "appCode": "my_bot",
    "appId": "61ec7d9c2ce85742b201c5ab",
    "appMode": "WEBHOOK",
    "appType": "FEEDBACK_V2",
    "debug": true,
    "domain": "alex",
    "server": "server.com"
  },
  "statuses": [
    {
      "campaignId": "campaignId",
      "contact": {
        "businessProfile": {
          "email": "abc@xyz.com",
          "name": "John Doe",
          "phone": 919988776655,
          "profileId": "C34567"
        },
        "channelId": "wa360:919988776655",
        "contactId": 1234567,
        "contactType": "WHATSAPP",
        "csid": "91YOURNUMBER",
        "lane": 919999998888,
        "profile": {
          "email": "abc@xyz.com",
          "name": "John Doe",
          "phone": 919988776655
        }
      },
      "contactId": "wa919988776655_918828218374",
      "errors": [
        {
          "code": 470,
          "details": "string",
          "href": "https://developers.facebook.com/docs/whatsapp/api/errors#error",
          "title": "Failed to send message because you are outside the support window for freeform messages to this user. Please use a valid HSM notification or reconsider."
        }
      ],
      "id": 1234567,
      "messageIdExt": 1234567,
      "session": {
        "assignedToAgent": "SUPPORT",
        "assignedToDept": "SUPPORT",
        "routingId": "xsds34434-323-232",
        "sessionId": "xsds34434"
      },
      "status": "DLVRD",
      "timestamp": 156753339076,
      "xMessageId": "string"
    }
  ],
  "type": "message"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*',
  'x-verify-token':'s1agenttoken$$$'
};

fetch('/api.mehery.io/xms/api/v1/message/receive',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': '*/*',
  'x-verify-token': 's1agenttoken$$$'
}

r = requests.post('/api.mehery.io/xms/api/v1/message/receive', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => '*/*',
  'x-verify-token' => 's1agenttoken$$$'
}

result = RestClient.post '/api.mehery.io/xms/api/v1/message/receive',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => '*/*',
    'x-verify-token' => 's1agenttoken$$$',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api.mehery.io/xms/api/v1/message/receive', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/v1/message/receive");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"*/*"},
        "x-verify-token": []string{"s1agenttoken$$$"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api.mehery.io/xms/api/v1/message/receive", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    
    /// Make a dummy request
    public async Task MakePostRequest()
    {
      string url = "/api.mehery.io/xms/api/v1/message/receive";
      
      string json = @"{
  ""actions"": [
    {
      ""actionCode"": ""SEND_INVOICE""
    }
  ],
  ""contacts"": [
    {
      ""businessProfile"": {
        ""email"": ""abc@xyz.com"",
        ""name"": ""John Doe"",
        ""phone"": 919988776655,
        ""profileId"": ""C34567""
      },
      ""channelId"": ""wa360:919988776655"",
      ""contactId"": 1234567,
      ""contactType"": ""WHATSAPP"",
      ""csid"": ""91YOURNUMBER"",
      ""lane"": 919999998888,
      ""profile"": {
        ""email"": ""abc@xyz.com"",
        ""name"": ""John Doe"",
        ""phone"": 919988776655
      }
    }
  ],
  ""events"": [
    {
      ""checksum"": ""string"",
      ""contact"": {
        ""channelType"": ""string"",
        ""contactId"": ""string"",
        ""contactType"": ""string"",
        ""csid"": ""string"",
        ""email"": ""string"",
        ""lane"": ""string"",
        ""name"": ""string"",
        ""phone"": ""string""
      },
      ""contactId"": ""string"",
      ""eventCode"": ""string"",
      ""eventId"": ""string"",
      ""messageId"": ""string"",
      ""messageTimestamp"": 0,
      ""route"": {
        ""queueCode"": ""string"",
        ""routerId"": ""string"",
        ""sendMode"": ""string"",
        ""senderApp"": ""string"",
        ""senderCode"": ""string"",
        ""senderType"": ""string""
      },
      ""session"": {
        ""agent"": ""string"",
        ""bot"": ""string"",
        ""dept"": ""string"",
        ""firstMessage"": true,
        ""initMessage"": true,
        ""mode"": ""string"",
        ""queue"": ""string"",
        ""resolved"": true,
        ""routingId"": ""string"",
        ""sessionStamp"": 0,
        ""status"": ""string"",
        ""ticketHash"": ""string""
      },
      ""sessionAssigned"": {
        ""newAgent"": ""string"",
        ""newBot"": ""string"",
        ""newDept"": ""string"",
        ""oldAgent"": ""string"",
        ""oldBot"": ""string"",
        ""oldDept"": ""string""
      },
      ""sessionBulkId"": ""string"",
      ""sessionId"": ""string"",
      ""sessionIds"": [
        ""string""
      ],
      ""sessionRouted"": {
        ""params"": {},
        ""routingId"": ""string"",
        ""sessionStart"": true,
        ""sourceQueue"": ""string"",
        ""targetQueue"": ""string""
      },
      ""timeout"": {
        ""delivery"": 0,
        ""read"": 0,
        ""reply"": 0
      },
      ""timestamp"": 0,
      ""trace"": [
        {}
      ],
      ""triggerType"": ""MESSAGE"",
      ""type"": ""SESSION_ROUTED""
    }
  ],
  ""messages"": [
    {
      ""attachments"": [
        {
          ""caption"": ""document-caption"",
          ""filename"": ""document-filename"",
          ""id"": 2121212,
          ""link"": ""http(s)://link-to-media-file-url"",
          ""linkSecure"": ""https://link-to-media-file-url"",
          ""mime_type"": ""video/mp4"",
          ""sha256"": ""m3232kaoe4belrr"",
          ""type"": ""image""
        }
      ],
      ""audio"": {
        ""caption"": ""document-caption"",
        ""filename"": ""document-filename"",
        ""id"": 2121212,
        ""link"": ""http(s)://link-to-media-file-url"",
        ""linkSecure"": ""https://link-to-media-file-url"",
        ""mime_type"": ""video/mp4"",
        ""sha256"": ""m3232kaoe4belrr"",
        ""type"": ""image""
      },
      ""contactId"": ""wa919988776655_918828218374"",
      ""document"": {
        ""caption"": ""document-caption"",
        ""filename"": ""document-filename"",
        ""id"": 2121212,
        ""link"": ""http(s)://link-to-media-file-url"",
        ""linkSecure"": ""https://link-to-media-file-url"",
        ""mime_type"": ""video/mp4"",
        ""sha256"": ""m3232kaoe4belrr"",
        ""type"": ""image""
      },
      ""form"": {
        ""reply_desc"": ""string"",
        ""reply_id"": ""ACCEPT"",
        ""reply_json"": {},
        ""reply_title"": ""I Accept""
      },
      ""from"": 919988776655,
      ""id"": 1234567,
      ""image"": {
        ""caption"": ""document-caption"",
        ""filename"": ""document-filename"",
        ""id"": 2121212,
        ""link"": ""http(s)://link-to-media-file-url"",
        ""linkSecure"": ""https://link-to-media-file-url"",
        ""mime_type"": ""video/mp4"",
        ""sha256"": ""m3232kaoe4belrr"",
        ""type"": ""image""
      },
      ""location"": {
        ""address"": ""1 Hacker Way, Menlo Park, CA, 94025"",
        ""latitude"": 12.90909,
        ""longitude"": 6.90808,
        ""name"": ""Main Building"",
        ""url"": ""Location URL""
      },
      ""messageIdExt"": 1234567,
      ""originalMessage"": {},
      ""referral"": {
        ""body"": ""string"",
        ""bulkId"": ""string"",
        ""channelId"": ""string"",
        ""imageUrl"": ""string"",
        ""info"": {},
        ""mediaCaption"": ""string"",
        ""mediaName"": ""string"",
        ""mediaType"": ""string"",
        ""mediaUrl"": ""string"",
        ""messageId"": ""string"",
        ""messageIdExt"": ""string"",
        ""sessionId"": ""string"",
        ""sourceCategory"": ""campaign"",
        ""sourceId"": ""string"",
        ""sourceType"": ""feedback"",
        ""sourceUrl"": ""string"",
        ""templateCode"": ""string"",
        ""thumbUrl"": ""string"",
        ""title"": ""string""
      },
      ""session"": {
        ""assignedToAgent"": ""SUPPORT"",
        ""assignedToDept"": ""SUPPORT"",
        ""routingId"": ""xsds34434-323-232"",
        ""sessionId"": ""xsds34434""
      },
      ""tags"": {
        ""categories"": [
          ""string""
        ],
        ""cities"": [
          ""string""
        ],
        ""countries"": [
          ""string""
        ],
        ""langs"": [
          ""string""
        ],
        ""locations"": [
          ""string""
        ],
        ""organizations"": [
          ""string""
        ],
        ""persons"": [
          ""string""
        ],
        ""sentimentScore"": 0,
        ""sentiments"": [
          ""string""
        ],
        ""weights"": {
          ""property1"": 0,
          ""property2"": 0
        }
      },
      ""text"": {
        ""body"": ""your-text-message-content"",
        ""type"": ""image""
      },
      ""timestamp"": 156753339076,
      ""type"": ""text"",
      ""video"": {
        ""caption"": ""document-caption"",
        ""filename"": ""document-filename"",
        ""id"": 2121212,
        ""link"": ""http(s)://link-to-media-file-url"",
        ""linkSecure"": ""https://link-to-media-file-url"",
        ""mime_type"": ""video/mp4"",
        ""sha256"": ""m3232kaoe4belrr"",
        ""type"": ""image""
      },
      ""voice"": {
        ""caption"": ""document-caption"",
        ""filename"": ""document-filename"",
        ""id"": 2121212,
        ""link"": ""http(s)://link-to-media-file-url"",
        ""linkSecure"": ""https://link-to-media-file-url"",
        ""mime_type"": ""video/mp4"",
        ""sha256"": ""m3232kaoe4belrr"",
        ""type"": ""image""
      }
    }
  ],
  ""meta"": {
    ""appCode"": ""my_bot"",
    ""appId"": ""61ec7d9c2ce85742b201c5ab"",
    ""appMode"": ""WEBHOOK"",
    ""appType"": ""FEEDBACK_V2"",
    ""debug"": true,
    ""domain"": ""alex"",
    ""server"": ""server.com""
  },
  ""statuses"": [
    {
      ""campaignId"": ""campaignId"",
      ""contact"": {
        ""businessProfile"": {
          ""email"": ""abc@xyz.com"",
          ""name"": ""John Doe"",
          ""phone"": 919988776655,
          ""profileId"": ""C34567""
        },
        ""channelId"": ""wa360:919988776655"",
        ""contactId"": 1234567,
        ""contactType"": ""WHATSAPP"",
        ""csid"": ""91YOURNUMBER"",
        ""lane"": 919999998888,
        ""profile"": {
          ""email"": ""abc@xyz.com"",
          ""name"": ""John Doe"",
          ""phone"": 919988776655
        }
      },
      ""contactId"": ""wa919988776655_918828218374"",
      ""errors"": [
        {
          ""code"": 470,
          ""details"": ""string"",
          ""href"": ""https://developers.facebook.com/docs/whatsapp/api/errors#error"",
          ""title"": ""Failed to send message because you are outside the support window for freeform messages to this user. Please use a valid HSM notification or reconsider.""
        }
      ],
      ""id"": 1234567,
      ""messageIdExt"": 1234567,
      ""session"": {
        ""assignedToAgent"": ""SUPPORT"",
        ""assignedToDept"": ""SUPPORT"",
        ""routingId"": ""xsds34434-323-232"",
        ""sessionId"": ""xsds34434""
      },
      ""status"": ""DLVRD"",
      ""timestamp"": 156753339076,
      ""xMessageId"": ""string""
    }
  ],
  ""type"": ""message""
}";
      InBoundWrapper content = JsonConvert.DeserializeObject(json);
      await PostAsync(content, url);
      
      
    }

    /// Performs a POST Request
    public async Task PostAsync(InBoundWrapper content, string url)
    {
        //Serialize Object
        StringContent jsonContent = SerializeObject(content);

        //Execute POST request
        HttpResponseMessage response = await Client.PostAsync(url, jsonContent);
    }
    
    
    
    /// Serialize an object to Json
    private StringContent SerializeObject(InBoundWrapper content)
    {
        //Serialize Object
        string jsonObject = JsonConvert.SerializeObject(content);

        //Create Json UTF8 String Content
        return new StringContent(jsonObject, Encoding.UTF8, "application/json");
    }
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`POST /api/v1/message/receive`

Inbound Message Notifications: Use it to get a notification when you have received a message.

> Body parameter

```json
{
  "actions": [
    {
      "actionCode": "SEND_INVOICE"
    }
  ],
  "contacts": [
    {
      "businessProfile": {
        "email": "abc@xyz.com",
        "name": "John Doe",
        "phone": 919988776655,
        "profileId": "C34567"
      },
      "channelId": "wa360:919988776655",
      "contactId": 1234567,
      "contactType": "WHATSAPP",
      "csid": "91YOURNUMBER",
      "lane": 919999998888,
      "profile": {
        "email": "abc@xyz.com",
        "name": "John Doe",
        "phone": 919988776655
      }
    }
  ],
  "events": [
    {
      "checksum": "string",
      "contact": {
        "channelType": "string",
        "contactId": "string",
        "contactType": "string",
        "csid": "string",
        "email": "string",
        "lane": "string",
        "name": "string",
        "phone": "string"
      },
      "contactId": "string",
      "eventCode": "string",
      "eventId": "string",
      "messageId": "string",
      "messageTimestamp": 0,
      "route": {
        "queueCode": "string",
        "routerId": "string",
        "sendMode": "string",
        "senderApp": "string",
        "senderCode": "string",
        "senderType": "string"
      },
      "session": {
        "agent": "string",
        "bot": "string",
        "dept": "string",
        "firstMessage": true,
        "initMessage": true,
        "mode": "string",
        "queue": "string",
        "resolved": true,
        "routingId": "string",
        "sessionStamp": 0,
        "status": "string",
        "ticketHash": "string"
      },
      "sessionAssigned": {
        "newAgent": "string",
        "newBot": "string",
        "newDept": "string",
        "oldAgent": "string",
        "oldBot": "string",
        "oldDept": "string"
      },
      "sessionBulkId": "string",
      "sessionId": "string",
      "sessionIds": [
        "string"
      ],
      "sessionRouted": {
        "params": {},
        "routingId": "string",
        "sessionStart": true,
        "sourceQueue": "string",
        "targetQueue": "string"
      },
      "timeout": {
        "delivery": 0,
        "read": 0,
        "reply": 0
      },
      "timestamp": 0,
      "trace": [
        {}
      ],
      "triggerType": "MESSAGE",
      "type": "SESSION_ROUTED"
    }
  ],
  "messages": [
    {
      "attachments": [
        {
          "caption": "document-caption",
          "filename": "document-filename",
          "id": 2121212,
          "link": "http(s)://link-to-media-file-url",
          "linkSecure": "https://link-to-media-file-url",
          "mime_type": "video/mp4",
          "sha256": "m3232kaoe4belrr",
          "type": "image"
        }
      ],
      "audio": {
        "caption": "document-caption",
        "filename": "document-filename",
        "id": 2121212,
        "link": "http(s)://link-to-media-file-url",
        "linkSecure": "https://link-to-media-file-url",
        "mime_type": "video/mp4",
        "sha256": "m3232kaoe4belrr",
        "type": "image"
      },
      "contactId": "wa919988776655_918828218374",
      "document": {
        "caption": "document-caption",
        "filename": "document-filename",
        "id": 2121212,
        "link": "http(s)://link-to-media-file-url",
        "linkSecure": "https://link-to-media-file-url",
        "mime_type": "video/mp4",
        "sha256": "m3232kaoe4belrr",
        "type": "image"
      },
      "form": {
        "reply_desc": "string",
        "reply_id": "ACCEPT",
        "reply_json": {},
        "reply_title": "I Accept"
      },
      "from": 919988776655,
      "id": 1234567,
      "image": {
        "caption": "document-caption",
        "filename": "document-filename",
        "id": 2121212,
        "link": "http(s)://link-to-media-file-url",
        "linkSecure": "https://link-to-media-file-url",
        "mime_type": "video/mp4",
        "sha256": "m3232kaoe4belrr",
        "type": "image"
      },
      "location": {
        "address": "1 Hacker Way, Menlo Park, CA, 94025",
        "latitude": 12.90909,
        "longitude": 6.90808,
        "name": "Main Building",
        "url": "Location URL"
      },
      "messageIdExt": 1234567,
      "originalMessage": {},
      "referral": {
        "body": "string",
        "bulkId": "string",
        "channelId": "string",
        "imageUrl": "string",
        "info": {},
        "mediaCaption": "string",
        "mediaName": "string",
        "mediaType": "string",
        "mediaUrl": "string",
        "messageId": "string",
        "messageIdExt": "string",
        "sessionId": "string",
        "sourceCategory": "campaign",
        "sourceId": "string",
        "sourceType": "feedback",
        "sourceUrl": "string",
        "templateCode": "string",
        "thumbUrl": "string",
        "title": "string"
      },
      "session": {
        "assignedToAgent": "SUPPORT",
        "assignedToDept": "SUPPORT",
        "routingId": "xsds34434-323-232",
        "sessionId": "xsds34434"
      },
      "tags": {
        "categories": [
          "string"
        ],
        "cities": [
          "string"
        ],
        "countries": [
          "string"
        ],
        "langs": [
          "string"
        ],
        "locations": [
          "string"
        ],
        "organizations": [
          "string"
        ],
        "persons": [
          "string"
        ],
        "sentimentScore": 0,
        "sentiments": [
          "string"
        ],
        "weights": {
          "property1": 0,
          "property2": 0
        }
      },
      "text": {
        "body": "your-text-message-content",
        "type": "image"
      },
      "timestamp": 156753339076,
      "type": "text",
      "video": {
        "caption": "document-caption",
        "filename": "document-filename",
        "id": 2121212,
        "link": "http(s)://link-to-media-file-url",
        "linkSecure": "https://link-to-media-file-url",
        "mime_type": "video/mp4",
        "sha256": "m3232kaoe4belrr",
        "type": "image"
      },
      "voice": {
        "caption": "document-caption",
        "filename": "document-filename",
        "id": 2121212,
        "link": "http(s)://link-to-media-file-url",
        "linkSecure": "https://link-to-media-file-url",
        "mime_type": "video/mp4",
        "sha256": "m3232kaoe4belrr",
        "type": "image"
      }
    }
  ],
  "meta": {
    "appCode": "my_bot",
    "appId": "61ec7d9c2ce85742b201c5ab",
    "appMode": "WEBHOOK",
    "appType": "FEEDBACK_V2",
    "debug": true,
    "domain": "alex",
    "server": "server.com"
  },
  "statuses": [
    {
      "campaignId": "campaignId",
      "contact": {
        "businessProfile": {
          "email": "abc@xyz.com",
          "name": "John Doe",
          "phone": 919988776655,
          "profileId": "C34567"
        },
        "channelId": "wa360:919988776655",
        "contactId": 1234567,
        "contactType": "WHATSAPP",
        "csid": "91YOURNUMBER",
        "lane": 919999998888,
        "profile": {
          "email": "abc@xyz.com",
          "name": "John Doe",
          "phone": 919988776655
        }
      },
      "contactId": "wa919988776655_918828218374",
      "errors": [
        {
          "code": 470,
          "details": "string",
          "href": "https://developers.facebook.com/docs/whatsapp/api/errors#error",
          "title": "Failed to send message because you are outside the support window for freeform messages to this user. Please use a valid HSM notification or reconsider."
        }
      ],
      "id": 1234567,
      "messageIdExt": 1234567,
      "session": {
        "assignedToAgent": "SUPPORT",
        "assignedToDept": "SUPPORT",
        "routingId": "xsds34434-323-232",
        "sessionId": "xsds34434"
      },
      "status": "DLVRD",
      "timestamp": 156753339076,
      "xMessageId": "string"
    }
  ],
  "type": "message"
}
```

<h3 id="receive-notifications-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|x-verify-token|header|string|false|Callback Verification Token|
|body|body|[InBoundWrapper](#schemainboundwrapper)|true|inboxMessage|

> Example responses

> 200 Response

<h3 id="receive-notifications-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[InBoundWrapper](#schemainboundwrapper)|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="messaging-apis-media">Media</h1>

API's to upload Media

## Confirm media after S3 PUT

<a id="opIdconfirmUploadUsingGET"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api.mehery.io/xms/api/v2/media/confirm?key=string \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
GET /api.mehery.io/xms/api/v2/media/confirm?key=string HTTP/1.1

Accept: */*
x-api-key: string
x-api-id: string

```

```javascript

const headers = {
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/api/v2/media/confirm?key=string',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.get('/api.mehery.io/xms/api/v2/media/confirm', params={
  'key': 'string'
}, headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.get '/api.mehery.io/xms/api/v2/media/confirm',
  params: {
  'key' => 'string'
}, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api.mehery.io/xms/api/v2/media/confirm', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/v2/media/confirm?key=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api.mehery.io/xms/api/v2/media/confirm", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    /// Make a dummy request
    public async Task MakeGetRequest()
    {
      string url = "/api.mehery.io/xms/api/v2/media/confirm";
      var result = await GetAsync(url);
    }

    /// Performs a GET Request
    public async Task GetAsync(string url)
    {
        //Start the request
        HttpResponseMessage response = await Client.GetAsync(url);

        //Validate result
        response.EnsureSuccessStatusCode();

    }
    
    
    
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`GET /api/v2/media/confirm`

GET /api/v2/media/confirm?key&drive&name&caption — writes MEDIA only if the object exists in S3.

<h3 id="confirm-media-after-s3-put-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|key|query|string|true|key|
|drive|query|string|false|drive|
|name|query|string|false|name|
|caption|query|string|false|caption|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|

> Example responses

> 200 Response

<h3 id="confirm-media-after-s3-put-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResponse_Attachment_object_](#schemaapiresponse_attachment_object_)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

## Sign direct S3 upload URL

<a id="opIdsignUploadUsingGET"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api.mehery.io/xms/api/v2/media/signed \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
GET /api.mehery.io/xms/api/v2/media/signed HTTP/1.1

Accept: */*
x-api-key: string
x-api-id: string

```

```javascript

const headers = {
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/api/v2/media/signed',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.get('/api.mehery.io/xms/api/v2/media/signed', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.get '/api.mehery.io/xms/api/v2/media/signed',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api.mehery.io/xms/api/v2/media/signed', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/v2/media/signed");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api.mehery.io/xms/api/v2/media/signed", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    /// Make a dummy request
    public async Task MakeGetRequest()
    {
      string url = "/api.mehery.io/xms/api/v2/media/signed";
      var result = await GetAsync(url);
    }

    /// Performs a GET Request
    public async Task GetAsync(string url)
    {
        //Start the request
        HttpResponseMessage response = await Client.GetAsync(url);

        //Validate result
        response.EnsureSuccessStatusCode();

    }
    
    
    
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`GET /api/v2/media/signed`

GET /api/v2/media/signed?drive&bucket&folder&name&caption — returns a short-lived PUT URL. Enqueues a delayed SQS check; Mongo MEDIA is written after the file exists in S3.

<h3 id="sign-direct-s3-upload-url-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|drive|query|string|false|drive|
|bucket|query|string|false|bucket|
|folder|query|string|false|folder|
|name|query|string|false|name|
|caption|query|string|false|caption|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|

> Example responses

> 200 Response

<h3 id="sign-direct-s3-upload-url-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResponse_MediaSign_object_](#schemaapiresponse_mediasign_object_)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

<h1 id="messaging-apis-moengage-apis">MoEngage APIs</h1>

API's to MoEngage

## Send Message

<a id="opIdsendMessageUsingPOST"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api.mehery.io/xms/api/moengage/v1/message/send?channelId=string \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
POST /api.mehery.io/xms/api/moengage/v1/message/send?channelId=string HTTP/1.1

Content-Type: application/json
Accept: */*
x-api-key: string
x-api-id: string

```

```javascript
const inputBody = '{
  "empty": true,
  "first": {},
  "list": true,
  "map": true
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/api/moengage/v1/message/send?channelId=string',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.post('/api.mehery.io/xms/api/moengage/v1/message/send', params={
  'channelId': 'string'
}, headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.post '/api.mehery.io/xms/api/moengage/v1/message/send',
  params: {
  'channelId' => 'string'
}, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api.mehery.io/xms/api/moengage/v1/message/send', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/moengage/v1/message/send?channelId=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api.mehery.io/xms/api/moengage/v1/message/send", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    
    /// Make a dummy request
    public async Task MakePostRequest()
    {
      string url = "/api.mehery.io/xms/api/moengage/v1/message/send";
      
      string json = @"{
  ""empty"": true,
  ""first"": {},
  ""list"": true,
  ""map"": true
}";
      MapModel content = JsonConvert.DeserializeObject(json);
      await PostAsync(content, url);
      
      
    }

    /// Performs a POST Request
    public async Task PostAsync(MapModel content, string url)
    {
        //Serialize Object
        StringContent jsonContent = SerializeObject(content);

        //Execute POST request
        HttpResponseMessage response = await Client.PostAsync(url, jsonContent);
    }
    
    
    
    /// Serialize an object to Json
    private StringContent SerializeObject(MapModel content)
    {
        //Serialize Object
        string jsonObject = JsonConvert.SerializeObject(content);

        //Create Json UTF8 String Content
        return new StringContent(jsonObject, Encoding.UTF8, "application/json");
    }
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`POST /api/moengage/v1/message/send`

${swagger.MoengageApi.sendMessage.description}

> Body parameter

```json
{
  "empty": true,
  "first": {},
  "list": true,
  "map": true
}
```

<h3 id="send-message-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|channelId|query|string|true|channelId|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|
|body|body|[MapModel](#schemamapmodel)|true|mapModel|

> Example responses

> 200 Response

<h3 id="send-message-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResponse_OutBoundReciept_object_](#schemaapiresponse_outboundreciept_object_)|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

<h1 id="messaging-apis-native-api-s-proxy">Native API's Proxy</h1>

Use Native Structure for Channel API's

## Native proxy API

<a id="opIdnotiveUsingDELETE"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /api.mehery.io/xms/channel/{channelId}/** \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
DELETE /api.mehery.io/xms/channel/{channelId}/** HTTP/1.1

Content-Type: application/json
Accept: */*
x-api-key: string
x-api-id: string

```

```javascript
const inputBody = 'string';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/channel/{channelId}/**',
{
  method: 'DELETE',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.delete('/api.mehery.io/xms/channel/{channelId}/**', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.delete '/api.mehery.io/xms/channel/{channelId}/**',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/api.mehery.io/xms/channel/{channelId}/**', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/channel/{channelId}/**");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/api.mehery.io/xms/channel/{channelId}/**", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    
    
    
    /// Make a dummy request
    public async Task MakeDeleteRequest()
    {
      int id = 1;
      string url = "/api.mehery.io/xms/channel/{channelId}/**";

      await DeleteAsync(id, url);
    }

    /// Performs a DELETE Request
    public async Task DeleteAsync(int id, string url)
    {
        //Execute DELETE request
        HttpResponseMessage response = await Client.DeleteAsync(url + $"/{id}");

        //Return response
        await DeserializeObject(response);
    }
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`DELETE /channel/{channelId}/**`

Use the message API to send text messages, media, documents, and message templates to your customers
You can send messages by making a POST call regardless of message type. The content of the JSON message body differs for each type of message (text, image, etc.).

> Body parameter

```json
"string"
```

<h3 id="native-proxy-api-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|channelId|path|string|true|channelId|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|
|body|body|string|false|body|

> Example responses

> 200 Response

<h3 id="native-proxy-api-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[MapModel](#schemamapmodel)|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|No Content|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

## Native proxy API for Token

<a id="opIdintegrationUsingDELETE"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /api.mehery.io/xms/integration/{key}/** \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
DELETE /api.mehery.io/xms/integration/{key}/** HTTP/1.1

Content-Type: application/json
Accept: */*
x-api-key: string
x-api-id: string

```

```javascript
const inputBody = 'string';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/integration/{key}/**',
{
  method: 'DELETE',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.delete('/api.mehery.io/xms/integration/{key}/**', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.delete '/api.mehery.io/xms/integration/{key}/**',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/api.mehery.io/xms/integration/{key}/**', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/integration/{key}/**");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/api.mehery.io/xms/integration/{key}/**", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    
    
    
    /// Make a dummy request
    public async Task MakeDeleteRequest()
    {
      int id = 1;
      string url = "/api.mehery.io/xms/integration/{key}/**";

      await DeleteAsync(id, url);
    }

    /// Performs a DELETE Request
    public async Task DeleteAsync(int id, string url)
    {
        //Execute DELETE request
        HttpResponseMessage response = await Client.DeleteAsync(url + $"/{id}");

        //Return response
        await DeserializeObject(response);
    }
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`DELETE /integration/{key}/**`

> Body parameter

```json
"string"
```

<h3 id="native-proxy-api-for-token-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|key|path|string|true|key|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|
|body|body|string|false|body|

> Example responses

> 200 Response

<h3 id="native-proxy-api-for-token-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[MapModel](#schemamapmodel)|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|No Content|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

<h1 id="messaging-apis-nexuz-customer-management">Nexuz Customer Management</h1>

Customer Management

## Profile Creation

<a id="opIdcreateCustomerProfileUsingPOST"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api.mehery.io/xms/xms/nexuz/api/v1/customer/profile/{profileId} \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'x-api-id: string' \
  -H 'x-api-key: string' \
  -H 'x-api-key: API_KEY'

```

```http
POST /api.mehery.io/xms/xms/nexuz/api/v1/customer/profile/{profileId} HTTP/1.1

Content-Type: application/json
Accept: */*
x-api-id: string
x-api-key: string

```

```javascript
const inputBody = '{
  "additionalInfo": {},
  "code": "string",
  "emails": [
    {
      "email": "string",
      "label": "string",
      "type": "string",
      "uuid": "string",
      "verified": true
    }
  ],
  "name": "string",
  "phones": [
    {
      "country": "string",
      "countryCallingCode": "string",
      "ext": "string",
      "label": "string",
      "nationalNumber": "string",
      "phone": "string",
      "type": "string",
      "uuid": "string",
      "verified": true,
      "whatsAppId": "string"
    }
  ]
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*',
  'x-api-id':'string',
  'x-api-key':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/xms/nexuz/api/v1/customer/profile/{profileId}',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': '*/*',
  'x-api-id': 'string',
  'x-api-key': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.post('/api.mehery.io/xms/xms/nexuz/api/v1/customer/profile/{profileId}', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => '*/*',
  'x-api-id' => 'string',
  'x-api-key' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.post '/api.mehery.io/xms/xms/nexuz/api/v1/customer/profile/{profileId}',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => '*/*',
    'x-api-id' => 'string',
    'x-api-key' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api.mehery.io/xms/xms/nexuz/api/v1/customer/profile/{profileId}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/xms/nexuz/api/v1/customer/profile/{profileId}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"*/*"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api.mehery.io/xms/xms/nexuz/api/v1/customer/profile/{profileId}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    
    /// Make a dummy request
    public async Task MakePostRequest()
    {
      string url = "/api.mehery.io/xms/xms/nexuz/api/v1/customer/profile/{profileId}";
      
      string json = @"{
  ""additionalInfo"": {},
  ""code"": ""string"",
  ""emails"": [
    {
      ""email"": ""string"",
      ""label"": ""string"",
      ""type"": ""string"",
      ""uuid"": ""string"",
      ""verified"": true
    }
  ],
  ""name"": ""string"",
  ""phones"": [
    {
      ""country"": ""string"",
      ""countryCallingCode"": ""string"",
      ""ext"": ""string"",
      ""label"": ""string"",
      ""nationalNumber"": ""string"",
      ""phone"": ""string"",
      ""type"": ""string"",
      ""uuid"": ""string"",
      ""verified"": true,
      ""whatsAppId"": ""string""
    }
  ]
}";
      NexuzCustomerUpdate content = JsonConvert.DeserializeObject(json);
      await PostAsync(content, url);
      
      
    }

    /// Performs a POST Request
    public async Task PostAsync(NexuzCustomerUpdate content, string url)
    {
        //Serialize Object
        StringContent jsonContent = SerializeObject(content);

        //Execute POST request
        HttpResponseMessage response = await Client.PostAsync(url, jsonContent);
    }
    
    
    
    /// Serialize an object to Json
    private StringContent SerializeObject(NexuzCustomerUpdate content)
    {
        //Serialize Object
        string jsonObject = JsonConvert.SerializeObject(content);

        //Create Json UTF8 String Content
        return new StringContent(jsonObject, Encoding.UTF8, "application/json");
    }
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`POST /xms/nexuz/api/v1/customer/profile/{profileId}`

This API can be used to create customer profile

> Body parameter

```json
{
  "additionalInfo": {},
  "code": "string",
  "emails": [
    {
      "email": "string",
      "label": "string",
      "type": "string",
      "uuid": "string",
      "verified": true
    }
  ],
  "name": "string",
  "phones": [
    {
      "country": "string",
      "countryCallingCode": "string",
      "ext": "string",
      "label": "string",
      "nationalNumber": "string",
      "phone": "string",
      "type": "string",
      "uuid": "string",
      "verified": true,
      "whatsAppId": "string"
    }
  ]
}
```

<h3 id="profile-creation-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|profileId|path|string|true|profileId|
|x-api-id|header|string|false|API Id|
|x-api-key|header|string|false|API Key|
|body|body|[NexuzCustomerUpdate](#schemanexuzcustomerupdate)|true|profileUpdate|

> Example responses

> 200 Response

<h3 id="profile-creation-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResponse_NexuzCustomerUpdate_object_](#schemaapiresponse_nexuzcustomerupdate_object_)|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

## Profile Updates

<a id="opIdupdateCustomerProfileUsingPUT"></a>

> Code samples

```shell
# You can also use wget
curl -X PUT /api.mehery.io/xms/xms/nexuz/api/v1/customer/profile/{profile_id} \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'x-api-id: string' \
  -H 'x-api-key: string' \
  -H 'x-api-key: API_KEY'

```

```http
PUT /api.mehery.io/xms/xms/nexuz/api/v1/customer/profile/{profile_id} HTTP/1.1

Content-Type: application/json
Accept: */*
x-api-id: string
x-api-key: string

```

```javascript
const inputBody = '{
  "additionalInfo": {},
  "code": "string",
  "emails": [
    {
      "email": "string",
      "label": "string",
      "type": "string",
      "uuid": "string",
      "verified": true
    }
  ],
  "name": "string",
  "phones": [
    {
      "country": "string",
      "countryCallingCode": "string",
      "ext": "string",
      "label": "string",
      "nationalNumber": "string",
      "phone": "string",
      "type": "string",
      "uuid": "string",
      "verified": true,
      "whatsAppId": "string"
    }
  ]
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*',
  'x-api-id':'string',
  'x-api-key':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/xms/nexuz/api/v1/customer/profile/{profile_id}',
{
  method: 'PUT',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': '*/*',
  'x-api-id': 'string',
  'x-api-key': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.put('/api.mehery.io/xms/xms/nexuz/api/v1/customer/profile/{profile_id}', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => '*/*',
  'x-api-id' => 'string',
  'x-api-key' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.put '/api.mehery.io/xms/xms/nexuz/api/v1/customer/profile/{profile_id}',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => '*/*',
    'x-api-id' => 'string',
    'x-api-key' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PUT','/api.mehery.io/xms/xms/nexuz/api/v1/customer/profile/{profile_id}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/xms/nexuz/api/v1/customer/profile/{profile_id}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PUT");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"*/*"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PUT", "/api.mehery.io/xms/xms/nexuz/api/v1/customer/profile/{profile_id}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    
    
    /// Make a dummy request
    public async Task MakePutRequest()
    {
      int id = 1;
      string url = "/api.mehery.io/xms/xms/nexuz/api/v1/customer/profile/{profile_id}";

      
      string json = @"{
  ""additionalInfo"": {},
  ""code"": ""string"",
  ""emails"": [
    {
      ""email"": ""string"",
      ""label"": ""string"",
      ""type"": ""string"",
      ""uuid"": ""string"",
      ""verified"": true
    }
  ],
  ""name"": ""string"",
  ""phones"": [
    {
      ""country"": ""string"",
      ""countryCallingCode"": ""string"",
      ""ext"": ""string"",
      ""label"": ""string"",
      ""nationalNumber"": ""string"",
      ""phone"": ""string"",
      ""type"": ""string"",
      ""uuid"": ""string"",
      ""verified"": true,
      ""whatsAppId"": ""string""
    }
  ]
}";
      NexuzCustomerUpdate content = JsonConvert.DeserializeObject(json);
      var result = await PutAsync(id, content, url);
      
          
    }

    /// Performs a PUT Request
    public async Task PutAsync(int id, NexuzCustomerUpdate content, string url)
    {
        //Serialize Object
        StringContent jsonContent = SerializeObject(content);

        //Execute PUT request
        HttpResponseMessage response = await Client.PutAsync(url + $"/{id}", jsonContent);

        //Return response
        return await DeserializeObject(response);
    }
    
    
    /// Serialize an object to Json
    private StringContent SerializeObject(NexuzCustomerUpdate content)
    {
        //Serialize Object
        string jsonObject = JsonConvert.SerializeObject(content);

        //Create Json UTF8 String Content
        return new StringContent(jsonObject, Encoding.UTF8, "application/json");
    }
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`PUT /xms/nexuz/api/v1/customer/profile/{profile_id}`

This API can be used to update customer profile

> Body parameter

```json
{
  "additionalInfo": {},
  "code": "string",
  "emails": [
    {
      "email": "string",
      "label": "string",
      "type": "string",
      "uuid": "string",
      "verified": true
    }
  ],
  "name": "string",
  "phones": [
    {
      "country": "string",
      "countryCallingCode": "string",
      "ext": "string",
      "label": "string",
      "nationalNumber": "string",
      "phone": "string",
      "type": "string",
      "uuid": "string",
      "verified": true,
      "whatsAppId": "string"
    }
  ]
}
```

<h3 id="profile-updates-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|profileId|path|string|true|profileId|
|x-api-id|header|string|false|API Id|
|x-api-key|header|string|false|API Key|
|body|body|[NexuzCustomerUpdate](#schemanexuzcustomerupdate)|true|profileUpdate|

> Example responses

> 200 Response

<h3 id="profile-updates-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResponse_NexuzCustomerUpdate_object_](#schemaapiresponse_nexuzcustomerupdate_object_)|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

<h1 id="messaging-apis-outbound-messages">Outbound Messages</h1>

API's to send OutBound Messages

## Create Campaign 

<a id="opIdcreateCampaignUsingPOST"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api.mehery.io/xms/api/v1/create/campaign?campaignTitle=string&templateCode=string&contactType=string \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
POST /api.mehery.io/xms/api/v1/create/campaign?campaignTitle=string&templateCode=string&contactType=string HTTP/1.1

Accept: */*
x-api-key: string
x-api-id: string

```

```javascript

const headers = {
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/api/v1/create/campaign?campaignTitle=string&templateCode=string&contactType=string',
{
  method: 'POST',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.post('/api.mehery.io/xms/api/v1/create/campaign', params={
  'campaignTitle': 'string',  'templateCode': 'string',  'contactType': 'string'
}, headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.post '/api.mehery.io/xms/api/v1/create/campaign',
  params: {
  'campaignTitle' => 'string',
'templateCode' => 'string',
'contactType' => 'string'
}, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api.mehery.io/xms/api/v1/create/campaign', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/v1/create/campaign?campaignTitle=string&templateCode=string&contactType=string");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api.mehery.io/xms/api/v1/create/campaign", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    
    /// Make a dummy request
    public async Task MakePostRequest()
    {
      string url = "/api.mehery.io/xms/api/v1/create/campaign";
      
      
      await PostAsync(null, url);
      
    }

    /// Performs a POST Request
    public async Task PostAsync(undefined content, string url)
    {
        //Serialize Object
        StringContent jsonContent = SerializeObject(content);

        //Execute POST request
        HttpResponseMessage response = await Client.PostAsync(url, jsonContent);
    }
    
    
    
    /// Serialize an object to Json
    private StringContent SerializeObject(undefined content)
    {
        //Serialize Object
        string jsonObject = JsonConvert.SerializeObject(content);

        //Create Json UTF8 String Content
        return new StringContent(jsonObject, Encoding.UTF8, "application/json");
    }
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`POST /api/v1/create/campaign`

${swagger.OutboundApiV1.createCampaign.description}

<h3 id="create-campaign--parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|campaignTitle|query|string|true|campaignTitle|
|templateCode|query|string|true|templateCode|
|campaignMode|query|string|false|campaignMode|
|contactType|query|string|true|contactType|
|channelId|query|string|false|channelId|
|resendType|query|string|false|resendType|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|

#### Enumerated Values

|Parameter|Value|
|---|---|
|campaignMode|AGENT|
|campaignMode|BOT|
|campaignMode|DEFAULT|

> Example responses

> 200 Response

<h3 id="create-campaign--responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResponse_CampaignDto_object_](#schemaapiresponse_campaigndto_object_)|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

## Send Message

<a id="opIdsendMessageUsingPOST_2"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api.mehery.io/xms/api/v1/message/send \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
POST /api.mehery.io/xms/api/v1/message/send HTTP/1.1

Content-Type: application/json
Accept: */*
x-api-key: string
x-api-id: string

```

```javascript
const inputBody = '{
  "activity": {
    "activityId": "string"
  },
  "attachments": [
    {
      "attachmentId": "23m234233232323",
      "drive": "Drive02",
      "mediaCaption": "Transaction Receipt",
      "mediaCode": "ABC_PROMO",
      "mediaId": "23m234233232323",
      "mediaIdExt": "23m234233232323ext",
      "mediaIdInline": "23m234233232323inline",
      "mediaMimeType": "image/png",
      "mediaName": "TransactionReceipt.pdf",
      "mediaSize": 245000,
      "mediaSrc": "https://client.service.com/docs/media/12.png",
      "mediaSubType": "IMAGE",
      "mediaTemplate": "Hi <b>John</b>, this is your <i>image</i>",
      "mediaTemplateStyle": "background-color:white;width:400px;min-height:200px",
      "mediaType": "IMAGE",
      "mediaURL": "https://client.service.com/docs/media/12.png"
    }
  ],
  "audio": {
    "caption": "your-video-caption",
    "filename": "your-video-caption",
    "link": "http(s)://the-url"
  },
  "campaignId": "campaignId",
  "channelId": "91SERVICENUMBER",
  "contacts": [
    {
      "addresses": [
        {
          "city": "Menlo Park",
          "country": "United States",
          "country_code": "us",
          "state": "CA",
          "street": "1 Hacker Way",
          "type": "HOME",
          "zip": 94025
        }
      ],
      "birthday": "string",
      "emails": [
        {
          "email": "test@whatsapp.com",
          "type": "WORK"
        }
      ],
      "ims": [
        {
          "service": "FACEBOOK",
          "userid": "https://www.facebook.com"
        }
      ],
      "name": {
        "first_name": "John",
        "formatted_name": "John Smith",
        "last_name": "Smith"
      },
      "org": {
        "company": "WhatsApp",
        "department": "Design",
        "title": "Manager"
      },
      "phones": [
        {
          "phone": "+1 (940) 555-1234",
          "type": "HOME",
          "wa_id": 16505551234
        }
      ],
      "urls": [
        {
          "type": "WORK",
          "url": "https://www.facebook.com"
        }
      ]
    }
  ],
  "document": {
    "caption": "your-video-caption",
    "filename": "your-video-caption",
    "link": "http(s)://the-url"
  },
  "image": {
    "caption": "your-video-caption",
    "filename": "your-video-caption",
    "link": "http(s)://the-url"
  },
  "location": {
    "address": "1 Hacker Way, Menlo Park, CA, 94025",
    "latitude": 12.90909,
    "longitude": 6.90808,
    "name": "Main Building",
    "url": "Location URL"
  },
  "mask": false,
  "messageIdResend": "gBEGkYiEB1VXAglK1ZEqA1YKPrU",
  "options": {
    "buttonDisplayScheme": "auto",
    "buttons": [
      {
        "action": "NAVIGATE",
        "code": "occupation",
        "desc": "What occupation you have",
        "label": "Occupation",
        "name": "string",
        "params": {
          "countryCode": "string"
        },
        "phone": "+91 9988776655",
        "shorturl": "http://url",
        "type": "QUICK_REPLY",
        "uid": 806799978207096,
        "url": "http://url",
        "variable": "data.var_1"
      }
    ],
    "style": "string"
  },
  "push": {},
  "referral": {
    "body": "string",
    "bulkId": "string",
    "channelId": "string",
    "imageUrl": "string",
    "info": {},
    "mediaCaption": "string",
    "mediaName": "string",
    "mediaType": "string",
    "mediaUrl": "string",
    "messageId": "string",
    "messageIdExt": "string",
    "sessionId": "string",
    "sourceCategory": "campaign",
    "sourceId": "string",
    "sourceType": "feedback",
    "sourceUrl": "string",
    "templateCode": "string",
    "thumbUrl": "string",
    "title": "string"
  },
  "style": {},
  "template": {
    "code": "FEEDBACK",
    "data": {
      "amount": 10,
      "currency": "INR"
    },
    "id": "60d236c6142e53561cb7716c",
    "lang": "en_US",
    "linked": "string"
  },
  "text": {
    "body": "your-text-message-content",
    "subject": "Email Subject"
  },
  "timeout": {
    "delivery": 0,
    "read": 0,
    "reply": 0
  },
  "to": {
    "contactId": "string",
    "email": "string",
    "filter": {},
    "name": "string",
    "phone": "string"
  },
  "toBcc": [
    "string"
  ],
  "toCc": [
    "string"
  ],
  "toRecipients": [
    "string"
  ],
  "type": "text",
  "video": {
    "caption": "your-video-caption",
    "filename": "your-video-caption",
    "link": "http(s)://the-url"
  }
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/api/v1/message/send',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.post('/api.mehery.io/xms/api/v1/message/send', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.post '/api.mehery.io/xms/api/v1/message/send',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api.mehery.io/xms/api/v1/message/send', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/v1/message/send");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api.mehery.io/xms/api/v1/message/send", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    
    /// Make a dummy request
    public async Task MakePostRequest()
    {
      string url = "/api.mehery.io/xms/api/v1/message/send";
      
      string json = @"{
  ""activity"": {
    ""activityId"": ""string""
  },
  ""attachments"": [
    {
      ""attachmentId"": ""23m234233232323"",
      ""drive"": ""Drive02"",
      ""mediaCaption"": ""Transaction Receipt"",
      ""mediaCode"": ""ABC_PROMO"",
      ""mediaId"": ""23m234233232323"",
      ""mediaIdExt"": ""23m234233232323ext"",
      ""mediaIdInline"": ""23m234233232323inline"",
      ""mediaMimeType"": ""image/png"",
      ""mediaName"": ""TransactionReceipt.pdf"",
      ""mediaSize"": 245000,
      ""mediaSrc"": ""https://client.service.com/docs/media/12.png"",
      ""mediaSubType"": ""IMAGE"",
      ""mediaTemplate"": ""Hi <b>John</b>, this is your <i>image</i>"",
      ""mediaTemplateStyle"": ""background-color:white;width:400px;min-height:200px"",
      ""mediaType"": ""IMAGE"",
      ""mediaURL"": ""https://client.service.com/docs/media/12.png""
    }
  ],
  ""audio"": {
    ""caption"": ""your-video-caption"",
    ""filename"": ""your-video-caption"",
    ""link"": ""http(s)://the-url""
  },
  ""campaignId"": ""campaignId"",
  ""channelId"": ""91SERVICENUMBER"",
  ""contacts"": [
    {
      ""addresses"": [
        {
          ""city"": ""Menlo Park"",
          ""country"": ""United States"",
          ""country_code"": ""us"",
          ""state"": ""CA"",
          ""street"": ""1 Hacker Way"",
          ""type"": ""HOME"",
          ""zip"": 94025
        }
      ],
      ""birthday"": ""string"",
      ""emails"": [
        {
          ""email"": ""test@whatsapp.com"",
          ""type"": ""WORK""
        }
      ],
      ""ims"": [
        {
          ""service"": ""FACEBOOK"",
          ""userid"": ""https://www.facebook.com""
        }
      ],
      ""name"": {
        ""first_name"": ""John"",
        ""formatted_name"": ""John Smith"",
        ""last_name"": ""Smith""
      },
      ""org"": {
        ""company"": ""WhatsApp"",
        ""department"": ""Design"",
        ""title"": ""Manager""
      },
      ""phones"": [
        {
          ""phone"": ""+1 (940) 555-1234"",
          ""type"": ""HOME"",
          ""wa_id"": 16505551234
        }
      ],
      ""urls"": [
        {
          ""type"": ""WORK"",
          ""url"": ""https://www.facebook.com""
        }
      ]
    }
  ],
  ""document"": {
    ""caption"": ""your-video-caption"",
    ""filename"": ""your-video-caption"",
    ""link"": ""http(s)://the-url""
  },
  ""image"": {
    ""caption"": ""your-video-caption"",
    ""filename"": ""your-video-caption"",
    ""link"": ""http(s)://the-url""
  },
  ""location"": {
    ""address"": ""1 Hacker Way, Menlo Park, CA, 94025"",
    ""latitude"": 12.90909,
    ""longitude"": 6.90808,
    ""name"": ""Main Building"",
    ""url"": ""Location URL""
  },
  ""mask"": false,
  ""messageIdResend"": ""gBEGkYiEB1VXAglK1ZEqA1YKPrU"",
  ""options"": {
    ""buttonDisplayScheme"": ""auto"",
    ""buttons"": [
      {
        ""action"": ""NAVIGATE"",
        ""code"": ""occupation"",
        ""desc"": ""What occupation you have"",
        ""label"": ""Occupation"",
        ""name"": ""string"",
        ""params"": {
          ""countryCode"": ""string""
        },
        ""phone"": ""+91 9988776655"",
        ""shorturl"": ""http://url"",
        ""type"": ""QUICK_REPLY"",
        ""uid"": 806799978207096,
        ""url"": ""http://url"",
        ""variable"": ""data.var_1""
      }
    ],
    ""style"": ""string""
  },
  ""push"": {},
  ""referral"": {
    ""body"": ""string"",
    ""bulkId"": ""string"",
    ""channelId"": ""string"",
    ""imageUrl"": ""string"",
    ""info"": {},
    ""mediaCaption"": ""string"",
    ""mediaName"": ""string"",
    ""mediaType"": ""string"",
    ""mediaUrl"": ""string"",
    ""messageId"": ""string"",
    ""messageIdExt"": ""string"",
    ""sessionId"": ""string"",
    ""sourceCategory"": ""campaign"",
    ""sourceId"": ""string"",
    ""sourceType"": ""feedback"",
    ""sourceUrl"": ""string"",
    ""templateCode"": ""string"",
    ""thumbUrl"": ""string"",
    ""title"": ""string""
  },
  ""style"": {},
  ""template"": {
    ""code"": ""FEEDBACK"",
    ""data"": {
      ""amount"": 10,
      ""currency"": ""INR""
    },
    ""id"": ""60d236c6142e53561cb7716c"",
    ""lang"": ""en_US"",
    ""linked"": ""string""
  },
  ""text"": {
    ""body"": ""your-text-message-content"",
    ""subject"": ""Email Subject""
  },
  ""timeout"": {
    ""delivery"": 0,
    ""read"": 0,
    ""reply"": 0
  },
  ""to"": {
    ""contactId"": ""string"",
    ""email"": ""string"",
    ""filter"": {},
    ""name"": ""string"",
    ""phone"": ""string""
  },
  ""toBcc"": [
    ""string""
  ],
  ""toCc"": [
    ""string""
  ],
  ""toRecipients"": [
    ""string""
  ],
  ""type"": ""text"",
  ""video"": {
    ""caption"": ""your-video-caption"",
    ""filename"": ""your-video-caption"",
    ""link"": ""http(s)://the-url""
  }
}";
      ApiOutBoundMsg content = JsonConvert.DeserializeObject(json);
      await PostAsync(content, url);
      
      
    }

    /// Performs a POST Request
    public async Task PostAsync(ApiOutBoundMsg content, string url)
    {
        //Serialize Object
        StringContent jsonContent = SerializeObject(content);

        //Execute POST request
        HttpResponseMessage response = await Client.PostAsync(url, jsonContent);
    }
    
    
    
    /// Serialize an object to Json
    private StringContent SerializeObject(ApiOutBoundMsg content)
    {
        //Serialize Object
        string jsonObject = JsonConvert.SerializeObject(content);

        //Create Json UTF8 String Content
        return new StringContent(jsonObject, Encoding.UTF8, "application/json");
    }
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`POST /api/v1/message/send`

Use the message API to send text messages, media, documents, and message templates to your customers
You can send messages by making a POST call regardless of message type. The content of the JSON message body differs for each type of message (text, image, etc.).

> Body parameter

```json
{
  "activity": {
    "activityId": "string"
  },
  "attachments": [
    {
      "attachmentId": "23m234233232323",
      "drive": "Drive02",
      "mediaCaption": "Transaction Receipt",
      "mediaCode": "ABC_PROMO",
      "mediaId": "23m234233232323",
      "mediaIdExt": "23m234233232323ext",
      "mediaIdInline": "23m234233232323inline",
      "mediaMimeType": "image/png",
      "mediaName": "TransactionReceipt.pdf",
      "mediaSize": 245000,
      "mediaSrc": "https://client.service.com/docs/media/12.png",
      "mediaSubType": "IMAGE",
      "mediaTemplate": "Hi <b>John</b>, this is your <i>image</i>",
      "mediaTemplateStyle": "background-color:white;width:400px;min-height:200px",
      "mediaType": "IMAGE",
      "mediaURL": "https://client.service.com/docs/media/12.png"
    }
  ],
  "audio": {
    "caption": "your-video-caption",
    "filename": "your-video-caption",
    "link": "http(s)://the-url"
  },
  "campaignId": "campaignId",
  "channelId": "91SERVICENUMBER",
  "contacts": [
    {
      "addresses": [
        {
          "city": "Menlo Park",
          "country": "United States",
          "country_code": "us",
          "state": "CA",
          "street": "1 Hacker Way",
          "type": "HOME",
          "zip": 94025
        }
      ],
      "birthday": "string",
      "emails": [
        {
          "email": "test@whatsapp.com",
          "type": "WORK"
        }
      ],
      "ims": [
        {
          "service": "FACEBOOK",
          "userid": "https://www.facebook.com"
        }
      ],
      "name": {
        "first_name": "John",
        "formatted_name": "John Smith",
        "last_name": "Smith"
      },
      "org": {
        "company": "WhatsApp",
        "department": "Design",
        "title": "Manager"
      },
      "phones": [
        {
          "phone": "+1 (940) 555-1234",
          "type": "HOME",
          "wa_id": 16505551234
        }
      ],
      "urls": [
        {
          "type": "WORK",
          "url": "https://www.facebook.com"
        }
      ]
    }
  ],
  "document": {
    "caption": "your-video-caption",
    "filename": "your-video-caption",
    "link": "http(s)://the-url"
  },
  "image": {
    "caption": "your-video-caption",
    "filename": "your-video-caption",
    "link": "http(s)://the-url"
  },
  "location": {
    "address": "1 Hacker Way, Menlo Park, CA, 94025",
    "latitude": 12.90909,
    "longitude": 6.90808,
    "name": "Main Building",
    "url": "Location URL"
  },
  "mask": false,
  "messageIdResend": "gBEGkYiEB1VXAglK1ZEqA1YKPrU",
  "options": {
    "buttonDisplayScheme": "auto",
    "buttons": [
      {
        "action": "NAVIGATE",
        "code": "occupation",
        "desc": "What occupation you have",
        "label": "Occupation",
        "name": "string",
        "params": {
          "countryCode": "string"
        },
        "phone": "+91 9988776655",
        "shorturl": "http://url",
        "type": "QUICK_REPLY",
        "uid": 806799978207096,
        "url": "http://url",
        "variable": "data.var_1"
      }
    ],
    "style": "string"
  },
  "push": {},
  "referral": {
    "body": "string",
    "bulkId": "string",
    "channelId": "string",
    "imageUrl": "string",
    "info": {},
    "mediaCaption": "string",
    "mediaName": "string",
    "mediaType": "string",
    "mediaUrl": "string",
    "messageId": "string",
    "messageIdExt": "string",
    "sessionId": "string",
    "sourceCategory": "campaign",
    "sourceId": "string",
    "sourceType": "feedback",
    "sourceUrl": "string",
    "templateCode": "string",
    "thumbUrl": "string",
    "title": "string"
  },
  "style": {},
  "template": {
    "code": "FEEDBACK",
    "data": {
      "amount": 10,
      "currency": "INR"
    },
    "id": "60d236c6142e53561cb7716c",
    "lang": "en_US",
    "linked": "string"
  },
  "text": {
    "body": "your-text-message-content",
    "subject": "Email Subject"
  },
  "timeout": {
    "delivery": 0,
    "read": 0,
    "reply": 0
  },
  "to": {
    "contactId": "string",
    "email": "string",
    "filter": {},
    "name": "string",
    "phone": "string"
  },
  "toBcc": [
    "string"
  ],
  "toCc": [
    "string"
  ],
  "toRecipients": [
    "string"
  ],
  "type": "text",
  "video": {
    "caption": "your-video-caption",
    "filename": "your-video-caption",
    "link": "http(s)://the-url"
  }
}
```

<h3 id="send-message-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|
|body|body|[ApiOutBoundMsg](#schemaapioutboundmsg)|true|message|

> Example responses

> 200 Response

<h3 id="send-message-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResponse_OutBoundReciept_object_](#schemaapiresponse_outboundreciept_object_)|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

## View Campaign 

<a id="opIdviewCampaignUsingGET"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api.mehery.io/xms/api/v1/view/campaign \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
GET /api.mehery.io/xms/api/v1/view/campaign HTTP/1.1

Accept: */*
x-api-key: string
x-api-id: string

```

```javascript

const headers = {
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/api/v1/view/campaign',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.get('/api.mehery.io/xms/api/v1/view/campaign', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.get '/api.mehery.io/xms/api/v1/view/campaign',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api.mehery.io/xms/api/v1/view/campaign', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/v1/view/campaign");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api.mehery.io/xms/api/v1/view/campaign", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    /// Make a dummy request
    public async Task MakeGetRequest()
    {
      string url = "/api.mehery.io/xms/api/v1/view/campaign";
      var result = await GetAsync(url);
    }

    /// Performs a GET Request
    public async Task GetAsync(string url)
    {
        //Start the request
        HttpResponseMessage response = await Client.GetAsync(url);

        //Validate result
        response.EnsureSuccessStatusCode();

    }
    
    
    
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`GET /api/v1/view/campaign`

${swagger.OutboundApiV1.viewCampaign.description}

<h3 id="view-campaign--parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|campaignTitle|query|string|false|campaignTitle|
|templateCode|query|string|false|templateCode|
|campaignMode|query|string|false|campaignMode|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|

#### Enumerated Values

|Parameter|Value|
|---|---|
|campaignMode|AGENT|
|campaignMode|BOT|
|campaignMode|DEFAULT|

> Example responses

> 200 Response

<h3 id="view-campaign--responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResponse_CampaignDto_object_](#schemaapiresponse_campaigndto_object_)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

<h1 id="messaging-apis-session-management">Session Management</h1>

Session API can be used:
* to fetch all session messages.
A session usually starts with first messages and stays active for 24 hours by default.

## Session Close

<a id="opIdsessionCloseUsingPOST"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api.mehery.io/xms/api/v1/session/close \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
POST /api.mehery.io/xms/api/v1/session/close HTTP/1.1

Content-Type: application/json
Accept: */*
x-api-key: string
x-api-id: string

```

```javascript
const inputBody = '{
  "sessionId": "61f3810a02e14c0877fc1a32"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/api/v1/session/close',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.post('/api.mehery.io/xms/api/v1/session/close', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.post '/api.mehery.io/xms/api/v1/session/close',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api.mehery.io/xms/api/v1/session/close', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/v1/session/close");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api.mehery.io/xms/api/v1/session/close", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    
    /// Make a dummy request
    public async Task MakePostRequest()
    {
      string url = "/api.mehery.io/xms/api/v1/session/close";
      
      string json = @"{
  ""sessionId"": ""61f3810a02e14c0877fc1a32""
}";
      SessionStatusClose content = JsonConvert.DeserializeObject(json);
      await PostAsync(content, url);
      
      
    }

    /// Performs a POST Request
    public async Task PostAsync(SessionStatusClose content, string url)
    {
        //Serialize Object
        StringContent jsonContent = SerializeObject(content);

        //Execute POST request
        HttpResponseMessage response = await Client.PostAsync(url, jsonContent);
    }
    
    
    
    /// Serialize an object to Json
    private StringContent SerializeObject(SessionStatusClose content)
    {
        //Serialize Object
        string jsonObject = JsonConvert.SerializeObject(content);

        //Create Json UTF8 String Content
        return new StringContent(jsonObject, Encoding.UTF8, "application/json");
    }
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`POST /api/v1/session/close`

Close the active session	

> Body parameter

```json
{
  "sessionId": "61f3810a02e14c0877fc1a32"
}
```

<h3 id="session-close-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|
|body|body|[SessionStatusClose](#schemasessionstatusclose)|true|req|

> Example responses

> 200 Response

<h3 id="session-close-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResultsMetaCompactResponse_InBoundEvent_object_](#schemaapiresultsmetacompactresponse_inboundevent_object_)|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

## Session Messages

<a id="opIdgetSessionMessagesPostUsingPOST"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api.mehery.io/xms/api/v1/session/messages \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
POST /api.mehery.io/xms/api/v1/session/messages HTTP/1.1

Content-Type: application/json
Accept: */*
x-api-key: string
x-api-id: string

```

```javascript
const inputBody = '{
  "sessionId": "61f3810a02e14c0877fc1a32"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/api/v1/session/messages',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.post('/api.mehery.io/xms/api/v1/session/messages', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.post '/api.mehery.io/xms/api/v1/session/messages',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api.mehery.io/xms/api/v1/session/messages', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/v1/session/messages");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api.mehery.io/xms/api/v1/session/messages", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    
    /// Make a dummy request
    public async Task MakePostRequest()
    {
      string url = "/api.mehery.io/xms/api/v1/session/messages";
      
      string json = @"{
  ""sessionId"": ""61f3810a02e14c0877fc1a32""
}";
      SessionStatusClose content = JsonConvert.DeserializeObject(json);
      await PostAsync(content, url);
      
      
    }

    /// Performs a POST Request
    public async Task PostAsync(SessionStatusClose content, string url)
    {
        //Serialize Object
        StringContent jsonContent = SerializeObject(content);

        //Execute POST request
        HttpResponseMessage response = await Client.PostAsync(url, jsonContent);
    }
    
    
    
    /// Serialize an object to Json
    private StringContent SerializeObject(SessionStatusClose content)
    {
        //Serialize Object
        string jsonObject = JsonConvert.SerializeObject(content);

        //Create Json UTF8 String Content
        return new StringContent(jsonObject, Encoding.UTF8, "application/json");
    }
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`POST /api/v1/session/messages`

use this api to fetch list of all messages for sessionId.
you can get _sessionId_ from inbound message body

> Body parameter

```json
{
  "sessionId": "61f3810a02e14c0877fc1a32"
}
```

<h3 id="session-messages-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|
|body|body|[SessionStatusClose](#schemasessionstatusclose)|true|req|

> Example responses

> 200 Response

<h3 id="session-messages-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResultsMetaCompactResponse_ChatMessageDTO_object_](#schemaapiresultsmetacompactresponse_chatmessagedto_object_)|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

## Session Resolve

<a id="opIdsessionResolveUsingPOST"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api.mehery.io/xms/api/v1/session/resolve \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
POST /api.mehery.io/xms/api/v1/session/resolve HTTP/1.1

Content-Type: application/json
Accept: */*
x-api-key: string
x-api-id: string

```

```javascript
const inputBody = '{
  "sessionId": "61f3810a02e14c0877fc1a32"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/api/v1/session/resolve',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.post('/api.mehery.io/xms/api/v1/session/resolve', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.post '/api.mehery.io/xms/api/v1/session/resolve',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api.mehery.io/xms/api/v1/session/resolve', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/v1/session/resolve");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api.mehery.io/xms/api/v1/session/resolve", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    
    /// Make a dummy request
    public async Task MakePostRequest()
    {
      string url = "/api.mehery.io/xms/api/v1/session/resolve";
      
      string json = @"{
  ""sessionId"": ""61f3810a02e14c0877fc1a32""
}";
      SessionStatusClose content = JsonConvert.DeserializeObject(json);
      await PostAsync(content, url);
      
      
    }

    /// Performs a POST Request
    public async Task PostAsync(SessionStatusClose content, string url)
    {
        //Serialize Object
        StringContent jsonContent = SerializeObject(content);

        //Execute POST request
        HttpResponseMessage response = await Client.PostAsync(url, jsonContent);
    }
    
    
    
    /// Serialize an object to Json
    private StringContent SerializeObject(SessionStatusClose content)
    {
        //Serialize Object
        string jsonObject = JsonConvert.SerializeObject(content);

        //Create Json UTF8 String Content
        return new StringContent(jsonObject, Encoding.UTF8, "application/json");
    }
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`POST /api/v1/session/resolve`

Resolve the active session, will leave the scope of closing session to end user	

> Body parameter

```json
{
  "sessionId": "61f3810a02e14c0877fc1a32"
}
```

<h3 id="session-resolve-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|
|body|body|[SessionStatusClose](#schemasessionstatusclose)|true|req|

> Example responses

> 200 Response

<h3 id="session-resolve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResultsMetaCompactResponse_InBoundEvent_object_](#schemaapiresultsmetacompactresponse_inboundevent_object_)|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

## Session Routing

<a id="opIdsessionRoutingUsingPOST_1"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api.mehery.io/xms/api/v1/session/routing \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'x-api-key: string' \
  -H 'x-api-id: string' \
  -H 'x-api-key: API_KEY'

```

```http
POST /api.mehery.io/xms/api/v1/session/routing HTTP/1.1

Content-Type: application/json
Accept: */*
x-api-key: string
x-api-id: string

```

```javascript
const inputBody = '{
  "agent": "external_bot",
  "note": "This small note briefing conversation so far",
  "params": {},
  "queue": "external_bot",
  "sessionId": "61f3810a02e14c0877fc1a32",
  "skills": [
    "dental",
    "ortho"
  ],
  "team": "external_bot"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*',
  'x-api-key':'string',
  'x-api-id':'string',
  'x-api-key':'API_KEY'
};

fetch('/api.mehery.io/xms/api/v1/session/routing',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': '*/*',
  'x-api-key': 'string',
  'x-api-id': 'string',
  'x-api-key': 'API_KEY'
}

r = requests.post('/api.mehery.io/xms/api/v1/session/routing', headers = headers)

print(r.json())

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => '*/*',
  'x-api-key' => 'string',
  'x-api-id' => 'string',
  'x-api-key' => 'API_KEY'
}

result = RestClient.post '/api.mehery.io/xms/api/v1/session/routing',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => '*/*',
    'x-api-key' => 'string',
    'x-api-id' => 'string',
    'x-api-key' => 'API_KEY',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api.mehery.io/xms/api/v1/session/routing', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api.mehery.io/xms/api/v1/session/routing");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"*/*"},
        "x-api-key": []string{"string"},
        "x-api-id": []string{"string"},
        "x-api-key": []string{"API_KEY"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api.mehery.io/xms/api/v1/session/routing", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

/// <<summary>>
/// Example of Http Client
/// <</summary>>
public class HttpExample
{
    private HttpClient Client { get; set; }

    /// <<summary>>
    /// Setup http client
    /// <</summary>>
    public HttpExample()
    {
      Client = new HttpClient();
    }
    
    
    /// Make a dummy request
    public async Task MakePostRequest()
    {
      string url = "/api.mehery.io/xms/api/v1/session/routing";
      
      string json = @"{
  ""agent"": ""external_bot"",
  ""note"": ""This small note briefing conversation so far"",
  ""params"": {},
  ""queue"": ""external_bot"",
  ""sessionId"": ""61f3810a02e14c0877fc1a32"",
  ""skills"": [
    ""dental"",
    ""ortho""
  ],
  ""team"": ""external_bot""
}";
      SessionQueueAssignment content = JsonConvert.DeserializeObject(json);
      await PostAsync(content, url);
      
      
    }

    /// Performs a POST Request
    public async Task PostAsync(SessionQueueAssignment content, string url)
    {
        //Serialize Object
        StringContent jsonContent = SerializeObject(content);

        //Execute POST request
        HttpResponseMessage response = await Client.PostAsync(url, jsonContent);
    }
    
    
    
    /// Serialize an object to Json
    private StringContent SerializeObject(SessionQueueAssignment content)
    {
        //Serialize Object
        string jsonObject = JsonConvert.SerializeObject(content);

        //Create Json UTF8 String Content
        return new StringContent(jsonObject, Encoding.UTF8, "application/json");
    }
    
    /// Deserialize object from request response
    private async Task DeserializeObject(HttpResponseMessage response)
    {
        //Read body 
        string responseBody = await response.Content.ReadAsStringAsync();

        //Deserialize Body to object
        var result = JsonConvert.DeserializeObject(responseBody);
    }
}

```

`POST /api/v1/session/routing`

Assign session to different queue, all the future inbound messages will be sent to this queue	

> Body parameter

```json
{
  "agent": "external_bot",
  "note": "This small note briefing conversation so far",
  "params": {},
  "queue": "external_bot",
  "sessionId": "61f3810a02e14c0877fc1a32",
  "skills": [
    "dental",
    "ortho"
  ],
  "team": "external_bot"
}
```

<h3 id="session-routing-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|x-api-key|header|string|false|API Key|
|x-api-id|header|string|false|API Id|
|body|body|[SessionQueueAssignment](#schemasessionqueueassignment)|true|req|

> Example responses

> 200 Response

<h3 id="session-routing-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ApiResultsMetaCompactResponse_InBoundEvent_object_](#schemaapiresultsmetacompactresponse_inboundevent_object_)|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Unauthorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
X_API_KEY
</aside>

# Schemas

<h2 id="tocS_ApiFieldError">ApiFieldError</h2>
<!-- backwards compatibility -->
<a id="schemaapifielderror"></a>
<a id="schema_ApiFieldError"></a>
<a id="tocSapifielderror"></a>
<a id="tocsapifielderror"></a>

```json
{
  "body": {},
  "code": "string",
  "codeKey": "string",
  "codes": [
    "string"
  ],
  "description": "string",
  "descriptionKey": "string",
  "field": "string",
  "obzect": "string",
  "possibleValues": [
    {}
  ],
  "traceId": "string"
}

```

ApiFieldError

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|body|object|true|none|none|
|code|string|true|none|none|
|codeKey|string|true|none|none|
|codes|[string]|true|none|none|
|description|string|true|none|none|
|descriptionKey|string|true|none|none|
|field|string|true|none|none|
|obzect|string|true|none|none|
|possibleValues|[object]|true|none|none|
|traceId|string|true|none|none|

<h2 id="tocS_ApiOutBoundMsg">ApiOutBoundMsg</h2>
<!-- backwards compatibility -->
<a id="schemaapioutboundmsg"></a>
<a id="schema_ApiOutBoundMsg"></a>
<a id="tocSapioutboundmsg"></a>
<a id="tocsapioutboundmsg"></a>

```json
{
  "activity": {
    "activityId": "string"
  },
  "attachments": [
    {
      "attachmentId": "23m234233232323",
      "drive": "Drive02",
      "mediaCaption": "Transaction Receipt",
      "mediaCode": "ABC_PROMO",
      "mediaId": "23m234233232323",
      "mediaIdExt": "23m234233232323ext",
      "mediaIdInline": "23m234233232323inline",
      "mediaMimeType": "image/png",
      "mediaName": "TransactionReceipt.pdf",
      "mediaSize": 245000,
      "mediaSrc": "https://client.service.com/docs/media/12.png",
      "mediaSubType": "IMAGE",
      "mediaTemplate": "Hi <b>John</b>, this is your <i>image</i>",
      "mediaTemplateStyle": "background-color:white;width:400px;min-height:200px",
      "mediaType": "IMAGE",
      "mediaURL": "https://client.service.com/docs/media/12.png"
    }
  ],
  "audio": {
    "caption": "your-video-caption",
    "filename": "your-video-caption",
    "link": "http(s)://the-url"
  },
  "campaignId": "campaignId",
  "channelId": "91SERVICENUMBER",
  "contacts": [
    {
      "addresses": [
        {
          "city": "Menlo Park",
          "country": "United States",
          "country_code": "us",
          "state": "CA",
          "street": "1 Hacker Way",
          "type": "HOME",
          "zip": 94025
        }
      ],
      "birthday": "string",
      "emails": [
        {
          "email": "test@whatsapp.com",
          "type": "WORK"
        }
      ],
      "ims": [
        {
          "service": "FACEBOOK",
          "userid": "https://www.facebook.com"
        }
      ],
      "name": {
        "first_name": "John",
        "formatted_name": "John Smith",
        "last_name": "Smith"
      },
      "org": {
        "company": "WhatsApp",
        "department": "Design",
        "title": "Manager"
      },
      "phones": [
        {
          "phone": "+1 (940) 555-1234",
          "type": "HOME",
          "wa_id": 16505551234
        }
      ],
      "urls": [
        {
          "type": "WORK",
          "url": "https://www.facebook.com"
        }
      ]
    }
  ],
  "document": {
    "caption": "your-video-caption",
    "filename": "your-video-caption",
    "link": "http(s)://the-url"
  },
  "image": {
    "caption": "your-video-caption",
    "filename": "your-video-caption",
    "link": "http(s)://the-url"
  },
  "location": {
    "address": "1 Hacker Way, Menlo Park, CA, 94025",
    "latitude": 12.90909,
    "longitude": 6.90808,
    "name": "Main Building",
    "url": "Location URL"
  },
  "mask": false,
  "messageIdResend": "gBEGkYiEB1VXAglK1ZEqA1YKPrU",
  "options": {
    "buttonDisplayScheme": "auto",
    "buttons": [
      {
        "action": "NAVIGATE",
        "code": "occupation",
        "desc": "What occupation you have",
        "label": "Occupation",
        "name": "string",
        "params": {
          "countryCode": "string"
        },
        "phone": "+91 9988776655",
        "shorturl": "http://url",
        "type": "QUICK_REPLY",
        "uid": 806799978207096,
        "url": "http://url",
        "variable": "data.var_1"
      }
    ],
    "style": "string"
  },
  "push": {},
  "referral": {
    "body": "string",
    "bulkId": "string",
    "channelId": "string",
    "imageUrl": "string",
    "info": {},
    "mediaCaption": "string",
    "mediaName": "string",
    "mediaType": "string",
    "mediaUrl": "string",
    "messageId": "string",
    "messageIdExt": "string",
    "sessionId": "string",
    "sourceCategory": "campaign",
    "sourceId": "string",
    "sourceType": "feedback",
    "sourceUrl": "string",
    "templateCode": "string",
    "thumbUrl": "string",
    "title": "string"
  },
  "style": {},
  "template": {
    "code": "FEEDBACK",
    "data": {
      "amount": 10,
      "currency": "INR"
    },
    "id": "60d236c6142e53561cb7716c",
    "lang": "en_US",
    "linked": "string"
  },
  "text": {
    "body": "your-text-message-content",
    "subject": "Email Subject"
  },
  "timeout": {
    "delivery": 0,
    "read": 0,
    "reply": 0
  },
  "to": {
    "contactId": "string",
    "email": "string",
    "filter": {},
    "name": "string",
    "phone": "string"
  },
  "toBcc": [
    "string"
  ],
  "toCc": [
    "string"
  ],
  "toRecipients": [
    "string"
  ],
  "type": "text",
  "video": {
    "caption": "your-video-caption",
    "filename": "your-video-caption",
    "link": "http(s)://the-url"
  }
}

```

ApiOutBoundMsg

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|activity|[OutBoundMsgActivity](#schemaoutboundmsgactivity)|false|none|none|
|attachments|[[Attachment](#schemaattachment)]|false|none|none|
|audio|[OutBoundMsgMedia](#schemaoutboundmsgmedia)|false|none|none|
|campaignId|string|false|none|campaign|
|channelId|string|true|none|The ID that identifies the channel over which the message should be sent.|
|contacts|[[CommonMsgContactCard](#schemacommonmsgcontactcard)]|true|none|none|
|document|[OutBoundMsgMedia](#schemaoutboundmsgmedia)|false|none|none|
|image|[OutBoundMsgMedia](#schemaoutboundmsgmedia)|false|none|none|
|location|[CommonMsgLocation](#schemacommonmsglocation)|true|none|none|
|mask|boolean|true|none|Mask the outgoing message data|
|messageIdResend|string|false|none|Messsage to be resent|
|options|[CommonMsgOptions](#schemacommonmsgoptions)|false|none|none|
|push|object|false|none|none|
|referral|[MessageReferral](#schemamessagereferral)|false|none|none|
|style|object|false|none|none|
|template|[CommonTemplateMeta](#schemacommontemplatemeta)|false|none|none|
|text|[OutBoundMsgText](#schemaoutboundmsgtext)|false|none|none|
|timeout|[MessageTimeout](#schemamessagetimeout)|false|none|none|
|to|[OutBoundContact](#schemaoutboundcontact)|true|none|none|
|toBcc|[string]|false|none|Optional email BCC recipients (email channels only)|
|toCc|[string]|false|none|Optional email CC recipients (email channels only)|
|toRecipients|[string]|false|none|Optional email To recipients (email channels only)|
|type|string|true|none|message-type|
|video|[OutBoundMsgMedia](#schemaoutboundmsgmedia)|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|campaignId|Represents the details associated with a specific campaign|
|type|audio|
|type|document|
|type|image|
|type|location|
|type|system|
|type|text|
|type|video|
|type|voice|
|type|contacts|
|type|template|
|type|optin|
|type|optout|

<h2 id="tocS_ApiPagination">ApiPagination</h2>
<!-- backwards compatibility -->
<a id="schemaapipagination"></a>
<a id="schema_ApiPagination"></a>
<a id="tocSapipagination"></a>
<a id="tocsapipagination"></a>

```json
{
  "lastPage": 0,
  "nextPageUrl": "string",
  "pageNo": 0,
  "pageSize": 0,
  "prevPageUrl": "string",
  "sortBy": "string",
  "sortDir": "string",
  "total": 0
}

```

ApiPagination

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|lastPage|integer(int64)|true|none|none|
|nextPageUrl|string|true|none|none|
|pageNo|integer(int32)|true|none|none|
|pageSize|integer(int32)|true|none|none|
|prevPageUrl|string|true|none|none|
|sortBy|string|true|none|none|
|sortDir|string|true|none|none|
|total|integer(int64)|true|none|none|

<h2 id="tocS_ApprovedChannels">ApprovedChannels</h2>
<!-- backwards compatibility -->
<a id="schemaapprovedchannels"></a>
<a id="schema_ApprovedChannels"></a>
<a id="tocSapprovedchannels"></a>
<a id="tocsapprovedchannels"></a>

```json
{
  "channelId": "string",
  "status": "string",
  "templateId": "string"
}

```

ApprovedChannels

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|channelId|string|true|none|none|
|status|string|true|none|none|
|templateId|string|true|none|none|

<h2 id="tocS_Attachment">Attachment</h2>
<!-- backwards compatibility -->
<a id="schemaattachment"></a>
<a id="schema_Attachment"></a>
<a id="tocSattachment"></a>
<a id="tocsattachment"></a>

```json
{
  "attachmentId": "23m234233232323",
  "drive": "Drive02",
  "mediaCaption": "Transaction Receipt",
  "mediaCode": "ABC_PROMO",
  "mediaId": "23m234233232323",
  "mediaIdExt": "23m234233232323ext",
  "mediaIdInline": "23m234233232323inline",
  "mediaMimeType": "image/png",
  "mediaName": "TransactionReceipt.pdf",
  "mediaSize": 245000,
  "mediaSrc": "https://client.service.com/docs/media/12.png",
  "mediaSubType": "IMAGE",
  "mediaTemplate": "Hi <b>John</b>, this is your <i>image</i>",
  "mediaTemplateStyle": "background-color:white;width:400px;min-height:200px",
  "mediaType": "IMAGE",
  "mediaURL": "https://client.service.com/docs/media/12.png"
}

```

Attachment

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|attachmentId|string|true|none|Unique Attachment Id|
|drive|string|true|none|Drive Code|
|mediaCaption|string|true|none|Media Caption|
|mediaCode|string|true|none|QuickMedia Code|
|mediaId|string|true|none|Media ID generated by Service|
|mediaIdExt|string|true|none|Media ID generated by Channel|
|mediaIdInline|string|true|none|Media ID used by Message for inline/part of body content|
|mediaMimeType|string|true|none|Mime Type|
|mediaName|string|true|none|File Name|
|mediaSize|integer(int64)|true|none|File size in bytes|
|mediaSrc|string|true|none|Media URL generated by Channel|
|mediaSubType|string|true|none|Media SubType Type|
|mediaTemplate|string|true|none|Media Template|
|mediaTemplateStyle|string|true|none|Media Template Wrapper|
|mediaType|string|true|none|Media Type|
|mediaURL|string|true|none|Media URL generated by Service|

#### Enumerated Values

|Property|Value|
|---|---|
|mediaSubType|STORY_MENTION|
|mediaSubType|SHARE|
|mediaSubType|bg_voice etc|
|mediaType|IMAGE|
|mediaType|DOCUMENT|
|mediaType|TEXT|
|mediaType|PDF|
|mediaType|VIDEO|
|mediaType|URL|
|mediaType|AUDIO|

<h2 id="tocS_BasicExternalTemplate">BasicExternalTemplate</h2>
<!-- backwards compatibility -->
<a id="schemabasicexternaltemplate"></a>
<a id="schema_BasicExternalTemplate"></a>
<a id="tocSbasicexternaltemplate"></a>
<a id="tocsbasicexternaltemplate"></a>

```json
{
  "code": "string",
  "template": {},
  "varMap": {}
}

```

BasicExternalTemplate

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|code|string|true|none|none|
|template|object|true|none|none|
|varMap|object|true|none|none|

<h2 id="tocS_CampaignDto">CampaignDto</h2>
<!-- backwards compatibility -->
<a id="schemacampaigndto"></a>
<a id="schema_CampaignDto"></a>
<a id="tocScampaigndto"></a>
<a id="tocscampaigndto"></a>

```json
{
  "campaignId": "string",
  "campaignMode": {},
  "campaignTitle": "string",
  "channelId": "string",
  "contactType": "string",
  "resendType": "string",
  "templateCode": "string"
}

```

CampaignDto

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|campaignId|string|true|none|none|
|campaignMode|[Enum](#schemaenum)|true|none|none|
|campaignTitle|string|true|none|none|
|channelId|string|true|none|none|
|contactType|string|true|none|none|
|resendType|string|true|none|none|
|templateCode|string|true|none|none|

<h2 id="tocS_ChatMessageDTO">ChatMessageDTO</h2>
<!-- backwards compatibility -->
<a id="schemachatmessagedto"></a>
<a id="schema_ChatMessageDTO"></a>
<a id="tocSchatmessagedto"></a>
<a id="tocschatmessagedto"></a>

```json
{
  "action": "string",
  "attachments": [
    {
      "attachmentId": "23m234233232323",
      "drive": "Drive02",
      "mediaCaption": "Transaction Receipt",
      "mediaCode": "ABC_PROMO",
      "mediaId": "23m234233232323",
      "mediaIdExt": "23m234233232323ext",
      "mediaIdInline": "23m234233232323inline",
      "mediaMimeType": "image/png",
      "mediaName": "TransactionReceipt.pdf",
      "mediaSize": 245000,
      "mediaSrc": "https://client.service.com/docs/media/12.png",
      "mediaSubType": "IMAGE",
      "mediaTemplate": "Hi <b>John</b>, this is your <i>image</i>",
      "mediaTemplateStyle": "background-color:white;width:400px;min-height:200px",
      "mediaType": "IMAGE",
      "mediaURL": "https://client.service.com/docs/media/12.png"
    }
  ],
  "bulkSessionId": "string",
  "call": {
    "agentId": "string",
    "direction": "string",
    "duration": 0,
    "endStamp": 0,
    "event": "string",
    "id": "string",
    "sdpType": "string",
    "status": "string",
    "timestamp": 0
  },
  "contact": {
    "channelType": "string",
    "contactId": "wa919876543210",
    "contactType": "string",
    "country": "string",
    "createdBy": "string",
    "createdStamp": 0,
    "csid": "string",
    "email": "John.Doe@company.co",
    "emailVerified": true,
    "filters": [
      {
        "property1": {},
        "property2": {}
      }
    ],
    "firstInBoundStamp": 0,
    "firstOutBoundStamp": 0,
    "keymap": [
      {
        "property1": "string",
        "property2": "string"
      }
    ],
    "labelId": [
      "string"
    ],
    "lane": "string",
    "lastInBoundStamp": 0,
    "lastOptInStamp": 0,
    "lastOutBoundStamp": 0,
    "lastPushStamp": 0,
    "lastReplyStamp": 0,
    "name": "John Doe",
    "phone": 919876543210,
    "phoneVerified": true,
    "prefix": "string",
    "profile": {
      "code": "string",
      "contactId": "string",
      "email": "string",
      "id": "string",
      "labels": [
        {
          "format": "MM/DD/YY",
          "key": "CUSTOMER_TYPE",
          "name": "Customer Type",
          "type": "TEXT",
          "value": "Platinum"
        }
      ],
      "mobile": "string",
      "name": "string",
      "profileId": "string",
      "userId": "string"
    },
    "profilePic": "string",
    "sessionId": "string",
    "tenant": "string",
    "userid": "string",
    "vcallMeta": {
      "grantedAt": 0,
      "permission": true
    }
  },
  "form": {},
  "logs": [
    {}
  ],
  "messageId": "string",
  "messageIdExt": "string",
  "messageIdPre": "string",
  "messageIdRef": "string",
  "messageIdResend": "string",
  "messageRaw": "string",
  "messageTimestamp": 0,
  "messageTrail": "string",
  "meta": {},
  "name": "string",
  "options": {},
  "order": {
    "orderId": "string",
    "status": "string",
    "statusBucket": "string",
    "statusCode": "string"
  },
  "origin": {
    "appType": "string",
    "appVenv": "string"
  },
  "referral": {
    "body": "string",
    "bulkId": "string",
    "channelId": "string",
    "imageUrl": "string",
    "info": {},
    "mediaCaption": "string",
    "mediaName": "string",
    "mediaType": "string",
    "mediaUrl": "string",
    "messageId": "string",
    "messageIdExt": "string",
    "sessionId": "string",
    "sourceCategory": "campaign",
    "sourceId": "string",
    "sourceType": "feedback",
    "sourceUrl": "string",
    "templateCode": "string",
    "thumbUrl": "string",
    "title": "string"
  },
  "replyId": "string",
  "replyIdExt": "string",
  "route": {
    "queueCode": "string",
    "routerId": "string",
    "sendMode": "string",
    "senderApp": "string",
    "senderCode": "string",
    "senderType": "string"
  },
  "sender": "string",
  "sessionId": "string",
  "stamps": {
    "property1": 0,
    "property2": 0
  },
  "status": "string",
  "tags": {
    "categories": [
      "string"
    ],
    "cities": [
      "string"
    ],
    "countries": [
      "string"
    ],
    "langs": [
      "string"
    ],
    "locations": [
      "string"
    ],
    "organizations": [
      "string"
    ],
    "persons": [
      "string"
    ],
    "sentimentScore": 0,
    "sentiments": [
      "string"
    ],
    "weights": {
      "property1": 0,
      "property2": 0
    }
  },
  "template": "string",
  "templateId": "string",
  "text": "string",
  "timeout": {
    "delivery": 0,
    "read": 0,
    "reply": 0
  },
  "timer": {
    "lastTime": 0,
    "logs": [
      {
        "duration": 0,
        "label": "string"
      }
    ]
  },
  "timestamp": 0,
  "toBcc": [
    "string"
  ],
  "toCc": [
    "string"
  ],
  "toRecipients": [
    "string"
  ],
  "type": "string",
  "vccards": [
    {
      "addresses": [
        {
          "city": "string",
          "country": "string",
          "countryCode": "string",
          "state": "string",
          "street": "string",
          "type": "string",
          "uuid": "string",
          "zip": "string"
        }
      ],
      "dates": [
        {
          "date": "string",
          "label": "string",
          "stamp": 0,
          "stampLocal": 0,
          "timeZone": "string",
          "type": "string",
          "uuid": "string"
        }
      ],
      "emails": [
        {
          "email": "string",
          "label": "string",
          "type": "string",
          "uuid": "string",
          "verified": true
        }
      ],
      "ims": [
        {
          "service": "string",
          "userid": "string"
        }
      ],
      "locations": [
        {
          "address": "string",
          "latitude": "string",
          "longitude": "string",
          "name": "string",
          "url": "string"
        }
      ],
      "name": {
        "firstName": "string",
        "formattedName": "string",
        "lastName": "string",
        "middleName": "string"
      },
      "phones": [
        {
          "country": "string",
          "countryCallingCode": "string",
          "ext": "string",
          "label": "string",
          "nationalNumber": "string",
          "phone": "string",
          "type": "string",
          "uuid": "string",
          "verified": true,
          "whatsAppId": "string"
        }
      ],
      "urls": [
        {
          "label": "string",
          "type": "string",
          "url": "string",
          "uuid": "string"
        }
      ],
      "work": [
        {
          "company": "string",
          "department": "string",
          "label": "string",
          "title": "string"
        }
      ]
    }
  ]
}

```

ChatMessageDTO

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|action|string|true|none|none|
|attachments|[[Attachment](#schemaattachment)]|true|none|none|
|bulkSessionId|string|true|none|none|
|call|[MessageCall](#schemamessagecall)|true|none|none|
|contact|[ContactDTO](#schemacontactdto)|true|none|none|
|form|object|true|none|none|
|logs|[object]|true|none|none|
|messageId|string|true|none|none|
|messageIdExt|string|true|none|none|
|messageIdPre|string|true|none|none|
|messageIdRef|string|true|none|none|
|messageIdResend|string|true|none|none|
|messageRaw|string|true|none|none|
|messageTimestamp|integer(int64)|true|none|none|
|messageTrail|string|true|none|none|
|meta|object|true|none|none|
|name|string|true|none|none|
|options|object|true|none|none|
|order|[MessageOrder](#schemamessageorder)|true|none|none|
|origin|[MessageOrigin](#schemamessageorigin)|true|none|none|
|referral|[MessageReferral](#schemamessagereferral)|true|none|none|
|replyId|string|true|none|none|
|replyIdExt|string|true|none|none|
|route|[MessageRouter](#schemamessagerouter)|true|none|none|
|sender|string|true|none|none|
|sessionId|string|true|none|none|
|stamps|object|true|none|none|
|» **additionalProperties**|integer(int64)|false|none|none|
|status|string|true|none|none|
|tags|[TagDocument](#schematagdocument)|true|none|none|
|template|string|true|none|none|
|templateId|string|true|none|none|
|text|string|true|none|none|
|timeout|[MessageTimeout](#schemamessagetimeout)|true|none|none|
|timer|[LogTimer](#schemalogtimer)|true|none|none|
|timestamp|integer(int64)|true|none|none|
|toBcc|[string]|true|none|none|
|toCc|[string]|true|none|none|
|toRecipients|[string]|true|none|none|
|type|string|true|none|none|
|vccards|[[PBVCard](#schemapbvcard)]|true|none|none|

<h2 id="tocS_ChatProfileDTO">ChatProfileDTO</h2>
<!-- backwards compatibility -->
<a id="schemachatprofiledto"></a>
<a id="schema_ChatProfileDTO"></a>
<a id="tocSchatprofiledto"></a>
<a id="tocschatprofiledto"></a>

```json
{
  "code": "string",
  "contactId": "string",
  "email": "string",
  "id": "string",
  "labels": [
    {
      "format": "MM/DD/YY",
      "key": "CUSTOMER_TYPE",
      "name": "Customer Type",
      "type": "TEXT",
      "value": "Platinum"
    }
  ],
  "mobile": "string",
  "name": "string",
  "profileId": "string",
  "userId": "string"
}

```

ChatProfileDTO

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|code|string|true|none|none|
|contactId|string|true|none|none|
|email|string|true|none|none|
|id|string|true|none|none|
|labels|[[CustomerLabel](#schemacustomerlabel)]|true|none|none|
|mobile|string|true|none|none|
|name|string|true|none|none|
|profileId|string|true|none|none|
|userId|string|true|none|none|

<h2 id="tocS_ChronoScheduler">ChronoScheduler</h2>
<!-- backwards compatibility -->
<a id="schemachronoscheduler"></a>
<a id="schema_ChronoScheduler"></a>
<a id="tocSchronoscheduler"></a>
<a id="tocschronoscheduler"></a>

```json
{
  "data": {},
  "endAt": "string",
  "interval": "string",
  "repeat": true,
  "repeatCount": 0,
  "startAt": "string",
  "taskId": "string",
  "topic": "string"
}

```

ChronoScheduler

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|data|object|true|none|none|
|endAt|string|true|none|none|
|interval|string|true|none|none|
|repeat|boolean|true|none|none|
|repeatCount|integer(int64)|true|none|none|
|startAt|string|true|none|none|
|taskId|string|true|none|none|
|topic|string|true|none|none|

<h2 id="tocS_ClientApp">ClientApp</h2>
<!-- backwards compatibility -->
<a id="schemaclientapp"></a>
<a id="schema_ClientApp"></a>
<a id="tocSclientapp"></a>
<a id="tocsclientapp"></a>

```json
{
  "agentApp": true,
  "appHook": "string",
  "appHookFrwrd": "string",
  "appMode": "string",
  "appType": "string",
  "config": {},
  "customApp": true,
  "disabled": true,
  "feedbackApp": true,
  "forward": "string",
  "id": "string",
  "key": "string",
  "keyName": "string",
  "keyVersion": "string",
  "preDefinedBot": true,
  "props": {},
  "queue": "string",
  "readOnly": true,
  "secret": {},
  "shared": true,
  "timeOutPossible": true,
  "type": "string",
  "version": 0,
  "webhook": "string",
  "webhookApp": true
}

```

ClientApp

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|agentApp|boolean|true|none|none|
|appHook|string|true|none|none|
|appHookFrwrd|string|true|none|none|
|appMode|string|true|none|none|
|appType|string|true|none|none|
|config|object|true|none|none|
|customApp|boolean|true|none|none|
|disabled|boolean|true|none|none|
|feedbackApp|boolean|true|none|none|
|forward|string|true|none|none|
|id|string|true|none|none|
|key|string|true|none|none|
|keyName|string|true|none|none|
|keyVersion|string|true|none|none|
|preDefinedBot|boolean|true|none|none|
|props|object|true|none|none|
|queue|string|true|none|none|
|readOnly|boolean|true|none|none|
|secret|object|true|none|none|
|shared|boolean|true|none|none|
|timeOutPossible|boolean|true|none|none|
|type|string|true|none|none|
|version|integer(int64)|true|none|none|
|webhook|string|true|none|none|
|webhookApp|boolean|true|none|none|

<h2 id="tocS_CommonMsgContactCard">CommonMsgContactCard</h2>
<!-- backwards compatibility -->
<a id="schemacommonmsgcontactcard"></a>
<a id="schema_CommonMsgContactCard"></a>
<a id="tocScommonmsgcontactcard"></a>
<a id="tocscommonmsgcontactcard"></a>

```json
{
  "addresses": [
    {
      "city": "Menlo Park",
      "country": "United States",
      "country_code": "us",
      "state": "CA",
      "street": "1 Hacker Way",
      "type": "HOME",
      "zip": 94025
    }
  ],
  "birthday": "string",
  "emails": [
    {
      "email": "test@whatsapp.com",
      "type": "WORK"
    }
  ],
  "ims": [
    {
      "service": "FACEBOOK",
      "userid": "https://www.facebook.com"
    }
  ],
  "name": {
    "first_name": "John",
    "formatted_name": "John Smith",
    "last_name": "Smith"
  },
  "org": {
    "company": "WhatsApp",
    "department": "Design",
    "title": "Manager"
  },
  "phones": [
    {
      "phone": "+1 (940) 555-1234",
      "type": "HOME",
      "wa_id": 16505551234
    }
  ],
  "urls": [
    {
      "type": "WORK",
      "url": "https://www.facebook.com"
    }
  ]
}

```

CommonMsgContactCard

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|addresses|[[OutBoundMsgContactAddress](#schemaoutboundmsgcontactaddress)]|true|none|none|
|birthday|string|true|none|none|
|emails|[[OutBoundMsgContactEmail](#schemaoutboundmsgcontactemail)]|true|none|none|
|ims|[[OutBoundMsgContactSocial](#schemaoutboundmsgcontactsocial)]|true|none|none|
|name|[OutBoundMsgContactName](#schemaoutboundmsgcontactname)|true|none|none|
|org|[OutBoundMsgContactOrg](#schemaoutboundmsgcontactorg)|true|none|none|
|phones|[[OutBoundMsgContactPhone](#schemaoutboundmsgcontactphone)]|true|none|none|
|urls|[[OutBoundMsgContactUrl](#schemaoutboundmsgcontacturl)]|true|none|none|

<h2 id="tocS_CommonMsgLocation">CommonMsgLocation</h2>
<!-- backwards compatibility -->
<a id="schemacommonmsglocation"></a>
<a id="schema_CommonMsgLocation"></a>
<a id="tocScommonmsglocation"></a>
<a id="tocscommonmsglocation"></a>

```json
{
  "address": "1 Hacker Way, Menlo Park, CA, 94025",
  "latitude": 12.90909,
  "longitude": 6.90808,
  "name": "Main Building",
  "url": "Location URL"
}

```

CommonMsgLocation

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|address|string|true|none|Address Text|
|latitude|string|true|none|latitude|
|longitude|string|true|none|longitude|
|name|string|true|none|location-name|
|url|string|true|none|location-url|

<h2 id="tocS_CommonMsgOptions">CommonMsgOptions</h2>
<!-- backwards compatibility -->
<a id="schemacommonmsgoptions"></a>
<a id="schema_CommonMsgOptions"></a>
<a id="tocScommonmsgoptions"></a>
<a id="tocscommonmsgoptions"></a>

```json
{
  "buttonDisplayScheme": "auto",
  "buttons": [
    {
      "action": "NAVIGATE",
      "code": "occupation",
      "desc": "What occupation you have",
      "label": "Occupation",
      "name": "string",
      "params": {
        "countryCode": "string"
      },
      "phone": "+91 9988776655",
      "shorturl": "http://url",
      "type": "QUICK_REPLY",
      "uid": 806799978207096,
      "url": "http://url",
      "variable": "data.var_1"
    }
  ],
  "style": "string"
}

```

CommonMsgOptions

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|buttonDisplayScheme|string|true|none|Button Display Scheme|
|buttons|[[TmplElement](#schematmplelement)]|true|none|none|
|style|string|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|buttonDisplayScheme|auto|
|buttonDisplayScheme|list|
|buttonDisplayScheme|buttons|

<h2 id="tocS_CommonTemplateMeta">CommonTemplateMeta</h2>
<!-- backwards compatibility -->
<a id="schemacommontemplatemeta"></a>
<a id="schema_CommonTemplateMeta"></a>
<a id="tocScommontemplatemeta"></a>
<a id="tocscommontemplatemeta"></a>

```json
{
  "code": "FEEDBACK",
  "data": {
    "amount": 10,
    "currency": "INR"
  },
  "id": "60d236c6142e53561cb7716c",
  "lang": "en_US",
  "linked": "string"
}

```

CommonTemplateMeta

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|code|string|false|none|Code of Template|
|data|object|false|none|Data will be used to resolve placeholders in template, in case of missing value blank will be attempted, <br> Kindly note Template may be rejected in case it does not match the approved format|
|id|string|false|none|Unique Template Id|
|lang|string|false|none|Language of Template to pick|
|linked|string|true|none|none|

<h2 id="tocS_CompanyVarsConfigDoc">CompanyVarsConfigDoc</h2>
<!-- backwards compatibility -->
<a id="schemacompanyvarsconfigdoc"></a>
<a id="schema_CompanyVarsConfigDoc"></a>
<a id="tocScompanyvarsconfigdoc"></a>
<a id="tocscompanyvarsconfigdoc"></a>

```json
{
  "description": "string",
  "disabled": true,
  "domain": "string",
  "empty": true,
  "group": "string",
  "id": "string",
  "key": "string",
  "missing": true,
  "present": true,
  "primary": true,
  "server": "string",
  "shared": true,
  "type": "string",
  "value": {}
}

```

CompanyVarsConfigDoc

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|description|string|true|none|none|
|disabled|boolean|true|none|none|
|domain|string|true|none|none|
|empty|boolean|true|none|none|
|group|string|true|none|none|
|id|string|true|none|none|
|key|string|true|none|none|
|missing|boolean|true|none|none|
|present|boolean|true|none|none|
|primary|boolean|true|none|none|
|server|string|true|none|none|
|shared|boolean|true|none|none|
|type|string|true|none|none|
|value|object|true|none|none|

<h2 id="tocS_ContactBusinessProfile">ContactBusinessProfile</h2>
<!-- backwards compatibility -->
<a id="schemacontactbusinessprofile"></a>
<a id="schema_ContactBusinessProfile"></a>
<a id="tocScontactbusinessprofile"></a>
<a id="tocscontactbusinessprofile"></a>

```json
{
  "email": "abc@xyz.com",
  "name": "John Doe",
  "phone": 919988776655,
  "profileId": "C34567"
}

```

ContactBusinessProfile

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|email|string|false|none|Email Id collected from Business|
|name|string|false|none|Name collected from Business|
|phone|string|false|none|Mobile Number collected from Business|
|profileId|string|false|none|Unique Id assigned to Contact by Core Business Application|

<h2 id="tocS_ContactDTO">ContactDTO</h2>
<!-- backwards compatibility -->
<a id="schemacontactdto"></a>
<a id="schema_ContactDTO"></a>
<a id="tocScontactdto"></a>
<a id="tocscontactdto"></a>

```json
{
  "channelType": "string",
  "contactId": "wa919876543210",
  "contactType": "string",
  "country": "string",
  "createdBy": "string",
  "createdStamp": 0,
  "csid": "string",
  "email": "John.Doe@company.co",
  "emailVerified": true,
  "filters": [
    {
      "property1": {},
      "property2": {}
    }
  ],
  "firstInBoundStamp": 0,
  "firstOutBoundStamp": 0,
  "keymap": [
    {
      "property1": "string",
      "property2": "string"
    }
  ],
  "labelId": [
    "string"
  ],
  "lane": "string",
  "lastInBoundStamp": 0,
  "lastOptInStamp": 0,
  "lastOutBoundStamp": 0,
  "lastPushStamp": 0,
  "lastReplyStamp": 0,
  "name": "John Doe",
  "phone": 919876543210,
  "phoneVerified": true,
  "prefix": "string",
  "profile": {
    "code": "string",
    "contactId": "string",
    "email": "string",
    "id": "string",
    "labels": [
      {
        "format": "MM/DD/YY",
        "key": "CUSTOMER_TYPE",
        "name": "Customer Type",
        "type": "TEXT",
        "value": "Platinum"
      }
    ],
    "mobile": "string",
    "name": "string",
    "profileId": "string",
    "userId": "string"
  },
  "profilePic": "string",
  "sessionId": "string",
  "tenant": "string",
  "userid": "string",
  "vcallMeta": {
    "grantedAt": 0,
    "permission": true
  }
}

```

ContactDTO

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|channelType|string|true|none|none|
|contactId|string|false|none|none|
|contactType|string|true|none|none|
|country|string|true|none|none|
|createdBy|string|true|none|none|
|createdStamp|integer(int64)|true|none|none|
|csid|string|true|none|none|
|email|string|false|none|none|
|emailVerified|boolean|true|none|none|
|filters|[[Map_string_object_](#schemamap_string_object_)]|true|none|none|
|firstInBoundStamp|integer(int64)|true|none|none|
|firstOutBoundStamp|integer(int64)|true|none|none|
|keymap|[[Map_string_string_](#schemamap_string_string_)]|true|none|none|
|labelId|[string]|true|none|none|
|lane|string|true|none|none|
|lastInBoundStamp|integer(int64)|true|none|none|
|lastOptInStamp|integer(int64)|true|none|none|
|lastOutBoundStamp|integer(int64)|true|none|none|
|lastPushStamp|integer(int64)|true|none|none|
|lastReplyStamp|integer(int64)|true|none|none|
|name|string|false|none|none|
|phone|string|false|none|none|
|phoneVerified|boolean|true|none|none|
|prefix|string|true|none|none|
|profile|[ChatProfileDTO](#schemachatprofiledto)|true|none|none|
|profilePic|string|true|none|none|
|sessionId|string|true|none|none|
|tenant|string|true|none|none|
|userid|string|true|none|none|
|vcallMeta|[VCallMeta](#schemavcallmeta)|true|none|none|

<h2 id="tocS_ContactInfoUpdate">ContactInfoUpdate</h2>
<!-- backwards compatibility -->
<a id="schemacontactinfoupdate"></a>
<a id="schema_ContactInfoUpdate"></a>
<a id="tocScontactinfoupdate"></a>
<a id="tocscontactinfoupdate"></a>

```json
{
  "email": "abc@xyz.com",
  "labels": [
    {
      "format": "MM/DD/YY",
      "key": "CUSTOMER_TYPE",
      "name": "Customer Type",
      "type": "TEXT",
      "value": "Platinum"
    }
  ],
  "mobile": 919988776655,
  "name": "John Doe",
  "profileId": "C34567"
}

```

ContactInfoUpdate

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|email|string|false|none|EmailId if to be changed|
|labels|[[CustomerLabel](#schemacustomerlabel)]|false|none|Additional Labels|
|mobile|string|false|none|Mobile Number if to be changed|
|name|string|false|none|Name if to be Channel|
|profileId|string|false|none|Unique Id assigned to Contact by Core Business Application|

<h2 id="tocS_ContactMeta">ContactMeta</h2>
<!-- backwards compatibility -->
<a id="schemacontactmeta"></a>
<a id="schema_ContactMeta"></a>
<a id="tocScontactmeta"></a>
<a id="tocscontactmeta"></a>

```json
{
  "channelType": "string",
  "contactId": "wa919876543210",
  "contactType": "string",
  "country": "string",
  "csid": "string",
  "email": "John.Doe@company.co",
  "filters": [
    {
      "property1": {},
      "property2": {}
    }
  ],
  "keymap": [
    {
      "property1": "string",
      "property2": "string"
    }
  ],
  "lane": "string",
  "name": "John Doe",
  "phone": 919876543210,
  "prefix": "string",
  "tenant": "string",
  "userid": "string"
}

```

ContactMeta

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|channelType|string|true|none|none|
|contactId|string|false|none|none|
|contactType|string|true|none|none|
|country|string|true|none|none|
|csid|string|true|none|none|
|email|string|false|none|none|
|filters|[[Map_string_object_](#schemamap_string_object_)]|true|none|none|
|keymap|[[Map_string_string_](#schemamap_string_string_)]|true|none|none|
|lane|string|true|none|none|
|name|string|false|none|none|
|phone|string|false|none|none|
|prefix|string|true|none|none|
|tenant|string|true|none|none|
|userid|string|true|none|none|

<h2 id="tocS_ContactPrefsUpdate">ContactPrefsUpdate</h2>
<!-- backwards compatibility -->
<a id="schemacontactprefsupdate"></a>
<a id="schema_ContactPrefsUpdate"></a>
<a id="tocScontactprefsupdate"></a>
<a id="tocscontactprefsupdate"></a>

```json
{
  "contactId": "fb:12121212121",
  "lang": "en_US"
}

```

ContactPrefsUpdate

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|contactId|string|true|none|Contact to update|
|lang|string|true|none|Language to set|

<h2 id="tocS_Contactable">Contactable</h2>
<!-- backwards compatibility -->
<a id="schemacontactable"></a>
<a id="schema_Contactable"></a>
<a id="tocScontactable"></a>
<a id="tocscontactable"></a>

```json
{
  "channelType": "string",
  "contactId": "string",
  "contactType": "string",
  "csid": "string",
  "email": "string",
  "lane": "string",
  "name": "string",
  "phone": "string"
}

```

Contactable

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|channelType|string|true|none|none|
|contactId|string|true|none|none|
|contactType|string|true|none|none|
|csid|string|true|none|none|
|email|string|true|none|none|
|lane|string|true|none|none|
|name|string|true|none|none|
|phone|string|true|none|none|

<h2 id="tocS_CustomerLabel">CustomerLabel</h2>
<!-- backwards compatibility -->
<a id="schemacustomerlabel"></a>
<a id="schema_CustomerLabel"></a>
<a id="tocScustomerlabel"></a>
<a id="tocscustomerlabel"></a>

```json
{
  "format": "MM/DD/YY",
  "key": "CUSTOMER_TYPE",
  "name": "Customer Type",
  "type": "TEXT",
  "value": "Platinum"
}

```

CustomerLabel

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|format|string|false|none|Data Format|
|key|string|true|none|Unique LabelType|
|name|string|false|none|Display LabelType, Labels with same name will be grouped together, if not provided key will be used instead|
|type|string|false|none|Type of Label|
|value|object|true|none|Value of Label Value|

#### Enumerated Values

|Property|Value|
|---|---|
|format|MM/DD/YY|
|type|TEXT|
|type|DATE|
|type|NUMBER|
|type|LIST|

<h2 id="tocS_DigitalEventDto">DigitalEventDto</h2>
<!-- backwards compatibility -->
<a id="schemadigitaleventdto"></a>
<a id="schema_DigitalEventDto"></a>
<a id="tocSdigitaleventdto"></a>
<a id="tocsdigitaleventdto"></a>

```json
{
  "eventName": "CUSTOMER_CREATED",
  "id": 1234567,
  "links": [
    {
      "linkName": "string",
      "linkType": "string",
      "linkValue": "string"
    }
  ]
}

```

DigitalEventDto

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|eventName|string|true|none|Event Name and action|
|id|string|true|none|Unique  Id assigined by event|
|links|[[DigitalObjectLink](#schemadigitalobjectlink)]|true|none|none|

<h2 id="tocS_DigitalObjectDto">DigitalObjectDto</h2>
<!-- backwards compatibility -->
<a id="schemadigitalobjectdto"></a>
<a id="schema_DigitalObjectDto"></a>
<a id="tocSdigitalobjectdto"></a>
<a id="tocsdigitalobjectdto"></a>

```json
{
  "data": {},
  "id": "string",
  "links": [
    {
      "linkName": "string",
      "linkType": "string",
      "linkValue": "string"
    }
  ],
  "type": "string"
}

```

DigitalObjectDto

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|data|object|true|none|none|
|id|string|true|none|none|
|links|[[DigitalObjectLink](#schemadigitalobjectlink)]|true|none|none|
|type|string|true|none|none|

<h2 id="tocS_DigitalObjectLink">DigitalObjectLink</h2>
<!-- backwards compatibility -->
<a id="schemadigitalobjectlink"></a>
<a id="schema_DigitalObjectLink"></a>
<a id="tocSdigitalobjectlink"></a>
<a id="tocsdigitalobjectlink"></a>

```json
{
  "linkName": "string",
  "linkType": "string",
  "linkValue": "string"
}

```

DigitalObjectLink

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|linkName|string|true|none|none|
|linkType|string|true|none|none|
|linkValue|string|true|none|none|

<h2 id="tocS_Enum">Enum</h2>
<!-- backwards compatibility -->
<a id="schemaenum"></a>
<a id="schema_Enum"></a>
<a id="tocSenum"></a>
<a id="tocsenum"></a>

```json
{}

```

Enum

### Properties

*None*

<h2 id="tocS_FileStore">FileStore</h2>
<!-- backwards compatibility -->
<a id="schemafilestore"></a>
<a id="schema_FileStore"></a>
<a id="tocSfilestore"></a>
<a id="tocsfilestore"></a>

```json
{
  "blockSize": 0,
  "readOnly": true,
  "totalSpace": 0,
  "unallocatedSpace": 0,
  "usableSpace": 0
}

```

FileStore

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|blockSize|integer(int64)|true|none|none|
|readOnly|boolean|true|none|none|
|totalSpace|integer(int64)|true|none|none|
|unallocatedSpace|integer(int64)|true|none|none|
|usableSpace|integer(int64)|true|none|none|

<h2 id="tocS_FileSystem">FileSystem</h2>
<!-- backwards compatibility -->
<a id="schemafilesystem"></a>
<a id="schema_FileSystem"></a>
<a id="tocSfilesystem"></a>
<a id="tocsfilesystem"></a>

```json
{
  "fileStores": {},
  "open": true,
  "readOnly": true,
  "rootDirectories": {},
  "separator": "string",
  "userPrincipalLookupService": {}
}

```

FileSystem

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|fileStores|[Iterable_FileStore_](#schemaiterable_filestore_)|true|none|none|
|open|boolean|true|none|none|
|readOnly|boolean|true|none|none|
|rootDirectories|[Iterable_Path_](#schemaiterable_path_)|true|none|none|
|separator|string|true|none|none|
|userPrincipalLookupService|[UserPrincipalLookupService](#schemauserprincipallookupservice)|true|none|none|

<h2 id="tocS_FormReply">FormReply</h2>
<!-- backwards compatibility -->
<a id="schemaformreply"></a>
<a id="schema_FormReply"></a>
<a id="tocSformreply"></a>
<a id="tocsformreply"></a>

```json
{
  "reply_desc": "string",
  "reply_id": "ACCEPT",
  "reply_json": {},
  "reply_title": "I Accept"
}

```

FormReply

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|reply_desc|string|true|none|Button Description|
|reply_id|string|true|none|Button Code|
|reply_json|object|true|none|JSON Collection of all input selections by customer in form|
|reply_title|string|true|none|Button Title|

<h2 id="tocS_HSMTemplateDoc">HSMTemplateDoc</h2>
<!-- backwards compatibility -->
<a id="schemahsmtemplatedoc"></a>
<a id="schema_HSMTemplateDoc"></a>
<a id="tocShsmtemplatedoc"></a>
<a id="tocshsmtemplatedoc"></a>

```json
{
  "approved": [
    {
      "channelId": "string",
      "status": "string",
      "templateId": "string"
    }
  ],
  "attachments": [
    {
      "attachmentId": "23m234233232323",
      "drive": "Drive02",
      "mediaCaption": "Transaction Receipt",
      "mediaCode": "ABC_PROMO",
      "mediaId": "23m234233232323",
      "mediaIdExt": "23m234233232323ext",
      "mediaIdInline": "23m234233232323inline",
      "mediaMimeType": "image/png",
      "mediaName": "TransactionReceipt.pdf",
      "mediaSize": 245000,
      "mediaSrc": "https://client.service.com/docs/media/12.png",
      "mediaSubType": "IMAGE",
      "mediaTemplate": "Hi <b>John</b>, this is your <i>image</i>",
      "mediaTemplateStyle": "background-color:white;width:400px;min-height:200px",
      "mediaType": "IMAGE",
      "mediaURL": "https://client.service.com/docs/media/12.png"
    }
  ],
  "body": "string",
  "category": "string",
  "categorySubType": "string",
  "categoryType": "string",
  "code": "string",
  "contactType": "string",
  "createdBy": "string",
  "createdStamp": 0,
  "desc": "string",
  "footer": "string",
  "formatType": "string",
  "header": "string",
  "id": "string",
  "lang": "string",
  "meta": {},
  "model": {},
  "name": "string",
  "options": {},
  "profileVarMap": {},
  "readonly": true,
  "template": "string",
  "title": "string",
  "tptinfo": [
    {
      "channelId": "string",
      "channelType": "string",
      "dltContentId": "string"
    }
  ]
}

```

HSMTemplateDoc

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|approved|[[ApprovedChannels](#schemaapprovedchannels)]|true|none|none|
|attachments|[[Attachment](#schemaattachment)]|true|none|none|
|body|string|true|none|none|
|category|string|true|none|none|
|categorySubType|string|true|none|none|
|categoryType|string|true|none|none|
|code|string|true|none|none|
|contactType|string|true|none|none|
|createdBy|string|true|none|none|
|createdStamp|integer(int64)|true|none|none|
|desc|string|true|none|none|
|footer|string|true|none|none|
|formatType|string|true|none|none|
|header|string|true|none|none|
|id|string|true|none|none|
|lang|string|true|none|none|
|meta|object|true|none|none|
|model|object|true|none|none|
|name|string|true|none|none|
|options|object|true|none|none|
|profileVarMap|object|true|none|none|
|readonly|boolean|true|none|none|
|template|string|true|none|none|
|title|string|true|none|none|
|tptinfo|[[TptInfo](#schematptinfo)]|true|none|none|

<h2 id="tocS_InBoundAction">InBoundAction</h2>
<!-- backwards compatibility -->
<a id="schemainboundaction"></a>
<a id="schema_InBoundAction"></a>
<a id="tocSinboundaction"></a>
<a id="tocsinboundaction"></a>

```json
{
  "actionCode": "SEND_INVOICE"
}

```

InBoundAction

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|actionCode|string|true|none|Action Triggered by Agent/Service|

<h2 id="tocS_InBoundContact">InBoundContact</h2>
<!-- backwards compatibility -->
<a id="schemainboundcontact"></a>
<a id="schema_InBoundContact"></a>
<a id="tocSinboundcontact"></a>
<a id="tocsinboundcontact"></a>

```json
{
  "businessProfile": {
    "email": "abc@xyz.com",
    "name": "John Doe",
    "phone": 919988776655,
    "profileId": "C34567"
  },
  "channelId": "wa360:919988776655",
  "contactId": 1234567,
  "contactType": "WHATSAPP",
  "csid": "91YOURNUMBER",
  "lane": 919999998888,
  "profile": {
    "email": "abc@xyz.com",
    "name": "John Doe",
    "phone": 919988776655
  }
}

```

InBoundContact

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|businessProfile|[ContactBusinessProfile](#schemacontactbusinessprofile)|true|none|none|
|channelId|string|true|none|Channel for message|
|contactId|string|true|none|Unique Id assigined to user by Service|
|contactType|string|true|none|Contact Type|
|csid|string|false|none|Channel Specific ID|
|lane|string|true|none|Contact Used by User while sending messageeg your business number or email address|
|profile|[InBoundContactProfile](#schemainboundcontactprofile)|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|contactType|SMS|
|contactType|RCS|
|contactType|OA|
|contactType|EMAIL|
|contactType|WHATSAPP|
|contactType|PUSH|
|contactType|FACEBOOK|
|contactType|TELEGRAM|
|contactType|WEBSITE|
|contactType|TWITTER|
|contactType|INSTAGRAM|
|contactType|APPLICATION|
|contactType|DUMMY|
|contactType|EMPTY|

<h2 id="tocS_InBoundContactProfile">InBoundContactProfile</h2>
<!-- backwards compatibility -->
<a id="schemainboundcontactprofile"></a>
<a id="schema_InBoundContactProfile"></a>
<a id="tocSinboundcontactprofile"></a>
<a id="tocsinboundcontactprofile"></a>

```json
{
  "email": "abc@xyz.com",
  "name": "John Doe",
  "phone": 919988776655
}

```

InBoundContactProfile

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|email|string|false|none|Email Id collected from Channel|
|name|string|false|none|Name collected from Channel|
|phone|string|false|none|Mobile Number collected from Channel|

<h2 id="tocS_InBoundEvent">InBoundEvent</h2>
<!-- backwards compatibility -->
<a id="schemainboundevent"></a>
<a id="schema_InBoundEvent"></a>
<a id="tocSinboundevent"></a>
<a id="tocsinboundevent"></a>

```json
{
  "checksum": "string",
  "contact": {
    "channelType": "string",
    "contactId": "string",
    "contactType": "string",
    "csid": "string",
    "email": "string",
    "lane": "string",
    "name": "string",
    "phone": "string"
  },
  "contactId": "string",
  "eventCode": "string",
  "eventId": "string",
  "messageId": "string",
  "messageTimestamp": 0,
  "route": {
    "queueCode": "string",
    "routerId": "string",
    "sendMode": "string",
    "senderApp": "string",
    "senderCode": "string",
    "senderType": "string"
  },
  "session": {
    "agent": "string",
    "bot": "string",
    "dept": "string",
    "firstMessage": true,
    "initMessage": true,
    "mode": "string",
    "queue": "string",
    "resolved": true,
    "routingId": "string",
    "sessionStamp": 0,
    "status": "string",
    "ticketHash": "string"
  },
  "sessionAssigned": {
    "newAgent": "string",
    "newBot": "string",
    "newDept": "string",
    "oldAgent": "string",
    "oldBot": "string",
    "oldDept": "string"
  },
  "sessionBulkId": "string",
  "sessionId": "string",
  "sessionIds": [
    "string"
  ],
  "sessionRouted": {
    "params": {},
    "routingId": "string",
    "sessionStart": true,
    "sourceQueue": "string",
    "targetQueue": "string"
  },
  "timeout": {
    "delivery": 0,
    "read": 0,
    "reply": 0
  },
  "timestamp": 0,
  "trace": [
    {}
  ],
  "triggerType": "MESSAGE",
  "type": "SESSION_ROUTED"
}

```

InBoundEvent

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|checksum|string|true|none|none|
|contact|[Contactable](#schemacontactable)|true|none|none|
|contactId|string|true|none|none|
|eventCode|string|true|none|none|
|eventId|string|true|none|none|
|messageId|string|true|none|none|
|messageTimestamp|integer(int64)|true|none|none|
|route|[MessageRouter](#schemamessagerouter)|true|none|none|
|session|[MessageSession](#schemamessagesession)|true|none|none|
|sessionAssigned|[SessionAssigned](#schemasessionassigned)|true|none|none|
|sessionBulkId|string|true|none|none|
|sessionId|string|true|none|none|
|sessionIds|[string]|true|none|none|
|sessionRouted|[SessionRouted](#schemasessionrouted)|true|none|none|
|timeout|[MessageTimeout](#schemamessagetimeout)|true|none|none|
|timestamp|integer(int64)|true|none|none|
|trace|[object]|true|none|none|
|triggerType|string|true|none|Bound Type of Event Triggered by App/Service|
|type|string|true|none|Event Triggered by App/Service|

#### Enumerated Values

|Property|Value|
|---|---|
|triggerType|MESSAGE|
|triggerType|ACTION|
|triggerType|STATUS|
|triggerType|SYSTEM|
|triggerType|TIMEOUT|
|type|SESSION_ROUTED|
|type|SESSION_INIT|
|type|SESSION_CLOSED|
|type|SESSION_STATUS|
|type|SESSION_ASSIGNED|
|type|CONTACT_UPDATE|
|type|MESSAGE_INBOUND|
|type|MESSAGE_OUTBOUND|
|type|REPLY_TIMEOUT|
|type|INBOUND_TIMEOUT|
|type|OUTBOUND_TIMEOUT|
|type|SEND_TIMEOUT|
|type|CLICKPOST_TRACKING|

<h2 id="tocS_InBoundMeta">InBoundMeta</h2>
<!-- backwards compatibility -->
<a id="schemainboundmeta"></a>
<a id="schema_InBoundMeta"></a>
<a id="tocSinboundmeta"></a>
<a id="tocsinboundmeta"></a>

```json
{
  "appCode": "my_bot",
  "appId": "61ec7d9c2ce85742b201c5ab",
  "appMode": "WEBHOOK",
  "appType": "FEEDBACK_V2",
  "debug": true,
  "domain": "alex",
  "server": "server.com"
}

```

InBoundMeta

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|appCode|string|false|none|Client App Queue Code if webhook is set for an App|
|appId|string|false|none|Client App Id if webhook is set for an App|
|appMode|string|false|none|Client App mode|
|appType|string|false|none|Client App Type|
|debug|boolean|true|none|none|
|domain|string|true|none|your domain name|
|server|string|true|none|Server as per Enviroment|

#### Enumerated Values

|Property|Value|
|---|---|
|appMode|AGENT|
|appMode|BOT|
|appMode|SCRIPTUS|
|appMode|PUSH|
|appMode|WEBHOOK|
|appMode|NONE|
|appType|FEEDBACK_V2|
|appType|BOTFLOW|
|appType|APP_SCRIPT|
|appType|BOT|
|appType|FAQ|
|appType|DEFAULT|

<h2 id="tocS_InBoundMsg">InBoundMsg</h2>
<!-- backwards compatibility -->
<a id="schemainboundmsg"></a>
<a id="schema_InBoundMsg"></a>
<a id="tocSinboundmsg"></a>
<a id="tocsinboundmsg"></a>

```json
{
  "attachments": [
    {
      "caption": "document-caption",
      "filename": "document-filename",
      "id": 2121212,
      "link": "http(s)://link-to-media-file-url",
      "linkSecure": "https://link-to-media-file-url",
      "mime_type": "video/mp4",
      "sha256": "m3232kaoe4belrr",
      "type": "image"
    }
  ],
  "audio": {
    "caption": "document-caption",
    "filename": "document-filename",
    "id": 2121212,
    "link": "http(s)://link-to-media-file-url",
    "linkSecure": "https://link-to-media-file-url",
    "mime_type": "video/mp4",
    "sha256": "m3232kaoe4belrr",
    "type": "image"
  },
  "contactId": "wa919988776655_918828218374",
  "document": {
    "caption": "document-caption",
    "filename": "document-filename",
    "id": 2121212,
    "link": "http(s)://link-to-media-file-url",
    "linkSecure": "https://link-to-media-file-url",
    "mime_type": "video/mp4",
    "sha256": "m3232kaoe4belrr",
    "type": "image"
  },
  "form": {
    "reply_desc": "string",
    "reply_id": "ACCEPT",
    "reply_json": {},
    "reply_title": "I Accept"
  },
  "from": 919988776655,
  "id": 1234567,
  "image": {
    "caption": "document-caption",
    "filename": "document-filename",
    "id": 2121212,
    "link": "http(s)://link-to-media-file-url",
    "linkSecure": "https://link-to-media-file-url",
    "mime_type": "video/mp4",
    "sha256": "m3232kaoe4belrr",
    "type": "image"
  },
  "location": {
    "address": "1 Hacker Way, Menlo Park, CA, 94025",
    "latitude": 12.90909,
    "longitude": 6.90808,
    "name": "Main Building",
    "url": "Location URL"
  },
  "messageIdExt": 1234567,
  "originalMessage": {},
  "referral": {
    "body": "string",
    "bulkId": "string",
    "channelId": "string",
    "imageUrl": "string",
    "info": {},
    "mediaCaption": "string",
    "mediaName": "string",
    "mediaType": "string",
    "mediaUrl": "string",
    "messageId": "string",
    "messageIdExt": "string",
    "sessionId": "string",
    "sourceCategory": "campaign",
    "sourceId": "string",
    "sourceType": "feedback",
    "sourceUrl": "string",
    "templateCode": "string",
    "thumbUrl": "string",
    "title": "string"
  },
  "session": {
    "assignedToAgent": "SUPPORT",
    "assignedToDept": "SUPPORT",
    "routingId": "xsds34434-323-232",
    "sessionId": "xsds34434"
  },
  "tags": {
    "categories": [
      "string"
    ],
    "cities": [
      "string"
    ],
    "countries": [
      "string"
    ],
    "langs": [
      "string"
    ],
    "locations": [
      "string"
    ],
    "organizations": [
      "string"
    ],
    "persons": [
      "string"
    ],
    "sentimentScore": 0,
    "sentiments": [
      "string"
    ],
    "weights": {
      "property1": 0,
      "property2": 0
    }
  },
  "text": {
    "body": "your-text-message-content",
    "type": "image"
  },
  "timestamp": 156753339076,
  "type": "text",
  "video": {
    "caption": "document-caption",
    "filename": "document-filename",
    "id": 2121212,
    "link": "http(s)://link-to-media-file-url",
    "linkSecure": "https://link-to-media-file-url",
    "mime_type": "video/mp4",
    "sha256": "m3232kaoe4belrr",
    "type": "image"
  },
  "voice": {
    "caption": "document-caption",
    "filename": "document-filename",
    "id": 2121212,
    "link": "http(s)://link-to-media-file-url",
    "linkSecure": "https://link-to-media-file-url",
    "mime_type": "video/mp4",
    "sha256": "m3232kaoe4belrr",
    "type": "image"
  }
}

```

InBoundMsg

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|attachments|[[InBoundMsgMedia](#schemainboundmsgmedia)]|true|none|none|
|audio|[InBoundMsgMedia](#schemainboundmsgmedia)|true|none|none|
|contactId|string|true|none|Unique Contact Id of user|
|document|[InBoundMsgMedia](#schemainboundmsgmedia)|true|none|none|
|form|[FormReply](#schemaformreply)|true|none|none|
|from|string|true|none|Contact of user|
|id|string|true|none|Unique Message Id assigined by Service|
|image|[InBoundMsgMedia](#schemainboundmsgmedia)|true|none|none|
|location|[CommonMsgLocation](#schemacommonmsglocation)|true|none|none|
|messageIdExt|string|true|none|Unique Message Id assigined by Channel if any|
|originalMessage|object|true|none|Original Message sent by Channel :  only if modified/error by service|
|referral|[MessageReferral](#schemamessagereferral)|true|none|none|
|session|[MsgSession](#schemamsgsession)|true|none|none|
|tags|[TagDocument](#schematagdocument)|true|none|none|
|text|[InBoundMsgText](#schemainboundmsgtext)|true|none|none|
|timestamp|integer(int64)|true|none|message-timestamp|
|type|string|true|none|message-type|
|video|[InBoundMsgMedia](#schemainboundmsgmedia)|true|none|none|
|voice|[InBoundMsgMedia](#schemainboundmsgmedia)|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|type|audio|
|type|document|
|type|image|
|type|location|
|type|system|
|type|text|
|type|video|
|type|voice|

<h2 id="tocS_InBoundMsgMedia">InBoundMsgMedia</h2>
<!-- backwards compatibility -->
<a id="schemainboundmsgmedia"></a>
<a id="schema_InBoundMsgMedia"></a>
<a id="tocSinboundmsgmedia"></a>
<a id="tocsinboundmsgmedia"></a>

```json
{
  "caption": "document-caption",
  "filename": "document-filename",
  "id": 2121212,
  "link": "http(s)://link-to-media-file-url",
  "linkSecure": "https://link-to-media-file-url",
  "mime_type": "video/mp4",
  "sha256": "m3232kaoe4belrr",
  "type": "image"
}

```

InBoundMsgMedia

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|caption|string|false|none|The provided caption for the media.|
|filename|string|false|none|Filename on the sender's device.|
|id|string|true|none|ID of the media|
|link|string|true|none|link-to-file|
|linkSecure|string|true|none|secure-link-to-file|
|mime_type|string|true|none|Mime type of the media.|
|sha256|string|true|none|checksum|
|type|string|true|none|Message Type|

<h2 id="tocS_InBoundMsgStatus">InBoundMsgStatus</h2>
<!-- backwards compatibility -->
<a id="schemainboundmsgstatus"></a>
<a id="schema_InBoundMsgStatus"></a>
<a id="tocSinboundmsgstatus"></a>
<a id="tocsinboundmsgstatus"></a>

```json
{
  "campaignId": "campaignId",
  "contact": {
    "businessProfile": {
      "email": "abc@xyz.com",
      "name": "John Doe",
      "phone": 919988776655,
      "profileId": "C34567"
    },
    "channelId": "wa360:919988776655",
    "contactId": 1234567,
    "contactType": "WHATSAPP",
    "csid": "91YOURNUMBER",
    "lane": 919999998888,
    "profile": {
      "email": "abc@xyz.com",
      "name": "John Doe",
      "phone": 919988776655
    }
  },
  "contactId": "wa919988776655_918828218374",
  "errors": [
    {
      "code": 470,
      "details": "string",
      "href": "https://developers.facebook.com/docs/whatsapp/api/errors#error",
      "title": "Failed to send message because you are outside the support window for freeform messages to this user. Please use a valid HSM notification or reconsider."
    }
  ],
  "id": 1234567,
  "messageIdExt": 1234567,
  "session": {
    "assignedToAgent": "SUPPORT",
    "assignedToDept": "SUPPORT",
    "routingId": "xsds34434-323-232",
    "sessionId": "xsds34434"
  },
  "status": "DLVRD",
  "timestamp": 156753339076,
  "xMessageId": "string"
}

```

InBoundMsgStatus

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|campaignId|string|false|none|Campaign id when the message was sent as part of a campaign|
|contact|[InBoundContact](#schemainboundcontact)|true|none|none|
|contactId|string|true|none|Unique Contact Id of user|
|errors|[[MessageReportError](#schemamessagereporterror)]|true|none|none|
|id|string|true|none|Unique Message Id assigined by Service|
|messageIdExt|string|true|none|Unique Message Id assigined by Channel if any|
|session|[MsgSession](#schemamsgsession)|true|none|none|
|status|string|true|none|latest status shortcode of message|
|timestamp|integer(int64)|true|none|message-timestamp|
|xMessageId|string|false|none|Cross-channel message id from outbound referral (avoids extra lookup).|

#### Enumerated Values

|Property|Value|
|---|---|
|status|READ|
|status|DLVRD|
|status|SENT|
|status|FAILD|
|status|DELTD|

<h2 id="tocS_InBoundMsgText">InBoundMsgText</h2>
<!-- backwards compatibility -->
<a id="schemainboundmsgtext"></a>
<a id="schema_InBoundMsgText"></a>
<a id="tocSinboundmsgtext"></a>
<a id="tocsinboundmsgtext"></a>

```json
{
  "body": "your-text-message-content",
  "type": "image"
}

```

InBoundMsgText

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|body|string|true|none|Message Text|
|type|string|true|none|Message Type|

<h2 id="tocS_InBoundWrapper">InBoundWrapper</h2>
<!-- backwards compatibility -->
<a id="schemainboundwrapper"></a>
<a id="schema_InBoundWrapper"></a>
<a id="tocSinboundwrapper"></a>
<a id="tocsinboundwrapper"></a>

```json
{
  "actions": [
    {
      "actionCode": "SEND_INVOICE"
    }
  ],
  "contacts": [
    {
      "businessProfile": {
        "email": "abc@xyz.com",
        "name": "John Doe",
        "phone": 919988776655,
        "profileId": "C34567"
      },
      "channelId": "wa360:919988776655",
      "contactId": 1234567,
      "contactType": "WHATSAPP",
      "csid": "91YOURNUMBER",
      "lane": 919999998888,
      "profile": {
        "email": "abc@xyz.com",
        "name": "John Doe",
        "phone": 919988776655
      }
    }
  ],
  "events": [
    {
      "checksum": "string",
      "contact": {
        "channelType": "string",
        "contactId": "string",
        "contactType": "string",
        "csid": "string",
        "email": "string",
        "lane": "string",
        "name": "string",
        "phone": "string"
      },
      "contactId": "string",
      "eventCode": "string",
      "eventId": "string",
      "messageId": "string",
      "messageTimestamp": 0,
      "route": {
        "queueCode": "string",
        "routerId": "string",
        "sendMode": "string",
        "senderApp": "string",
        "senderCode": "string",
        "senderType": "string"
      },
      "session": {
        "agent": "string",
        "bot": "string",
        "dept": "string",
        "firstMessage": true,
        "initMessage": true,
        "mode": "string",
        "queue": "string",
        "resolved": true,
        "routingId": "string",
        "sessionStamp": 0,
        "status": "string",
        "ticketHash": "string"
      },
      "sessionAssigned": {
        "newAgent": "string",
        "newBot": "string",
        "newDept": "string",
        "oldAgent": "string",
        "oldBot": "string",
        "oldDept": "string"
      },
      "sessionBulkId": "string",
      "sessionId": "string",
      "sessionIds": [
        "string"
      ],
      "sessionRouted": {
        "params": {},
        "routingId": "string",
        "sessionStart": true,
        "sourceQueue": "string",
        "targetQueue": "string"
      },
      "timeout": {
        "delivery": 0,
        "read": 0,
        "reply": 0
      },
      "timestamp": 0,
      "trace": [
        {}
      ],
      "triggerType": "MESSAGE",
      "type": "SESSION_ROUTED"
    }
  ],
  "messages": [
    {
      "attachments": [
        {
          "caption": "document-caption",
          "filename": "document-filename",
          "id": 2121212,
          "link": "http(s)://link-to-media-file-url",
          "linkSecure": "https://link-to-media-file-url",
          "mime_type": "video/mp4",
          "sha256": "m3232kaoe4belrr",
          "type": "image"
        }
      ],
      "audio": {
        "caption": "document-caption",
        "filename": "document-filename",
        "id": 2121212,
        "link": "http(s)://link-to-media-file-url",
        "linkSecure": "https://link-to-media-file-url",
        "mime_type": "video/mp4",
        "sha256": "m3232kaoe4belrr",
        "type": "image"
      },
      "contactId": "wa919988776655_918828218374",
      "document": {
        "caption": "document-caption",
        "filename": "document-filename",
        "id": 2121212,
        "link": "http(s)://link-to-media-file-url",
        "linkSecure": "https://link-to-media-file-url",
        "mime_type": "video/mp4",
        "sha256": "m3232kaoe4belrr",
        "type": "image"
      },
      "form": {
        "reply_desc": "string",
        "reply_id": "ACCEPT",
        "reply_json": {},
        "reply_title": "I Accept"
      },
      "from": 919988776655,
      "id": 1234567,
      "image": {
        "caption": "document-caption",
        "filename": "document-filename",
        "id": 2121212,
        "link": "http(s)://link-to-media-file-url",
        "linkSecure": "https://link-to-media-file-url",
        "mime_type": "video/mp4",
        "sha256": "m3232kaoe4belrr",
        "type": "image"
      },
      "location": {
        "address": "1 Hacker Way, Menlo Park, CA, 94025",
        "latitude": 12.90909,
        "longitude": 6.90808,
        "name": "Main Building",
        "url": "Location URL"
      },
      "messageIdExt": 1234567,
      "originalMessage": {},
      "referral": {
        "body": "string",
        "bulkId": "string",
        "channelId": "string",
        "imageUrl": "string",
        "info": {},
        "mediaCaption": "string",
        "mediaName": "string",
        "mediaType": "string",
        "mediaUrl": "string",
        "messageId": "string",
        "messageIdExt": "string",
        "sessionId": "string",
        "sourceCategory": "campaign",
        "sourceId": "string",
        "sourceType": "feedback",
        "sourceUrl": "string",
        "templateCode": "string",
        "thumbUrl": "string",
        "title": "string"
      },
      "session": {
        "assignedToAgent": "SUPPORT",
        "assignedToDept": "SUPPORT",
        "routingId": "xsds34434-323-232",
        "sessionId": "xsds34434"
      },
      "tags": {
        "categories": [
          "string"
        ],
        "cities": [
          "string"
        ],
        "countries": [
          "string"
        ],
        "langs": [
          "string"
        ],
        "locations": [
          "string"
        ],
        "organizations": [
          "string"
        ],
        "persons": [
          "string"
        ],
        "sentimentScore": 0,
        "sentiments": [
          "string"
        ],
        "weights": {
          "property1": 0,
          "property2": 0
        }
      },
      "text": {
        "body": "your-text-message-content",
        "type": "image"
      },
      "timestamp": 156753339076,
      "type": "text",
      "video": {
        "caption": "document-caption",
        "filename": "document-filename",
        "id": 2121212,
        "link": "http(s)://link-to-media-file-url",
        "linkSecure": "https://link-to-media-file-url",
        "mime_type": "video/mp4",
        "sha256": "m3232kaoe4belrr",
        "type": "image"
      },
      "voice": {
        "caption": "document-caption",
        "filename": "document-filename",
        "id": 2121212,
        "link": "http(s)://link-to-media-file-url",
        "linkSecure": "https://link-to-media-file-url",
        "mime_type": "video/mp4",
        "sha256": "m3232kaoe4belrr",
        "type": "image"
      }
    }
  ],
  "meta": {
    "appCode": "my_bot",
    "appId": "61ec7d9c2ce85742b201c5ab",
    "appMode": "WEBHOOK",
    "appType": "FEEDBACK_V2",
    "debug": true,
    "domain": "alex",
    "server": "server.com"
  },
  "statuses": [
    {
      "campaignId": "campaignId",
      "contact": {
        "businessProfile": {
          "email": "abc@xyz.com",
          "name": "John Doe",
          "phone": 919988776655,
          "profileId": "C34567"
        },
        "channelId": "wa360:919988776655",
        "contactId": 1234567,
        "contactType": "WHATSAPP",
        "csid": "91YOURNUMBER",
        "lane": 919999998888,
        "profile": {
          "email": "abc@xyz.com",
          "name": "John Doe",
          "phone": 919988776655
        }
      },
      "contactId": "wa919988776655_918828218374",
      "errors": [
        {
          "code": 470,
          "details": "string",
          "href": "https://developers.facebook.com/docs/whatsapp/api/errors#error",
          "title": "Failed to send message because you are outside the support window for freeform messages to this user. Please use a valid HSM notification or reconsider."
        }
      ],
      "id": 1234567,
      "messageIdExt": 1234567,
      "session": {
        "assignedToAgent": "SUPPORT",
        "assignedToDept": "SUPPORT",
        "routingId": "xsds34434-323-232",
        "sessionId": "xsds34434"
      },
      "status": "DLVRD",
      "timestamp": 156753339076,
      "xMessageId": "string"
    }
  ],
  "type": "message"
}

```

InBoundWrapper

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|actions|[[InBoundAction](#schemainboundaction)]|true|none|none|
|contacts|[[InBoundContact](#schemainboundcontact)]|true|none|none|
|events|[[InBoundEvent](#schemainboundevent)]|true|none|none|
|messages|[[InBoundMsg](#schemainboundmsg)]|true|none|none|
|meta|[InBoundMeta](#schemainboundmeta)|true|none|none|
|statuses|[[InBoundMsgStatus](#schemainboundmsgstatus)]|true|none|none|
|type|string|true|none|Type of Event|

#### Enumerated Values

|Property|Value|
|---|---|
|type|messages|
|type|actions|
|type|events|
|type|statuses|

<h2 id="tocS_LogEntry">LogEntry</h2>
<!-- backwards compatibility -->
<a id="schemalogentry"></a>
<a id="schema_LogEntry"></a>
<a id="tocSlogentry"></a>
<a id="tocslogentry"></a>

```json
{
  "duration": 0,
  "label": "string"
}

```

LogEntry

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|duration|integer(int64)|true|none|none|
|label|string|true|none|none|

<h2 id="tocS_LogTimer">LogTimer</h2>
<!-- backwards compatibility -->
<a id="schemalogtimer"></a>
<a id="schema_LogTimer"></a>
<a id="tocSlogtimer"></a>
<a id="tocslogtimer"></a>

```json
{
  "lastTime": 0,
  "logs": [
    {
      "duration": 0,
      "label": "string"
    }
  ]
}

```

LogTimer

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|lastTime|integer(int64)|true|none|none|
|logs|[[LogEntry](#schemalogentry)]|true|none|none|

<h2 id="tocS_MapModel">MapModel</h2>
<!-- backwards compatibility -->
<a id="schemamapmodel"></a>
<a id="schema_MapModel"></a>
<a id="tocSmapmodel"></a>
<a id="tocsmapmodel"></a>

```json
{
  "empty": true,
  "first": {},
  "list": true,
  "map": true
}

```

MapModel

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|empty|boolean|true|none|none|
|first|object|true|none|none|
|list|boolean|true|none|none|
|map|boolean|true|none|none|

<h2 id="tocS_MediaSign">MediaSign</h2>
<!-- backwards compatibility -->
<a id="schemamediasign"></a>
<a id="schema_MediaSign"></a>
<a id="tocSmediasign"></a>
<a id="tocsmediasign"></a>

```json
{
  "attachmentId": "23m234233232323",
  "drive": "Drive02",
  "expiresIn": 0,
  "headers": {
    "property1": "string",
    "property2": "string"
  },
  "key": "string",
  "mediaCaption": "Transaction Receipt",
  "mediaCode": "ABC_PROMO",
  "mediaId": "23m234233232323",
  "mediaIdExt": "23m234233232323ext",
  "mediaIdInline": "23m234233232323inline",
  "mediaMimeType": "image/png",
  "mediaName": "TransactionReceipt.pdf",
  "mediaSize": 245000,
  "mediaSrc": "https://client.service.com/docs/media/12.png",
  "mediaSubType": "IMAGE",
  "mediaTemplate": "Hi <b>John</b>, this is your <i>image</i>",
  "mediaTemplateStyle": "background-color:white;width:400px;min-height:200px",
  "mediaType": "IMAGE",
  "mediaURL": "https://client.service.com/docs/media/12.png",
  "method": "string",
  "uploadUrl": "string"
}

```

MediaSign

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|attachmentId|string|true|none|Unique Attachment Id|
|drive|string|true|none|Drive Code|
|expiresIn|integer(int32)|true|none|none|
|headers|object|true|none|none|
|» **additionalProperties**|string|false|none|none|
|key|string|true|none|none|
|mediaCaption|string|true|none|Media Caption|
|mediaCode|string|true|none|QuickMedia Code|
|mediaId|string|true|none|Media ID generated by Service|
|mediaIdExt|string|true|none|Media ID generated by Channel|
|mediaIdInline|string|true|none|Media ID used by Message for inline/part of body content|
|mediaMimeType|string|true|none|Mime Type|
|mediaName|string|true|none|File Name|
|mediaSize|integer(int64)|true|none|File size in bytes|
|mediaSrc|string|true|none|Media URL generated by Channel|
|mediaSubType|string|true|none|Media SubType Type|
|mediaTemplate|string|true|none|Media Template|
|mediaTemplateStyle|string|true|none|Media Template Wrapper|
|mediaType|string|true|none|Media Type|
|mediaURL|string|true|none|Media URL generated by Service|
|method|string|true|none|none|
|uploadUrl|string|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|mediaSubType|STORY_MENTION|
|mediaSubType|SHARE|
|mediaSubType|bg_voice etc|
|mediaType|IMAGE|
|mediaType|DOCUMENT|
|mediaType|TEXT|
|mediaType|PDF|
|mediaType|VIDEO|
|mediaType|URL|
|mediaType|AUDIO|

<h2 id="tocS_MessageCall">MessageCall</h2>
<!-- backwards compatibility -->
<a id="schemamessagecall"></a>
<a id="schema_MessageCall"></a>
<a id="tocSmessagecall"></a>
<a id="tocsmessagecall"></a>

```json
{
  "agentId": "string",
  "direction": "string",
  "duration": 0,
  "endStamp": 0,
  "event": "string",
  "id": "string",
  "sdpType": "string",
  "status": "string",
  "timestamp": 0
}

```

MessageCall

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|agentId|string|true|none|none|
|direction|string|true|none|none|
|duration|integer(int64)|true|none|none|
|endStamp|integer(int64)|true|none|none|
|event|string|true|none|none|
|id|string|true|none|none|
|sdpType|string|true|none|none|
|status|string|true|none|none|
|timestamp|integer(int64)|true|none|none|

<h2 id="tocS_MessageOrder">MessageOrder</h2>
<!-- backwards compatibility -->
<a id="schemamessageorder"></a>
<a id="schema_MessageOrder"></a>
<a id="tocSmessageorder"></a>
<a id="tocsmessageorder"></a>

```json
{
  "orderId": "string",
  "status": "string",
  "statusBucket": "string",
  "statusCode": "string"
}

```

MessageOrder

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|orderId|string|true|none|none|
|status|string|true|none|none|
|statusBucket|string|true|none|none|
|statusCode|string|true|none|none|

<h2 id="tocS_MessageOrigin">MessageOrigin</h2>
<!-- backwards compatibility -->
<a id="schemamessageorigin"></a>
<a id="schema_MessageOrigin"></a>
<a id="tocSmessageorigin"></a>
<a id="tocsmessageorigin"></a>

```json
{
  "appType": "string",
  "appVenv": "string"
}

```

MessageOrigin

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|appType|string|true|none|none|
|appVenv|string|true|none|none|

<h2 id="tocS_MessagePrompt">MessagePrompt</h2>
<!-- backwards compatibility -->
<a id="schemamessageprompt"></a>
<a id="schema_MessagePrompt"></a>
<a id="tocSmessageprompt"></a>
<a id="tocsmessageprompt"></a>

```json
{
  "messageId": "string",
  "pageIndex": 0,
  "type": "string"
}

```

MessagePrompt

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|messageId|string|true|none|none|
|pageIndex|integer(int32)|true|none|none|
|type|string|true|none|none|

<h2 id="tocS_MessageReferral">MessageReferral</h2>
<!-- backwards compatibility -->
<a id="schemamessagereferral"></a>
<a id="schema_MessageReferral"></a>
<a id="tocSmessagereferral"></a>
<a id="tocsmessagereferral"></a>

```json
{
  "body": "string",
  "bulkId": "string",
  "channelId": "string",
  "imageUrl": "string",
  "info": {},
  "mediaCaption": "string",
  "mediaName": "string",
  "mediaType": "string",
  "mediaUrl": "string",
  "messageId": "string",
  "messageIdExt": "string",
  "sessionId": "string",
  "sourceCategory": "campaign",
  "sourceId": "string",
  "sourceType": "feedback",
  "sourceUrl": "string",
  "templateCode": "string",
  "thumbUrl": "string",
  "title": "string"
}

```

MessageReferral

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|body|string|true|none|none|
|bulkId|string|true|none|none|
|channelId|string|true|none|none|
|imageUrl|string|true|none|none|
|info|object|true|none|none|
|mediaCaption|string|true|none|none|
|mediaName|string|true|none|none|
|mediaType|string|true|none|none|
|mediaUrl|string|true|none|none|
|messageId|string|true|none|none|
|messageIdExt|string|true|none|none|
|sessionId|string|true|none|none|
|sourceCategory|string|true|none|Category of Referral Source|
|sourceId|string|true|none|none|
|sourceType|string|true|none|Type of Referral Source|
|sourceUrl|string|true|none|none|
|templateCode|string|true|none|none|
|thumbUrl|string|true|none|none|
|title|string|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|sourceCategory|message|
|sourceCategory|social|
|sourceCategory|ads|
|sourceCategory|campaign|
|sourceType|inbound|
|sourceType|outbound|
|sourceType|feedback|
|sourceType|story|
|sourceType|post|

<h2 id="tocS_MessageReportError">MessageReportError</h2>
<!-- backwards compatibility -->
<a id="schemamessagereporterror"></a>
<a id="schema_MessageReportError"></a>
<a id="tocSmessagereporterror"></a>
<a id="tocsmessagereporterror"></a>

```json
{
  "code": 470,
  "details": "string",
  "href": "https://developers.facebook.com/docs/whatsapp/api/errors#error",
  "title": "Failed to send message because you are outside the support window for freeform messages to this user. Please use a valid HSM notification or reconsider."
}

```

MessageReportError

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|code|string|true|none|Error code.|
|details|string|false|none|Error details provided, if available/applicable|
|href|string|false|none|Location for error detail|
|title|string|true|none|Error code|

<h2 id="tocS_MessageRouter">MessageRouter</h2>
<!-- backwards compatibility -->
<a id="schemamessagerouter"></a>
<a id="schema_MessageRouter"></a>
<a id="tocSmessagerouter"></a>
<a id="tocsmessagerouter"></a>

```json
{
  "queueCode": "string",
  "routerId": "string",
  "sendMode": "string",
  "senderApp": "string",
  "senderCode": "string",
  "senderType": "string"
}

```

MessageRouter

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|queueCode|string|true|none|none|
|routerId|string|true|none|none|
|sendMode|string|true|none|none|
|senderApp|string|true|none|none|
|senderCode|string|true|none|none|
|senderType|string|true|none|none|

<h2 id="tocS_MessageSession">MessageSession</h2>
<!-- backwards compatibility -->
<a id="schemamessagesession"></a>
<a id="schema_MessageSession"></a>
<a id="tocSmessagesession"></a>
<a id="tocsmessagesession"></a>

```json
{
  "agent": "string",
  "bot": "string",
  "dept": "string",
  "firstMessage": true,
  "initMessage": true,
  "mode": "string",
  "queue": "string",
  "resolved": true,
  "routingId": "string",
  "sessionStamp": 0,
  "status": "string",
  "ticketHash": "string"
}

```

MessageSession

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|agent|string|true|none|none|
|bot|string|true|none|none|
|dept|string|true|none|none|
|firstMessage|boolean|true|none|none|
|initMessage|boolean|true|none|none|
|mode|string|true|none|none|
|queue|string|true|none|none|
|resolved|boolean|true|none|none|
|routingId|string|true|none|none|
|sessionStamp|integer(int64)|true|none|none|
|status|string|true|none|none|
|ticketHash|string|true|none|none|

<h2 id="tocS_MessageTimeout">MessageTimeout</h2>
<!-- backwards compatibility -->
<a id="schemamessagetimeout"></a>
<a id="schema_MessageTimeout"></a>
<a id="tocSmessagetimeout"></a>
<a id="tocsmessagetimeout"></a>

```json
{
  "delivery": 0,
  "read": 0,
  "reply": 0
}

```

MessageTimeout

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|delivery|integer(int64)|true|none|none|
|read|integer(int64)|true|none|none|
|reply|integer(int64)|true|none|none|

<h2 id="tocS_MsgChannel">MsgChannel</h2>
<!-- backwards compatibility -->
<a id="schemamsgchannel"></a>
<a id="schema_MsgChannel"></a>
<a id="tocSmsgchannel"></a>
<a id="tocsmsgchannel"></a>

```json
{
  "channelId": "wa360:918828218374",
  "contactType": "WHATSAPP",
  "lane": 919999998888,
  "name": "Customer Support"
}

```

MsgChannel

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|channelId|string|true|none|Channel used|
|contactType|string|true|none|Contact Type|
|lane|string|true|none|Contact Used by User while sending messageeg your business number or email address|
|name|string|true|none|Channel name set in configuration|

#### Enumerated Values

|Property|Value|
|---|---|
|contactType|SMS|
|contactType|RCS|
|contactType|OA|
|contactType|EMAIL|
|contactType|WHATSAPP|
|contactType|PUSH|
|contactType|FACEBOOK|
|contactType|TELEGRAM|
|contactType|WEBSITE|
|contactType|TWITTER|
|contactType|INSTAGRAM|
|contactType|APPLICATION|
|contactType|DUMMY|
|contactType|EMPTY|

<h2 id="tocS_MsgSession">MsgSession</h2>
<!-- backwards compatibility -->
<a id="schemamsgsession"></a>
<a id="schema_MsgSession"></a>
<a id="tocSmsgsession"></a>
<a id="tocsmsgsession"></a>

```json
{
  "assignedToAgent": "SUPPORT",
  "assignedToDept": "SUPPORT",
  "routingId": "xsds34434-323-232",
  "sessionId": "xsds34434"
}

```

MsgSession

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|assignedToAgent|string|true|none|Message Assignment If Any|
|assignedToDept|string|true|none|Message Assignment If Any|
|routingId|string|true|none|RoutingId|
|sessionId|string|true|none|SessionId|

<h2 id="tocS_NexuzCustomerUpdate">NexuzCustomerUpdate</h2>
<!-- backwards compatibility -->
<a id="schemanexuzcustomerupdate"></a>
<a id="schema_NexuzCustomerUpdate"></a>
<a id="tocSnexuzcustomerupdate"></a>
<a id="tocsnexuzcustomerupdate"></a>

```json
{
  "additionalInfo": {},
  "code": "string",
  "emails": [
    {
      "email": "string",
      "label": "string",
      "type": "string",
      "uuid": "string",
      "verified": true
    }
  ],
  "name": "string",
  "phones": [
    {
      "country": "string",
      "countryCallingCode": "string",
      "ext": "string",
      "label": "string",
      "nationalNumber": "string",
      "phone": "string",
      "type": "string",
      "uuid": "string",
      "verified": true,
      "whatsAppId": "string"
    }
  ]
}

```

NexuzCustomerUpdate

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|additionalInfo|object|true|none|none|
|code|string|true|none|none|
|emails|[[PBEmail](#schemapbemail)]|true|none|none|
|name|string|true|none|none|
|phones|[[PBPhone](#schemapbphone)]|true|none|none|

<h2 id="tocS_OutBoundContact">OutBoundContact</h2>
<!-- backwards compatibility -->
<a id="schemaoutboundcontact"></a>
<a id="schema_OutBoundContact"></a>
<a id="tocSoutboundcontact"></a>
<a id="tocsoutboundcontact"></a>

```json
{
  "contactId": "string",
  "email": "string",
  "filter": {},
  "name": "string",
  "phone": "string"
}

```

OutBoundContact

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|contactId|string|true|none|Contact Id is unique id for any contact, you will recieve it in Inbound.contact|
|email|string|true|none|Email Address for email message.|
|filter|object|false|none|Filter on contact profile/user/device|
|name|string|true|none|Name of to be used will, override the name in message|
|phone|string|true|none|Phone in caseo of SMS/WHATSAPP|

<h2 id="tocS_OutBoundMsgActivity">OutBoundMsgActivity</h2>
<!-- backwards compatibility -->
<a id="schemaoutboundmsgactivity"></a>
<a id="schema_OutBoundMsgActivity"></a>
<a id="tocSoutboundmsgactivity"></a>
<a id="tocsoutboundmsgactivity"></a>

```json
{
  "activityId": "string"
}

```

OutBoundMsgActivity

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|activityId|string|false|none|none|

<h2 id="tocS_OutBoundMsgContactAddress">OutBoundMsgContactAddress</h2>
<!-- backwards compatibility -->
<a id="schemaoutboundmsgcontactaddress"></a>
<a id="schema_OutBoundMsgContactAddress"></a>
<a id="tocSoutboundmsgcontactaddress"></a>
<a id="tocsoutboundmsgcontactaddress"></a>

```json
{
  "city": "Menlo Park",
  "country": "United States",
  "country_code": "us",
  "state": "CA",
  "street": "1 Hacker Way",
  "type": "HOME",
  "zip": 94025
}

```

OutBoundMsgContactAddress

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|city|string|true|none|none|
|country|string|true|none|none|
|country_code|string|true|none|none|
|state|string|true|none|none|
|street|string|true|none|none|
|type|string|true|none|none|
|zip|string|true|none|none|

<h2 id="tocS_OutBoundMsgContactEmail">OutBoundMsgContactEmail</h2>
<!-- backwards compatibility -->
<a id="schemaoutboundmsgcontactemail"></a>
<a id="schema_OutBoundMsgContactEmail"></a>
<a id="tocSoutboundmsgcontactemail"></a>
<a id="tocsoutboundmsgcontactemail"></a>

```json
{
  "email": "test@whatsapp.com",
  "type": "WORK"
}

```

OutBoundMsgContactEmail

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|email|string|true|none|none|
|type|string|true|none|none|

<h2 id="tocS_OutBoundMsgContactName">OutBoundMsgContactName</h2>
<!-- backwards compatibility -->
<a id="schemaoutboundmsgcontactname"></a>
<a id="schema_OutBoundMsgContactName"></a>
<a id="tocSoutboundmsgcontactname"></a>
<a id="tocsoutboundmsgcontactname"></a>

```json
{
  "first_name": "John",
  "formatted_name": "John Smith",
  "last_name": "Smith"
}

```

OutBoundMsgContactName

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|first_name|string|true|none|none|
|formatted_name|string|true|none|none|
|last_name|string|true|none|none|

<h2 id="tocS_OutBoundMsgContactOrg">OutBoundMsgContactOrg</h2>
<!-- backwards compatibility -->
<a id="schemaoutboundmsgcontactorg"></a>
<a id="schema_OutBoundMsgContactOrg"></a>
<a id="tocSoutboundmsgcontactorg"></a>
<a id="tocsoutboundmsgcontactorg"></a>

```json
{
  "company": "WhatsApp",
  "department": "Design",
  "title": "Manager"
}

```

OutBoundMsgContactOrg

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|company|string|true|none|none|
|department|string|true|none|none|
|title|string|true|none|none|

<h2 id="tocS_OutBoundMsgContactPhone">OutBoundMsgContactPhone</h2>
<!-- backwards compatibility -->
<a id="schemaoutboundmsgcontactphone"></a>
<a id="schema_OutBoundMsgContactPhone"></a>
<a id="tocSoutboundmsgcontactphone"></a>
<a id="tocsoutboundmsgcontactphone"></a>

```json
{
  "phone": "+1 (940) 555-1234",
  "type": "HOME",
  "wa_id": 16505551234
}

```

OutBoundMsgContactPhone

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|phone|string|true|none|none|
|type|string|true|none|none|
|wa_id|string|true|none|none|

<h2 id="tocS_OutBoundMsgContactSocial">OutBoundMsgContactSocial</h2>
<!-- backwards compatibility -->
<a id="schemaoutboundmsgcontactsocial"></a>
<a id="schema_OutBoundMsgContactSocial"></a>
<a id="tocSoutboundmsgcontactsocial"></a>
<a id="tocsoutboundmsgcontactsocial"></a>

```json
{
  "service": "FACEBOOK",
  "userid": "https://www.facebook.com"
}

```

OutBoundMsgContactSocial

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|service|string|true|none|none|
|userid|string|true|none|none|

<h2 id="tocS_OutBoundMsgContactUrl">OutBoundMsgContactUrl</h2>
<!-- backwards compatibility -->
<a id="schemaoutboundmsgcontacturl"></a>
<a id="schema_OutBoundMsgContactUrl"></a>
<a id="tocSoutboundmsgcontacturl"></a>
<a id="tocsoutboundmsgcontacturl"></a>

```json
{
  "type": "WORK",
  "url": "https://www.facebook.com"
}

```

OutBoundMsgContactUrl

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|type|string|true|none|none|
|url|string|true|none|none|

<h2 id="tocS_OutBoundMsgMedia">OutBoundMsgMedia</h2>
<!-- backwards compatibility -->
<a id="schemaoutboundmsgmedia"></a>
<a id="schema_OutBoundMsgMedia"></a>
<a id="tocSoutboundmsgmedia"></a>
<a id="tocsoutboundmsgmedia"></a>

```json
{
  "caption": "your-video-caption",
  "filename": "your-video-caption",
  "link": "http(s)://the-url"
}

```

OutBoundMsgMedia

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|caption|string|false|none|your-media-caption|
|filename|string|false|none|your-document-filename|
|link|string|false|none|Public URL of Media file|

<h2 id="tocS_OutBoundMsgText">OutBoundMsgText</h2>
<!-- backwards compatibility -->
<a id="schemaoutboundmsgtext"></a>
<a id="schema_OutBoundMsgText"></a>
<a id="tocSoutboundmsgtext"></a>
<a id="tocsoutboundmsgtext"></a>

```json
{
  "body": "your-text-message-content",
  "subject": "Email Subject"
}

```

OutBoundMsgText

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|body|string|true|none|Message Text|
|subject|string|false|none|Subject line for email messages|

<h2 id="tocS_OutBoundReciept">OutBoundReciept</h2>
<!-- backwards compatibility -->
<a id="schemaoutboundreciept"></a>
<a id="schema_OutBoundReciept"></a>
<a id="tocSoutboundreciept"></a>
<a id="tocsoutboundreciept"></a>

```json
{
  "campaignId": "string",
  "id": "gBEGkYiEB1VXAglK1ZEqA1YKPrU",
  "templateCode": "string",
  "templateId": "string",
  "type": "string"
}

```

OutBoundReciept

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|campaignId|string|true|none|none|
|id|string|true|none|none|
|templateCode|string|true|none|none|
|templateId|string|true|none|none|
|type|string|true|none|none|

<h2 id="tocS_OutboxMessage">OutboxMessage</h2>
<!-- backwards compatibility -->
<a id="schemaoutboxmessage"></a>
<a id="schema_OutboxMessage"></a>
<a id="tocSoutboxmessage"></a>
<a id="tocsoutboxmessage"></a>

```json
{
  "action": "string",
  "attachments": [
    {
      "attachmentId": "23m234233232323",
      "drive": "Drive02",
      "mediaCaption": "Transaction Receipt",
      "mediaCode": "ABC_PROMO",
      "mediaId": "23m234233232323",
      "mediaIdExt": "23m234233232323ext",
      "mediaIdInline": "23m234233232323inline",
      "mediaMimeType": "image/png",
      "mediaName": "TransactionReceipt.pdf",
      "mediaSize": 245000,
      "mediaSrc": "https://client.service.com/docs/media/12.png",
      "mediaSubType": "IMAGE",
      "mediaTemplate": "Hi <b>John</b>, this is your <i>image</i>",
      "mediaTemplateStyle": "background-color:white;width:400px;min-height:200px",
      "mediaType": "IMAGE",
      "mediaURL": "https://client.service.com/docs/media/12.png"
    }
  ],
  "attempt": 0,
  "bulkSessionId": "string",
  "campaignTitle": "string",
  "cancelExisting": true,
  "collapseId": "string",
  "contact": {
    "channelType": "string",
    "contactId": "string",
    "contactType": "string",
    "csid": "string",
    "email": "string",
    "lane": "string",
    "name": "string",
    "phone": "string"
  },
  "contacts": [
    {
      "channelType": "string",
      "contactId": "wa919876543210",
      "contactType": "string",
      "country": "string",
      "csid": "string",
      "email": "John.Doe@company.co",
      "filters": [
        {
          "property1": {},
          "property2": {}
        }
      ],
      "keymap": [
        {
          "property1": "string",
          "property2": "string"
        }
      ],
      "lane": "string",
      "name": "John Doe",
      "phone": 919876543210,
      "prefix": "string",
      "tenant": "string",
      "userid": "string"
    }
  ],
  "csid": "string",
  "dump": {
    "meta": {},
    "request": {
      "body": {
        "empty": true,
        "first": {},
        "list": true,
        "map": true
      },
      "status": "string"
    },
    "response": {
      "body": {
        "empty": true,
        "first": {},
        "list": true,
        "map": true
      },
      "status": "string"
    }
  },
  "files": [
    null
  ],
  "filters": [
    "string"
  ],
  "footer": "string",
  "formatSubType": "string",
  "formatType": "string",
  "from": "string",
  "fromName": "string",
  "groupId": "string",
  "groupName": "string",
  "groups": [
    "string"
  ],
  "hsm": {
    "code": "FEEDBACK",
    "data": {
      "amount": 10,
      "currency": "INR"
    },
    "id": "60d236c6142e53561cb7716c",
    "lang": "en_US",
    "linked": "string"
  },
  "id": "string",
  "lines": [
    "string"
  ],
  "logs": [
    {}
  ],
  "message": "string",
  "messageId": "string",
  "messageIdExt": "string",
  "messageIdPre": "string",
  "messageIdRef": "string",
  "messageIdResend": "string",
  "messageTimestamp": 0,
  "meta": {},
  "model": {},
  "options": {},
  "order": {
    "orderId": "string",
    "status": "string",
    "statusBucket": "string",
    "statusCode": "string"
  },
  "origin": {
    "appType": "string",
    "appVenv": "string"
  },
  "priority": 0,
  "profileid": "string",
  "prompt": {
    "messageId": "string",
    "pageIndex": 0,
    "type": "string"
  },
  "queue": 0,
  "rawMessageFormat": {},
  "referenceKey": "string",
  "referral": {
    "body": "string",
    "bulkId": "string",
    "channelId": "string",
    "imageUrl": "string",
    "info": {},
    "mediaCaption": "string",
    "mediaName": "string",
    "mediaType": "string",
    "mediaUrl": "string",
    "messageId": "string",
    "messageIdExt": "string",
    "sessionId": "string",
    "sourceCategory": "campaign",
    "sourceId": "string",
    "sourceType": "feedback",
    "sourceUrl": "string",
    "templateCode": "string",
    "thumbUrl": "string",
    "title": "string"
  },
  "replyId": "string",
  "replyIdExt": "string",
  "replyTo": {},
  "resendBulkSessionId": "string",
  "resendType": "string",
  "route": {
    "queueCode": "string",
    "routerId": "string",
    "sendMode": "string",
    "senderApp": "string",
    "senderCode": "string",
    "senderType": "string"
  },
  "scheduler": {
    "data": {},
    "endAt": "string",
    "interval": "string",
    "repeat": true,
    "repeatCount": 0,
    "startAt": "string",
    "taskId": "string",
    "topic": "string"
  },
  "session": {
    "agent": "string",
    "bot": "string",
    "dept": "string",
    "firstMessage": true,
    "initMessage": true,
    "mode": "string",
    "queue": "string",
    "resolved": true,
    "routingId": "string",
    "sessionStamp": 0,
    "status": "string",
    "ticketHash": "string"
  },
  "sessionBulkId": "string",
  "sessionId": "string",
  "stamps": {
    "property1": 0,
    "property2": 0
  },
  "status": "SCHLD",
  "subject": "string",
  "superBulkSessionId": "string",
  "templateExt": {
    "code": "string",
    "template": {},
    "varMap": {}
  },
  "timeout": {
    "delivery": 0,
    "read": 0,
    "reply": 0
  },
  "timer": {
    "lastTime": 0,
    "logs": [
      {
        "duration": 0,
        "label": "string"
      }
    ]
  },
  "timestamp": 0,
  "to": [
    "string"
  ],
  "toBcc": [
    "string"
  ],
  "toCc": [
    "string"
  ],
  "toRecipients": [
    "string"
  ],
  "trace": [
    {}
  ],
  "type": "string",
  "vccards": [
    {
      "addresses": [
        {
          "city": "string",
          "country": "string",
          "countryCode": "string",
          "state": "string",
          "street": "string",
          "type": "string",
          "uuid": "string",
          "zip": "string"
        }
      ],
      "dates": [
        {
          "date": "string",
          "label": "string",
          "stamp": 0,
          "stampLocal": 0,
          "timeZone": "string",
          "type": "string",
          "uuid": "string"
        }
      ],
      "emails": [
        {
          "email": "string",
          "label": "string",
          "type": "string",
          "uuid": "string",
          "verified": true
        }
      ],
      "ims": [
        {
          "service": "string",
          "userid": "string"
        }
      ],
      "locations": [
        {
          "address": "string",
          "latitude": "string",
          "longitude": "string",
          "name": "string",
          "url": "string"
        }
      ],
      "name": {
        "firstName": "string",
        "formattedName": "string",
        "lastName": "string",
        "middleName": "string"
      },
      "phones": [
        {
          "country": "string",
          "countryCallingCode": "string",
          "ext": "string",
          "label": "string",
          "nationalNumber": "string",
          "phone": "string",
          "type": "string",
          "uuid": "string",
          "verified": true,
          "whatsAppId": "string"
        }
      ],
      "urls": [
        {
          "label": "string",
          "type": "string",
          "url": "string",
          "uuid": "string"
        }
      ],
      "work": [
        {
          "company": "string",
          "department": "string",
          "label": "string",
          "title": "string"
        }
      ]
    }
  ]
}

```

OutboxMessage

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|action|string|true|none|none|
|attachments|[[Attachment](#schemaattachment)]|true|none|none|
|attempt|integer(int32)|true|none|none|
|bulkSessionId|string|true|none|none|
|campaignTitle|string|true|none|none|
|cancelExisting|boolean|true|none|none|
|collapseId|string|true|none|none|
|contact|[Contactable](#schemacontactable)|true|none|none|
|contacts|[[ContactMeta](#schemacontactmeta)]|true|none|none|
|csid|string|true|none|none|
|dump|[RestMapModel](#schemarestmapmodel)|true|none|none|
|files|[file]|true|none|none|
|filters|[string]|true|none|none|
|footer|string|true|none|none|
|formatSubType|string|true|none|none|
|formatType|string|true|none|none|
|from|string|true|none|none|
|fromName|string|true|none|none|
|groupId|string|true|none|none|
|groupName|string|true|none|none|
|groups|[string]|true|none|none|
|hsm|[CommonTemplateMeta](#schemacommontemplatemeta)|true|none|none|
|id|string|true|none|none|
|lines|[string]|true|none|none|
|logs|[object]|true|none|none|
|message|string|true|none|none|
|messageId|string|true|none|none|
|messageIdExt|string|true|none|none|
|messageIdPre|string|true|none|none|
|messageIdRef|string|true|none|none|
|messageIdResend|string|true|none|none|
|messageTimestamp|integer(int64)|true|none|none|
|meta|object|true|none|none|
|model|object|true|none|none|
|options|object|true|none|none|
|order|[MessageOrder](#schemamessageorder)|true|none|none|
|origin|[MessageOrigin](#schemamessageorigin)|true|none|none|
|priority|integer(int32)|true|none|none|
|profileid|string|true|none|none|
|prompt|[MessagePrompt](#schemamessageprompt)|true|none|none|
|queue|number|true|none|none|
|rawMessageFormat|object|true|none|none|
|referenceKey|string|true|none|none|
|referral|[MessageReferral](#schemamessagereferral)|true|none|none|
|replyId|string|true|none|none|
|replyIdExt|string|true|none|none|
|replyTo|object|true|none|none|
|resendBulkSessionId|string|true|none|none|
|resendType|string|true|none|none|
|route|[MessageRouter](#schemamessagerouter)|true|none|none|
|scheduler|[ChronoScheduler](#schemachronoscheduler)|true|none|none|
|session|[MessageSession](#schemamessagesession)|true|none|none|
|sessionBulkId|string|true|none|none|
|sessionId|string|true|none|none|
|stamps|object|true|none|none|
|» **additionalProperties**|integer(int64)|false|none|none|
|status|string|true|none|none|
|subject|string|true|none|none|
|superBulkSessionId|string|true|none|none|
|templateExt|[BasicExternalTemplate](#schemabasicexternaltemplate)|true|none|none|
|timeout|[MessageTimeout](#schemamessagetimeout)|true|none|none|
|timer|[LogTimer](#schemalogtimer)|true|none|none|
|timestamp|integer(int64)|true|none|none|
|to|[string]|true|none|none|
|toBcc|[string]|true|none|none|
|toCc|[string]|true|none|none|
|toRecipients|[string]|true|none|none|
|trace|[object]|true|none|none|
|type|string|true|none|none|
|vccards|[[PBVCard](#schemapbvcard)]|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|SCHLD|
|status|QUED|
|status|CRTD|
|status|CRTD_EXC|
|status|INIT|
|status|DRFTD|
|status|SEND|
|status|SENT|
|status|SENT_ERR|
|status|SENT_EXC|
|status|SENTX|
|status|SENTX_ERR|
|status|NSENT|
|status|BLCKD|
|status|BNCD|
|status|LIMIT|
|status|FAILD|
|status|CCWIN|
|status|DLVRD|
|status|READ|
|status|CLKD|
|status|RPLD|
|status|DELTD|
|status|RECEIVD|
|status|CONSUMED|
|status|FORWARDED|
|status|FORWARD_ERR|
|status|STATUS_FORWARD_ERR|
|status|STOPPED|
|status|RESUMED|

<h2 id="tocS_PBAddress">PBAddress</h2>
<!-- backwards compatibility -->
<a id="schemapbaddress"></a>
<a id="schema_PBAddress"></a>
<a id="tocSpbaddress"></a>
<a id="tocspbaddress"></a>

```json
{
  "city": "string",
  "country": "string",
  "countryCode": "string",
  "state": "string",
  "street": "string",
  "type": "string",
  "uuid": "string",
  "zip": "string"
}

```

PBAddress

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|city|string|true|none|none|
|country|string|true|none|none|
|countryCode|string|true|none|none|
|state|string|true|none|none|
|street|string|true|none|none|
|type|string|true|none|none|
|uuid|string|true|none|none|
|zip|string|true|none|none|

<h2 id="tocS_PBContactDoc">PBContactDoc</h2>
<!-- backwards compatibility -->
<a id="schemapbcontactdoc"></a>
<a id="schema_PBContactDoc"></a>
<a id="tocSpbcontactdoc"></a>
<a id="tocspbcontactdoc"></a>

```json
{
  "changestamp": 0,
  "contactId": "string",
  "csid": "string",
  "email": {
    "email": "string",
    "label": "string",
    "type": "string",
    "uuid": "string",
    "verified": true
  },
  "name": {
    "firstName": "string",
    "formattedName": "string",
    "lastName": "string",
    "middleName": "string"
  },
  "phone": {
    "country": "string",
    "countryCallingCode": "string",
    "ext": "string",
    "label": "string",
    "nationalNumber": "string",
    "phone": "string",
    "type": "string",
    "uuid": "string",
    "verified": true,
    "whatsAppId": "string"
  },
  "type": "SMS"
}

```

PBContactDoc

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|changestamp|integer(int64)|true|none|none|
|contactId|string|true|none|none|
|csid|string|true|none|none|
|email|[PBEmail](#schemapbemail)|true|none|none|
|name|[PBName](#schemapbname)|true|none|none|
|phone|[PBPhone](#schemapbphone)|true|none|none|
|type|string|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|type|SMS|
|type|RCS|
|type|OA|
|type|EMAIL|
|type|WHATSAPP|
|type|PUSH|
|type|FACEBOOK|
|type|TELEGRAM|
|type|WEBSITE|
|type|TWITTER|
|type|INSTAGRAM|
|type|APPLICATION|
|type|DUMMY|
|type|EMPTY|

<h2 id="tocS_PBDate">PBDate</h2>
<!-- backwards compatibility -->
<a id="schemapbdate"></a>
<a id="schema_PBDate"></a>
<a id="tocSpbdate"></a>
<a id="tocspbdate"></a>

```json
{
  "date": "string",
  "label": "string",
  "stamp": 0,
  "stampLocal": 0,
  "timeZone": "string",
  "type": "string",
  "uuid": "string"
}

```

PBDate

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|date|string|true|none|none|
|label|string|true|none|none|
|stamp|integer(int64)|true|none|none|
|stampLocal|integer(int64)|true|none|none|
|timeZone|string|true|none|none|
|type|string|true|none|none|
|uuid|string|true|none|none|

<h2 id="tocS_PBEmail">PBEmail</h2>
<!-- backwards compatibility -->
<a id="schemapbemail"></a>
<a id="schema_PBEmail"></a>
<a id="tocSpbemail"></a>
<a id="tocspbemail"></a>

```json
{
  "email": "string",
  "label": "string",
  "type": "string",
  "uuid": "string",
  "verified": true
}

```

PBEmail

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|email|string|true|none|none|
|label|string|true|none|none|
|type|string|true|none|none|
|uuid|string|true|none|none|
|verified|boolean|true|none|none|

<h2 id="tocS_PBLocation">PBLocation</h2>
<!-- backwards compatibility -->
<a id="schemapblocation"></a>
<a id="schema_PBLocation"></a>
<a id="tocSpblocation"></a>
<a id="tocspblocation"></a>

```json
{
  "address": "string",
  "latitude": "string",
  "longitude": "string",
  "name": "string",
  "url": "string"
}

```

PBLocation

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|address|string|true|none|none|
|latitude|string|true|none|none|
|longitude|string|true|none|none|
|name|string|true|none|none|
|url|string|true|none|none|

<h2 id="tocS_PBName">PBName</h2>
<!-- backwards compatibility -->
<a id="schemapbname"></a>
<a id="schema_PBName"></a>
<a id="tocSpbname"></a>
<a id="tocspbname"></a>

```json
{
  "firstName": "string",
  "formattedName": "string",
  "lastName": "string",
  "middleName": "string"
}

```

PBName

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|firstName|string|true|none|none|
|formattedName|string|true|none|none|
|lastName|string|true|none|none|
|middleName|string|true|none|none|

<h2 id="tocS_PBPhone">PBPhone</h2>
<!-- backwards compatibility -->
<a id="schemapbphone"></a>
<a id="schema_PBPhone"></a>
<a id="tocSpbphone"></a>
<a id="tocspbphone"></a>

```json
{
  "country": "string",
  "countryCallingCode": "string",
  "ext": "string",
  "label": "string",
  "nationalNumber": "string",
  "phone": "string",
  "type": "string",
  "uuid": "string",
  "verified": true,
  "whatsAppId": "string"
}

```

PBPhone

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|country|string|true|none|none|
|countryCallingCode|string|true|none|none|
|ext|string|true|none|none|
|label|string|true|none|none|
|nationalNumber|string|true|none|none|
|phone|string|true|none|none|
|type|string|true|none|none|
|uuid|string|true|none|none|
|verified|boolean|true|none|none|
|whatsAppId|string|true|none|none|

<h2 id="tocS_PBSocial">PBSocial</h2>
<!-- backwards compatibility -->
<a id="schemapbsocial"></a>
<a id="schema_PBSocial"></a>
<a id="tocSpbsocial"></a>
<a id="tocspbsocial"></a>

```json
{
  "service": "string",
  "userid": "string"
}

```

PBSocial

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|service|string|true|none|none|
|userid|string|true|none|none|

<h2 id="tocS_PBVCard">PBVCard</h2>
<!-- backwards compatibility -->
<a id="schemapbvcard"></a>
<a id="schema_PBVCard"></a>
<a id="tocSpbvcard"></a>
<a id="tocspbvcard"></a>

```json
{
  "addresses": [
    {
      "city": "string",
      "country": "string",
      "countryCode": "string",
      "state": "string",
      "street": "string",
      "type": "string",
      "uuid": "string",
      "zip": "string"
    }
  ],
  "dates": [
    {
      "date": "string",
      "label": "string",
      "stamp": 0,
      "stampLocal": 0,
      "timeZone": "string",
      "type": "string",
      "uuid": "string"
    }
  ],
  "emails": [
    {
      "email": "string",
      "label": "string",
      "type": "string",
      "uuid": "string",
      "verified": true
    }
  ],
  "ims": [
    {
      "service": "string",
      "userid": "string"
    }
  ],
  "locations": [
    {
      "address": "string",
      "latitude": "string",
      "longitude": "string",
      "name": "string",
      "url": "string"
    }
  ],
  "name": {
    "firstName": "string",
    "formattedName": "string",
    "lastName": "string",
    "middleName": "string"
  },
  "phones": [
    {
      "country": "string",
      "countryCallingCode": "string",
      "ext": "string",
      "label": "string",
      "nationalNumber": "string",
      "phone": "string",
      "type": "string",
      "uuid": "string",
      "verified": true,
      "whatsAppId": "string"
    }
  ],
  "urls": [
    {
      "label": "string",
      "type": "string",
      "url": "string",
      "uuid": "string"
    }
  ],
  "work": [
    {
      "company": "string",
      "department": "string",
      "label": "string",
      "title": "string"
    }
  ]
}

```

PBVCard

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|addresses|[[PBAddress](#schemapbaddress)]|true|none|none|
|dates|[[PBDate](#schemapbdate)]|true|none|none|
|emails|[[PBEmail](#schemapbemail)]|true|none|none|
|ims|[[PBSocial](#schemapbsocial)]|true|none|none|
|locations|[[PBLocation](#schemapblocation)]|true|none|none|
|name|[PBName](#schemapbname)|true|none|none|
|phones|[[PBPhone](#schemapbphone)]|true|none|none|
|urls|[[PBWebsite](#schemapbwebsite)]|true|none|none|
|work|[[PBWork](#schemapbwork)]|true|none|none|

<h2 id="tocS_PBWebsite">PBWebsite</h2>
<!-- backwards compatibility -->
<a id="schemapbwebsite"></a>
<a id="schema_PBWebsite"></a>
<a id="tocSpbwebsite"></a>
<a id="tocspbwebsite"></a>

```json
{
  "label": "string",
  "type": "string",
  "url": "string",
  "uuid": "string"
}

```

PBWebsite

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|label|string|true|none|none|
|type|string|true|none|none|
|url|string|true|none|none|
|uuid|string|true|none|none|

<h2 id="tocS_PBWork">PBWork</h2>
<!-- backwards compatibility -->
<a id="schemapbwork"></a>
<a id="schema_PBWork"></a>
<a id="tocSpbwork"></a>
<a id="tocspbwork"></a>

```json
{
  "company": "string",
  "department": "string",
  "label": "string",
  "title": "string"
}

```

PBWork

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|company|string|true|none|none|
|department|string|true|none|none|
|label|string|true|none|none|
|title|string|true|none|none|

<h2 id="tocS_Path">Path</h2>
<!-- backwards compatibility -->
<a id="schemapath"></a>
<a id="schema_Path"></a>
<a id="tocSpath"></a>
<a id="tocspath"></a>

```json
{
  "absolute": true,
  "fileName": {
    "absolute": true,
    "fileName": {},
    "fileSystem": {
      "fileStores": {},
      "open": true,
      "readOnly": true,
      "rootDirectories": {},
      "separator": "string",
      "userPrincipalLookupService": {}
    },
    "nameCount": 0,
    "parent": {},
    "root": {}
  },
  "fileSystem": {
    "fileStores": {},
    "open": true,
    "readOnly": true,
    "rootDirectories": {},
    "separator": "string",
    "userPrincipalLookupService": {}
  },
  "nameCount": 0,
  "parent": {
    "absolute": true,
    "fileName": {},
    "fileSystem": {
      "fileStores": {},
      "open": true,
      "readOnly": true,
      "rootDirectories": {},
      "separator": "string",
      "userPrincipalLookupService": {}
    },
    "nameCount": 0,
    "parent": {},
    "root": {}
  },
  "root": {
    "absolute": true,
    "fileName": {},
    "fileSystem": {
      "fileStores": {},
      "open": true,
      "readOnly": true,
      "rootDirectories": {},
      "separator": "string",
      "userPrincipalLookupService": {}
    },
    "nameCount": 0,
    "parent": {},
    "root": {}
  }
}

```

Path

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|absolute|boolean|true|none|none|
|fileName|[Path](#schemapath)|true|none|none|
|fileSystem|[FileSystem](#schemafilesystem)|true|none|none|
|nameCount|integer(int32)|true|none|none|
|parent|[Path](#schemapath)|true|none|none|
|root|[Path](#schemapath)|true|none|none|

<h2 id="tocS_PostManFile">PostManFile</h2>
<!-- backwards compatibility -->
<a id="schemapostmanfile"></a>
<a id="schema_PostManFile"></a>
<a id="tocSpostmanfile"></a>
<a id="tocspostmanfile"></a>

```json
{
  "body": "string",
  "content": "string",
  "contentLength": 0,
  "contentType": "string",
  "converter": "AMXFS",
  "empty": true,
  "extension": "string",
  "fileFormat": "PDF",
  "fileType": "IMAGE",
  "headers": {
    "property1": "string",
    "property2": "string"
  },
  "meta": {},
  "model": {},
  "name": "string",
  "options": {},
  "originalFilename": "string",
  "password": "string",
  "path": "string",
  "size": 0,
  "tempPath": {
    "absolute": true,
    "fileName": {},
    "fileSystem": {
      "fileStores": {},
      "open": true,
      "readOnly": true,
      "rootDirectories": {},
      "separator": "string",
      "userPrincipalLookupService": {}
    },
    "nameCount": 0,
    "parent": {},
    "root": {}
  },
  "template": {
    "code": "FEEDBACK",
    "data": {
      "amount": 10,
      "currency": "INR"
    },
    "id": "60d236c6142e53561cb7716c",
    "lang": "en_US",
    "linked": "string"
  },
  "thumb": "string",
  "title": "string",
  "url": "string"
}

```

PostManFile

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|body|string(byte)|true|none|none|
|content|string|true|none|none|
|contentLength|integer(int64)|true|none|none|
|contentType|string|true|none|none|
|converter|string|true|none|none|
|empty|boolean|true|none|none|
|extension|string|true|none|none|
|fileFormat|string|true|none|none|
|fileType|string|true|none|none|
|headers|object|true|none|none|
|» **additionalProperties**|string|false|none|none|
|meta|object|true|none|none|
|model|object|true|none|none|
|name|string|true|none|none|
|options|object|true|none|none|
|originalFilename|string|true|none|none|
|password|string|true|none|none|
|path|string|true|none|none|
|size|integer(int64)|true|none|none|
|tempPath|[Path](#schemapath)|true|none|none|
|template|[CommonTemplateMeta](#schemacommontemplatemeta)|true|none|none|
|thumb|string|true|none|none|
|title|string|true|none|none|
|url|string|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|converter|AMXFS|
|converter|FS|
|converter|FOP|
|converter|ITEXT5|
|converter|ITEXT7|
|converter|JASPER|
|fileFormat|PDF|
|fileFormat|CSV|
|fileFormat|PNG|
|fileFormat|JPEG|
|fileFormat|JPG|
|fileFormat|BMP|
|fileFormat|GIF|
|fileFormat|TIFF|
|fileFormat|TIF|
|fileFormat|WEBP|
|fileFormat|MP3|
|fileFormat|aac|
|fileFormat|AMR|
|fileFormat|OGG|
|fileFormat|OGG_PLUS|
|fileFormat|AUDIO_MP4|
|fileFormat|AUDIO_MPEG|
|fileFormat|AUDIO_WEBM|
|fileFormat|AUDIO_OPUS|
|fileFormat|AUDIO_WEBM_OPUS|
|fileFormat|MP4|
|fileFormat|VIDEO_3GPP|
|fileFormat|JSON|
|fileFormat|HTML|
|fileFormat|TEXT|
|fileFormat|UNKNOWN|
|fileType|IMAGE|
|fileType|VIDEO|
|fileType|AUDIO|
|fileType|TEXT|
|fileType|DOCUMENT|
|fileType|FILE|
|fileType|URL|

<h2 id="tocS_RestMapModel">RestMapModel</h2>
<!-- backwards compatibility -->
<a id="schemarestmapmodel"></a>
<a id="schema_RestMapModel"></a>
<a id="tocSrestmapmodel"></a>
<a id="tocsrestmapmodel"></a>

```json
{
  "meta": {},
  "request": {
    "body": {
      "empty": true,
      "first": {},
      "list": true,
      "map": true
    },
    "status": "string"
  },
  "response": {
    "body": {
      "empty": true,
      "first": {},
      "list": true,
      "map": true
    },
    "status": "string"
  }
}

```

RestMapModel

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|meta|object|true|none|none|
|request|[RestObjectRequest_MapModel_](#schemarestobjectrequest_mapmodel_)|true|none|none|
|response|[RestObjectRequest_MapModel_](#schemarestobjectrequest_mapmodel_)|true|none|none|

<h2 id="tocS_SessionAssigned">SessionAssigned</h2>
<!-- backwards compatibility -->
<a id="schemasessionassigned"></a>
<a id="schema_SessionAssigned"></a>
<a id="tocSsessionassigned"></a>
<a id="tocssessionassigned"></a>

```json
{
  "newAgent": "string",
  "newBot": "string",
  "newDept": "string",
  "oldAgent": "string",
  "oldBot": "string",
  "oldDept": "string"
}

```

SessionAssigned

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|newAgent|string|true|none|none|
|newBot|string|true|none|none|
|newDept|string|true|none|none|
|oldAgent|string|true|none|none|
|oldBot|string|true|none|none|
|oldDept|string|true|none|none|

<h2 id="tocS_SessionQueueAssignment">SessionQueueAssignment</h2>
<!-- backwards compatibility -->
<a id="schemasessionqueueassignment"></a>
<a id="schema_SessionQueueAssignment"></a>
<a id="tocSsessionqueueassignment"></a>
<a id="tocssessionqueueassignment"></a>

```json
{
  "agent": "external_bot",
  "note": "This small note briefing conversation so far",
  "params": {},
  "queue": "external_bot",
  "sessionId": "61f3810a02e14c0877fc1a32",
  "skills": [
    "dental",
    "ortho"
  ],
  "team": "external_bot"
}

```

SessionQueueAssignment

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|agent|string|false|none|Agent Code, applicable only if queue type is Agent|
|note|string|false|none|Routing Note|
|params|object|true|none|none|
|queue|string|true|none|Next queue where session should be routed|
|sessionId|string|true|none|Session to be routed|
|skills|[string]|false|none|Agent Skills, applicable only if queue type is Agent|
|team|string|false|none|Team Code, applicable only if queue type is Agent|

<h2 id="tocS_SessionRouted">SessionRouted</h2>
<!-- backwards compatibility -->
<a id="schemasessionrouted"></a>
<a id="schema_SessionRouted"></a>
<a id="tocSsessionrouted"></a>
<a id="tocssessionrouted"></a>

```json
{
  "params": {},
  "routingId": "string",
  "sessionStart": true,
  "sourceQueue": "string",
  "targetQueue": "string"
}

```

SessionRouted

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|params|object|true|none|Additional params sent by Router|
|routingId|string|true|none|none|
|sessionStart|boolean|true|none|none|
|sourceQueue|string|true|none|none|
|targetQueue|string|true|none|none|

<h2 id="tocS_SessionStatusClose">SessionStatusClose</h2>
<!-- backwards compatibility -->
<a id="schemasessionstatusclose"></a>
<a id="schema_SessionStatusClose"></a>
<a id="tocSsessionstatusclose"></a>
<a id="tocssessionstatusclose"></a>

```json
{
  "sessionId": "61f3810a02e14c0877fc1a32"
}

```

SessionStatusClose

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|sessionId|string|true|none|Session to be closed|

<h2 id="tocS_TagDocument">TagDocument</h2>
<!-- backwards compatibility -->
<a id="schematagdocument"></a>
<a id="schema_TagDocument"></a>
<a id="tocStagdocument"></a>
<a id="tocstagdocument"></a>

```json
{
  "categories": [
    "string"
  ],
  "cities": [
    "string"
  ],
  "countries": [
    "string"
  ],
  "langs": [
    "string"
  ],
  "locations": [
    "string"
  ],
  "organizations": [
    "string"
  ],
  "persons": [
    "string"
  ],
  "sentimentScore": 0,
  "sentiments": [
    "string"
  ],
  "weights": {
    "property1": 0,
    "property2": 0
  }
}

```

TagDocument

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|categories|[string]|true|none|none|
|cities|[string]|true|none|none|
|countries|[string]|true|none|none|
|langs|[string]|true|none|none|
|locations|[string]|true|none|none|
|organizations|[string]|true|none|none|
|persons|[string]|true|none|none|
|sentimentScore|integer(int32)|true|none|none|
|sentiments|[string]|true|none|none|
|weights|object|true|none|none|
|» **additionalProperties**|integer(int32)|false|none|none|

<h2 id="tocS_TmplElement">TmplElement</h2>
<!-- backwards compatibility -->
<a id="schematmplelement"></a>
<a id="schema_TmplElement"></a>
<a id="tocStmplelement"></a>
<a id="tocstmplelement"></a>

```json
{
  "action": "NAVIGATE",
  "code": "occupation",
  "desc": "What occupation you have",
  "label": "Occupation",
  "name": "string",
  "params": {
    "countryCode": "string"
  },
  "phone": "+91 9988776655",
  "shorturl": "http://url",
  "type": "QUICK_REPLY",
  "uid": 806799978207096,
  "url": "http://url",
  "variable": "data.var_1"
}

```

TmplElement

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|action|string|false|none|Required in case of WA Flows|
|code|string|false|none|key to be used programmatically|
|desc|string|false|none|Description of of element|
|label|string|false|none|Display Text to be used programmatically|
|name|string|true|none|none|
|params|[TmplElementParams](#schematmplelementparams)|true|none|none|
|phone|string|false|none|If type is set to PHONE_NUMBER|
|shorturl|string|false|none|If type is set to URL|
|type|string|false|none|Display Text|
|uid|string|false|none|Any UniqeId to be used|
|url|string|false|none|If type is set to URL|
|variable|string|false|none|dynamic variable|

#### Enumerated Values

|Property|Value|
|---|---|
|type|QUICK_REPLY|
|type|URL|
|type|PHONE_NUMBER|
|type|LOCATION_REQUEST|

<h2 id="tocS_TmplElementParams">TmplElementParams</h2>
<!-- backwards compatibility -->
<a id="schematmplelementparams"></a>
<a id="schema_TmplElementParams"></a>
<a id="tocStmplelementparams"></a>
<a id="tocstmplelementparams"></a>

```json
{
  "countryCode": "string"
}

```

TmplElementParams

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|countryCode|string|true|none|none|

<h2 id="tocS_TptInfo">TptInfo</h2>
<!-- backwards compatibility -->
<a id="schematptinfo"></a>
<a id="schema_TptInfo"></a>
<a id="tocStptinfo"></a>
<a id="tocstptinfo"></a>

```json
{
  "channelId": "string",
  "channelType": "string",
  "dltContentId": "string"
}

```

TptInfo

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|channelId|string|true|none|none|
|channelType|string|true|none|none|
|dltContentId|string|true|none|none|

<h2 id="tocS_UserPrincipalLookupService">UserPrincipalLookupService</h2>
<!-- backwards compatibility -->
<a id="schemauserprincipallookupservice"></a>
<a id="schema_UserPrincipalLookupService"></a>
<a id="tocSuserprincipallookupservice"></a>
<a id="tocsuserprincipallookupservice"></a>

```json
{}

```

UserPrincipalLookupService

### Properties

*None*

<h2 id="tocS_VCallMeta">VCallMeta</h2>
<!-- backwards compatibility -->
<a id="schemavcallmeta"></a>
<a id="schema_VCallMeta"></a>
<a id="tocSvcallmeta"></a>
<a id="tocsvcallmeta"></a>

```json
{
  "grantedAt": 0,
  "permission": true
}

```

VCallMeta

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|grantedAt|integer(int64)|true|none|none|
|permission|boolean|true|none|none|

<h2 id="tocS_WebhookUrlRequest">WebhookUrlRequest</h2>
<!-- backwards compatibility -->
<a id="schemawebhookurlrequest"></a>
<a id="schema_WebhookUrlRequest"></a>
<a id="tocSwebhookurlrequest"></a>
<a id="tocswebhookurlrequest"></a>

```json
{
  "url": "https://www.example.com/webhook"
}

```

WebhookUrlRequest

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|url|string|true|none|The webhook URL can either be: - the URL from your own application- or the partner|

<h2 id="tocS_ApiResponse_Attachment_object_">ApiResponse_Attachment_object_</h2>
<!-- backwards compatibility -->
<a id="schemaapiresponse_attachment_object_"></a>
<a id="schema_ApiResponse_Attachment_object_"></a>
<a id="tocSapiresponse_attachment_object_"></a>
<a id="tocsapiresponse_attachment_object_"></a>

```json
{
  "data": {
    "attachmentId": "23m234233232323",
    "drive": "Drive02",
    "mediaCaption": "Transaction Receipt",
    "mediaCode": "ABC_PROMO",
    "mediaId": "23m234233232323",
    "mediaIdExt": "23m234233232323ext",
    "mediaIdInline": "23m234233232323inline",
    "mediaMimeType": "image/png",
    "mediaName": "TransactionReceipt.pdf",
    "mediaSize": 245000,
    "mediaSrc": "https://client.service.com/docs/media/12.png",
    "mediaSubType": "IMAGE",
    "mediaTemplate": "Hi <b>John</b>, this is your <i>image</i>",
    "mediaTemplateStyle": "background-color:white;width:400px;min-height:200px",
    "mediaType": "IMAGE",
    "mediaURL": "https://client.service.com/docs/media/12.png"
  },
  "details": [
    {}
  ],
  "error": "string",
  "errors": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ],
  "exception": "string",
  "extra": {},
  "logs": [
    "string"
  ],
  "message": "This is success message in plain english",
  "messageKey": "MESSAGE_SUCCESS:MOBILE:12",
  "meta": {},
  "pagination": {
    "lastPage": 0,
    "nextPageUrl": "string",
    "pageNo": 0,
    "pageSize": 0,
    "prevPageUrl": "string",
    "sortBy": "string",
    "sortDir": "string",
    "total": 0
  },
  "params": {},
  "path": "/postman/email/send",
  "query": {},
  "redirectUrl": "/go/to/some/other/url.html",
  "results": [
    {
      "attachmentId": "23m234233232323",
      "drive": "Drive02",
      "mediaCaption": "Transaction Receipt",
      "mediaCode": "ABC_PROMO",
      "mediaId": "23m234233232323",
      "mediaIdExt": "23m234233232323ext",
      "mediaIdInline": "23m234233232323inline",
      "mediaMimeType": "image/png",
      "mediaName": "TransactionReceipt.pdf",
      "mediaSize": 245000,
      "mediaSrc": "https://client.service.com/docs/media/12.png",
      "mediaSubType": "IMAGE",
      "mediaTemplate": "Hi <b>John</b>, this is your <i>image</i>",
      "mediaTemplateStyle": "background-color:white;width:400px;min-height:200px",
      "mediaType": "IMAGE",
      "mediaURL": "https://client.service.com/docs/media/12.png"
    }
  ],
  "serverVersion": "string",
  "status": 200,
  "statusKey": "SUCCESS",
  "timestamp": 1541276788518,
  "traceid": "string",
  "traces": [
    {}
  ],
  "warningKey": "string",
  "warnings": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ]
}

```

ApiResponse«Attachment,object»

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|data|[Attachment](#schemaattachment)|true|none|none|
|details|[object]|true|none|none|
|error|string|true|none|none|
|errors|[[ApiFieldError](#schemaapifielderror)]|true|none|none|
|exception|string|true|none|none|
|extra|object|true|none|none|
|logs|[string]|true|none|none|
|message|string|true|none|none|
|messageKey|string|true|none|none|
|meta|object|true|none|none|
|pagination|[ApiPagination](#schemaapipagination)|true|none|none|
|params|object|true|none|none|
|path|string|true|none|none|
|query|object|true|none|none|
|redirectUrl|string|true|none|none|
|results|[[Attachment](#schemaattachment)]|true|none|none|
|serverVersion|string|true|none|none|
|status|string|true|none|none|
|statusKey|string|true|none|none|
|timestamp|integer(int64)|true|none|none|
|traceid|string|true|none|none|
|traces|[object]|true|none|none|
|warningKey|string|true|none|none|
|warnings|[[ApiFieldError](#schemaapifielderror)]|true|none|none|

<h2 id="tocS_ApiResponse_CampaignDto_object_">ApiResponse_CampaignDto_object_</h2>
<!-- backwards compatibility -->
<a id="schemaapiresponse_campaigndto_object_"></a>
<a id="schema_ApiResponse_CampaignDto_object_"></a>
<a id="tocSapiresponse_campaigndto_object_"></a>
<a id="tocsapiresponse_campaigndto_object_"></a>

```json
{
  "data": {
    "campaignId": "string",
    "campaignMode": {},
    "campaignTitle": "string",
    "channelId": "string",
    "contactType": "string",
    "resendType": "string",
    "templateCode": "string"
  },
  "details": [
    {}
  ],
  "error": "string",
  "errors": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ],
  "exception": "string",
  "extra": {},
  "logs": [
    "string"
  ],
  "message": "This is success message in plain english",
  "messageKey": "MESSAGE_SUCCESS:MOBILE:12",
  "meta": {},
  "pagination": {
    "lastPage": 0,
    "nextPageUrl": "string",
    "pageNo": 0,
    "pageSize": 0,
    "prevPageUrl": "string",
    "sortBy": "string",
    "sortDir": "string",
    "total": 0
  },
  "params": {},
  "path": "/postman/email/send",
  "query": {},
  "redirectUrl": "/go/to/some/other/url.html",
  "results": [
    {
      "campaignId": "string",
      "campaignMode": {},
      "campaignTitle": "string",
      "channelId": "string",
      "contactType": "string",
      "resendType": "string",
      "templateCode": "string"
    }
  ],
  "serverVersion": "string",
  "status": 200,
  "statusKey": "SUCCESS",
  "timestamp": 1541276788518,
  "traceid": "string",
  "traces": [
    {}
  ],
  "warningKey": "string",
  "warnings": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ]
}

```

ApiResponse«CampaignDto,object»

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|data|[CampaignDto](#schemacampaigndto)|true|none|none|
|details|[object]|true|none|none|
|error|string|true|none|none|
|errors|[[ApiFieldError](#schemaapifielderror)]|true|none|none|
|exception|string|true|none|none|
|extra|object|true|none|none|
|logs|[string]|true|none|none|
|message|string|true|none|none|
|messageKey|string|true|none|none|
|meta|object|true|none|none|
|pagination|[ApiPagination](#schemaapipagination)|true|none|none|
|params|object|true|none|none|
|path|string|true|none|none|
|query|object|true|none|none|
|redirectUrl|string|true|none|none|
|results|[[CampaignDto](#schemacampaigndto)]|true|none|none|
|serverVersion|string|true|none|none|
|status|string|true|none|none|
|statusKey|string|true|none|none|
|timestamp|integer(int64)|true|none|none|
|traceid|string|true|none|none|
|traces|[object]|true|none|none|
|warningKey|string|true|none|none|
|warnings|[[ApiFieldError](#schemaapifielderror)]|true|none|none|

<h2 id="tocS_ApiResponse_ClientApp_object_">ApiResponse_ClientApp_object_</h2>
<!-- backwards compatibility -->
<a id="schemaapiresponse_clientapp_object_"></a>
<a id="schema_ApiResponse_ClientApp_object_"></a>
<a id="tocSapiresponse_clientapp_object_"></a>
<a id="tocsapiresponse_clientapp_object_"></a>

```json
{
  "data": {
    "agentApp": true,
    "appHook": "string",
    "appHookFrwrd": "string",
    "appMode": "string",
    "appType": "string",
    "config": {},
    "customApp": true,
    "disabled": true,
    "feedbackApp": true,
    "forward": "string",
    "id": "string",
    "key": "string",
    "keyName": "string",
    "keyVersion": "string",
    "preDefinedBot": true,
    "props": {},
    "queue": "string",
    "readOnly": true,
    "secret": {},
    "shared": true,
    "timeOutPossible": true,
    "type": "string",
    "version": 0,
    "webhook": "string",
    "webhookApp": true
  },
  "details": [
    {}
  ],
  "error": "string",
  "errors": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ],
  "exception": "string",
  "extra": {},
  "logs": [
    "string"
  ],
  "message": "This is success message in plain english",
  "messageKey": "MESSAGE_SUCCESS:MOBILE:12",
  "meta": {},
  "pagination": {
    "lastPage": 0,
    "nextPageUrl": "string",
    "pageNo": 0,
    "pageSize": 0,
    "prevPageUrl": "string",
    "sortBy": "string",
    "sortDir": "string",
    "total": 0
  },
  "params": {},
  "path": "/postman/email/send",
  "query": {},
  "redirectUrl": "/go/to/some/other/url.html",
  "results": [
    {
      "agentApp": true,
      "appHook": "string",
      "appHookFrwrd": "string",
      "appMode": "string",
      "appType": "string",
      "config": {},
      "customApp": true,
      "disabled": true,
      "feedbackApp": true,
      "forward": "string",
      "id": "string",
      "key": "string",
      "keyName": "string",
      "keyVersion": "string",
      "preDefinedBot": true,
      "props": {},
      "queue": "string",
      "readOnly": true,
      "secret": {},
      "shared": true,
      "timeOutPossible": true,
      "type": "string",
      "version": 0,
      "webhook": "string",
      "webhookApp": true
    }
  ],
  "serverVersion": "string",
  "status": 200,
  "statusKey": "SUCCESS",
  "timestamp": 1541276788518,
  "traceid": "string",
  "traces": [
    {}
  ],
  "warningKey": "string",
  "warnings": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ]
}

```

ApiResponse«ClientApp,object»

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|data|[ClientApp](#schemaclientapp)|true|none|none|
|details|[object]|true|none|none|
|error|string|true|none|none|
|errors|[[ApiFieldError](#schemaapifielderror)]|true|none|none|
|exception|string|true|none|none|
|extra|object|true|none|none|
|logs|[string]|true|none|none|
|message|string|true|none|none|
|messageKey|string|true|none|none|
|meta|object|true|none|none|
|pagination|[ApiPagination](#schemaapipagination)|true|none|none|
|params|object|true|none|none|
|path|string|true|none|none|
|query|object|true|none|none|
|redirectUrl|string|true|none|none|
|results|[[ClientApp](#schemaclientapp)]|true|none|none|
|serverVersion|string|true|none|none|
|status|string|true|none|none|
|statusKey|string|true|none|none|
|timestamp|integer(int64)|true|none|none|
|traceid|string|true|none|none|
|traces|[object]|true|none|none|
|warningKey|string|true|none|none|
|warnings|[[ApiFieldError](#schemaapifielderror)]|true|none|none|

<h2 id="tocS_ApiResponse_CompanyVarsConfigDoc_object_">ApiResponse_CompanyVarsConfigDoc_object_</h2>
<!-- backwards compatibility -->
<a id="schemaapiresponse_companyvarsconfigdoc_object_"></a>
<a id="schema_ApiResponse_CompanyVarsConfigDoc_object_"></a>
<a id="tocSapiresponse_companyvarsconfigdoc_object_"></a>
<a id="tocsapiresponse_companyvarsconfigdoc_object_"></a>

```json
{
  "data": {
    "description": "string",
    "disabled": true,
    "domain": "string",
    "empty": true,
    "group": "string",
    "id": "string",
    "key": "string",
    "missing": true,
    "present": true,
    "primary": true,
    "server": "string",
    "shared": true,
    "type": "string",
    "value": {}
  },
  "details": [
    {}
  ],
  "error": "string",
  "errors": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ],
  "exception": "string",
  "extra": {},
  "logs": [
    "string"
  ],
  "message": "This is success message in plain english",
  "messageKey": "MESSAGE_SUCCESS:MOBILE:12",
  "meta": {},
  "pagination": {
    "lastPage": 0,
    "nextPageUrl": "string",
    "pageNo": 0,
    "pageSize": 0,
    "prevPageUrl": "string",
    "sortBy": "string",
    "sortDir": "string",
    "total": 0
  },
  "params": {},
  "path": "/postman/email/send",
  "query": {},
  "redirectUrl": "/go/to/some/other/url.html",
  "results": [
    {
      "description": "string",
      "disabled": true,
      "domain": "string",
      "empty": true,
      "group": "string",
      "id": "string",
      "key": "string",
      "missing": true,
      "present": true,
      "primary": true,
      "server": "string",
      "shared": true,
      "type": "string",
      "value": {}
    }
  ],
  "serverVersion": "string",
  "status": 200,
  "statusKey": "SUCCESS",
  "timestamp": 1541276788518,
  "traceid": "string",
  "traces": [
    {}
  ],
  "warningKey": "string",
  "warnings": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ]
}

```

ApiResponse«CompanyVarsConfigDoc,object»

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|data|[CompanyVarsConfigDoc](#schemacompanyvarsconfigdoc)|true|none|none|
|details|[object]|true|none|none|
|error|string|true|none|none|
|errors|[[ApiFieldError](#schemaapifielderror)]|true|none|none|
|exception|string|true|none|none|
|extra|object|true|none|none|
|logs|[string]|true|none|none|
|message|string|true|none|none|
|messageKey|string|true|none|none|
|meta|object|true|none|none|
|pagination|[ApiPagination](#schemaapipagination)|true|none|none|
|params|object|true|none|none|
|path|string|true|none|none|
|query|object|true|none|none|
|redirectUrl|string|true|none|none|
|results|[[CompanyVarsConfigDoc](#schemacompanyvarsconfigdoc)]|true|none|none|
|serverVersion|string|true|none|none|
|status|string|true|none|none|
|statusKey|string|true|none|none|
|timestamp|integer(int64)|true|none|none|
|traceid|string|true|none|none|
|traces|[object]|true|none|none|
|warningKey|string|true|none|none|
|warnings|[[ApiFieldError](#schemaapifielderror)]|true|none|none|

<h2 id="tocS_ApiResponse_DigitalEventDto_object_">ApiResponse_DigitalEventDto_object_</h2>
<!-- backwards compatibility -->
<a id="schemaapiresponse_digitaleventdto_object_"></a>
<a id="schema_ApiResponse_DigitalEventDto_object_"></a>
<a id="tocSapiresponse_digitaleventdto_object_"></a>
<a id="tocsapiresponse_digitaleventdto_object_"></a>

```json
{
  "data": {
    "eventName": "CUSTOMER_CREATED",
    "id": 1234567,
    "links": [
      {
        "linkName": "string",
        "linkType": "string",
        "linkValue": "string"
      }
    ]
  },
  "details": [
    {}
  ],
  "error": "string",
  "errors": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ],
  "exception": "string",
  "extra": {},
  "logs": [
    "string"
  ],
  "message": "This is success message in plain english",
  "messageKey": "MESSAGE_SUCCESS:MOBILE:12",
  "meta": {},
  "pagination": {
    "lastPage": 0,
    "nextPageUrl": "string",
    "pageNo": 0,
    "pageSize": 0,
    "prevPageUrl": "string",
    "sortBy": "string",
    "sortDir": "string",
    "total": 0
  },
  "params": {},
  "path": "/postman/email/send",
  "query": {},
  "redirectUrl": "/go/to/some/other/url.html",
  "results": [
    {
      "eventName": "CUSTOMER_CREATED",
      "id": 1234567,
      "links": [
        {
          "linkName": "string",
          "linkType": "string",
          "linkValue": "string"
        }
      ]
    }
  ],
  "serverVersion": "string",
  "status": 200,
  "statusKey": "SUCCESS",
  "timestamp": 1541276788518,
  "traceid": "string",
  "traces": [
    {}
  ],
  "warningKey": "string",
  "warnings": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ]
}

```

ApiResponse«DigitalEventDto,object»

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|data|[DigitalEventDto](#schemadigitaleventdto)|true|none|none|
|details|[object]|true|none|none|
|error|string|true|none|none|
|errors|[[ApiFieldError](#schemaapifielderror)]|true|none|none|
|exception|string|true|none|none|
|extra|object|true|none|none|
|logs|[string]|true|none|none|
|message|string|true|none|none|
|messageKey|string|true|none|none|
|meta|object|true|none|none|
|pagination|[ApiPagination](#schemaapipagination)|true|none|none|
|params|object|true|none|none|
|path|string|true|none|none|
|query|object|true|none|none|
|redirectUrl|string|true|none|none|
|results|[[DigitalEventDto](#schemadigitaleventdto)]|true|none|none|
|serverVersion|string|true|none|none|
|status|string|true|none|none|
|statusKey|string|true|none|none|
|timestamp|integer(int64)|true|none|none|
|traceid|string|true|none|none|
|traces|[object]|true|none|none|
|warningKey|string|true|none|none|
|warnings|[[ApiFieldError](#schemaapifielderror)]|true|none|none|

<h2 id="tocS_ApiResponse_DigitalObjectDto_object_">ApiResponse_DigitalObjectDto_object_</h2>
<!-- backwards compatibility -->
<a id="schemaapiresponse_digitalobjectdto_object_"></a>
<a id="schema_ApiResponse_DigitalObjectDto_object_"></a>
<a id="tocSapiresponse_digitalobjectdto_object_"></a>
<a id="tocsapiresponse_digitalobjectdto_object_"></a>

```json
{
  "data": {
    "data": {},
    "id": "string",
    "links": [
      {
        "linkName": "string",
        "linkType": "string",
        "linkValue": "string"
      }
    ],
    "type": "string"
  },
  "details": [
    {}
  ],
  "error": "string",
  "errors": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ],
  "exception": "string",
  "extra": {},
  "logs": [
    "string"
  ],
  "message": "This is success message in plain english",
  "messageKey": "MESSAGE_SUCCESS:MOBILE:12",
  "meta": {},
  "pagination": {
    "lastPage": 0,
    "nextPageUrl": "string",
    "pageNo": 0,
    "pageSize": 0,
    "prevPageUrl": "string",
    "sortBy": "string",
    "sortDir": "string",
    "total": 0
  },
  "params": {},
  "path": "/postman/email/send",
  "query": {},
  "redirectUrl": "/go/to/some/other/url.html",
  "results": [
    {
      "data": {},
      "id": "string",
      "links": [
        {
          "linkName": "string",
          "linkType": "string",
          "linkValue": "string"
        }
      ],
      "type": "string"
    }
  ],
  "serverVersion": "string",
  "status": 200,
  "statusKey": "SUCCESS",
  "timestamp": 1541276788518,
  "traceid": "string",
  "traces": [
    {}
  ],
  "warningKey": "string",
  "warnings": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ]
}

```

ApiResponse«DigitalObjectDto,object»

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|data|[DigitalObjectDto](#schemadigitalobjectdto)|true|none|none|
|details|[object]|true|none|none|
|error|string|true|none|none|
|errors|[[ApiFieldError](#schemaapifielderror)]|true|none|none|
|exception|string|true|none|none|
|extra|object|true|none|none|
|logs|[string]|true|none|none|
|message|string|true|none|none|
|messageKey|string|true|none|none|
|meta|object|true|none|none|
|pagination|[ApiPagination](#schemaapipagination)|true|none|none|
|params|object|true|none|none|
|path|string|true|none|none|
|query|object|true|none|none|
|redirectUrl|string|true|none|none|
|results|[[DigitalObjectDto](#schemadigitalobjectdto)]|true|none|none|
|serverVersion|string|true|none|none|
|status|string|true|none|none|
|statusKey|string|true|none|none|
|timestamp|integer(int64)|true|none|none|
|traceid|string|true|none|none|
|traces|[object]|true|none|none|
|warningKey|string|true|none|none|
|warnings|[[ApiFieldError](#schemaapifielderror)]|true|none|none|

<h2 id="tocS_ApiResponse_HSMTemplateDoc_object_">ApiResponse_HSMTemplateDoc_object_</h2>
<!-- backwards compatibility -->
<a id="schemaapiresponse_hsmtemplatedoc_object_"></a>
<a id="schema_ApiResponse_HSMTemplateDoc_object_"></a>
<a id="tocSapiresponse_hsmtemplatedoc_object_"></a>
<a id="tocsapiresponse_hsmtemplatedoc_object_"></a>

```json
{
  "data": {
    "approved": [
      {
        "channelId": "string",
        "status": "string",
        "templateId": "string"
      }
    ],
    "attachments": [
      {
        "attachmentId": "23m234233232323",
        "drive": "Drive02",
        "mediaCaption": "Transaction Receipt",
        "mediaCode": "ABC_PROMO",
        "mediaId": "23m234233232323",
        "mediaIdExt": "23m234233232323ext",
        "mediaIdInline": "23m234233232323inline",
        "mediaMimeType": "image/png",
        "mediaName": "TransactionReceipt.pdf",
        "mediaSize": 245000,
        "mediaSrc": "https://client.service.com/docs/media/12.png",
        "mediaSubType": "IMAGE",
        "mediaTemplate": "Hi <b>John</b>, this is your <i>image</i>",
        "mediaTemplateStyle": "background-color:white;width:400px;min-height:200px",
        "mediaType": "IMAGE",
        "mediaURL": "https://client.service.com/docs/media/12.png"
      }
    ],
    "body": "string",
    "category": "string",
    "categorySubType": "string",
    "categoryType": "string",
    "code": "string",
    "contactType": "string",
    "createdBy": "string",
    "createdStamp": 0,
    "desc": "string",
    "footer": "string",
    "formatType": "string",
    "header": "string",
    "id": "string",
    "lang": "string",
    "meta": {},
    "model": {},
    "name": "string",
    "options": {},
    "profileVarMap": {},
    "readonly": true,
    "template": "string",
    "title": "string",
    "tptinfo": [
      {
        "channelId": "string",
        "channelType": "string",
        "dltContentId": "string"
      }
    ]
  },
  "details": [
    {}
  ],
  "error": "string",
  "errors": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ],
  "exception": "string",
  "extra": {},
  "logs": [
    "string"
  ],
  "message": "This is success message in plain english",
  "messageKey": "MESSAGE_SUCCESS:MOBILE:12",
  "meta": {},
  "pagination": {
    "lastPage": 0,
    "nextPageUrl": "string",
    "pageNo": 0,
    "pageSize": 0,
    "prevPageUrl": "string",
    "sortBy": "string",
    "sortDir": "string",
    "total": 0
  },
  "params": {},
  "path": "/postman/email/send",
  "query": {},
  "redirectUrl": "/go/to/some/other/url.html",
  "results": [
    {
      "approved": [
        {
          "channelId": "string",
          "status": "string",
          "templateId": "string"
        }
      ],
      "attachments": [
        {
          "attachmentId": "23m234233232323",
          "drive": "Drive02",
          "mediaCaption": "Transaction Receipt",
          "mediaCode": "ABC_PROMO",
          "mediaId": "23m234233232323",
          "mediaIdExt": "23m234233232323ext",
          "mediaIdInline": "23m234233232323inline",
          "mediaMimeType": "image/png",
          "mediaName": "TransactionReceipt.pdf",
          "mediaSize": 245000,
          "mediaSrc": "https://client.service.com/docs/media/12.png",
          "mediaSubType": "IMAGE",
          "mediaTemplate": "Hi <b>John</b>, this is your <i>image</i>",
          "mediaTemplateStyle": "background-color:white;width:400px;min-height:200px",
          "mediaType": "IMAGE",
          "mediaURL": "https://client.service.com/docs/media/12.png"
        }
      ],
      "body": "string",
      "category": "string",
      "categorySubType": "string",
      "categoryType": "string",
      "code": "string",
      "contactType": "string",
      "createdBy": "string",
      "createdStamp": 0,
      "desc": "string",
      "footer": "string",
      "formatType": "string",
      "header": "string",
      "id": "string",
      "lang": "string",
      "meta": {},
      "model": {},
      "name": "string",
      "options": {},
      "profileVarMap": {},
      "readonly": true,
      "template": "string",
      "title": "string",
      "tptinfo": [
        {
          "channelId": "string",
          "channelType": "string",
          "dltContentId": "string"
        }
      ]
    }
  ],
  "serverVersion": "string",
  "status": 200,
  "statusKey": "SUCCESS",
  "timestamp": 1541276788518,
  "traceid": "string",
  "traces": [
    {}
  ],
  "warningKey": "string",
  "warnings": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ]
}

```

ApiResponse«HSMTemplateDoc,object»

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|data|[HSMTemplateDoc](#schemahsmtemplatedoc)|true|none|none|
|details|[object]|true|none|none|
|error|string|true|none|none|
|errors|[[ApiFieldError](#schemaapifielderror)]|true|none|none|
|exception|string|true|none|none|
|extra|object|true|none|none|
|logs|[string]|true|none|none|
|message|string|true|none|none|
|messageKey|string|true|none|none|
|meta|object|true|none|none|
|pagination|[ApiPagination](#schemaapipagination)|true|none|none|
|params|object|true|none|none|
|path|string|true|none|none|
|query|object|true|none|none|
|redirectUrl|string|true|none|none|
|results|[[HSMTemplateDoc](#schemahsmtemplatedoc)]|true|none|none|
|serverVersion|string|true|none|none|
|status|string|true|none|none|
|statusKey|string|true|none|none|
|timestamp|integer(int64)|true|none|none|
|traceid|string|true|none|none|
|traces|[object]|true|none|none|
|warningKey|string|true|none|none|
|warnings|[[ApiFieldError](#schemaapifielderror)]|true|none|none|

<h2 id="tocS_ApiResponse_MapModel_object_">ApiResponse_MapModel_object_</h2>
<!-- backwards compatibility -->
<a id="schemaapiresponse_mapmodel_object_"></a>
<a id="schema_ApiResponse_MapModel_object_"></a>
<a id="tocSapiresponse_mapmodel_object_"></a>
<a id="tocsapiresponse_mapmodel_object_"></a>

```json
{
  "data": {
    "empty": true,
    "first": {},
    "list": true,
    "map": true
  },
  "details": [
    {}
  ],
  "error": "string",
  "errors": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ],
  "exception": "string",
  "extra": {},
  "logs": [
    "string"
  ],
  "message": "This is success message in plain english",
  "messageKey": "MESSAGE_SUCCESS:MOBILE:12",
  "meta": {},
  "pagination": {
    "lastPage": 0,
    "nextPageUrl": "string",
    "pageNo": 0,
    "pageSize": 0,
    "prevPageUrl": "string",
    "sortBy": "string",
    "sortDir": "string",
    "total": 0
  },
  "params": {},
  "path": "/postman/email/send",
  "query": {},
  "redirectUrl": "/go/to/some/other/url.html",
  "results": [
    {
      "empty": true,
      "first": {},
      "list": true,
      "map": true
    }
  ],
  "serverVersion": "string",
  "status": 200,
  "statusKey": "SUCCESS",
  "timestamp": 1541276788518,
  "traceid": "string",
  "traces": [
    {}
  ],
  "warningKey": "string",
  "warnings": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ]
}

```

ApiResponse«MapModel,object»

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|data|[MapModel](#schemamapmodel)|true|none|none|
|details|[object]|true|none|none|
|error|string|true|none|none|
|errors|[[ApiFieldError](#schemaapifielderror)]|true|none|none|
|exception|string|true|none|none|
|extra|object|true|none|none|
|logs|[string]|true|none|none|
|message|string|true|none|none|
|messageKey|string|true|none|none|
|meta|object|true|none|none|
|pagination|[ApiPagination](#schemaapipagination)|true|none|none|
|params|object|true|none|none|
|path|string|true|none|none|
|query|object|true|none|none|
|redirectUrl|string|true|none|none|
|results|[[MapModel](#schemamapmodel)]|true|none|none|
|serverVersion|string|true|none|none|
|status|string|true|none|none|
|statusKey|string|true|none|none|
|timestamp|integer(int64)|true|none|none|
|traceid|string|true|none|none|
|traces|[object]|true|none|none|
|warningKey|string|true|none|none|
|warnings|[[ApiFieldError](#schemaapifielderror)]|true|none|none|

<h2 id="tocS_ApiResponse_MediaSign_object_">ApiResponse_MediaSign_object_</h2>
<!-- backwards compatibility -->
<a id="schemaapiresponse_mediasign_object_"></a>
<a id="schema_ApiResponse_MediaSign_object_"></a>
<a id="tocSapiresponse_mediasign_object_"></a>
<a id="tocsapiresponse_mediasign_object_"></a>

```json
{
  "data": {
    "attachmentId": "23m234233232323",
    "drive": "Drive02",
    "expiresIn": 0,
    "headers": {
      "property1": "string",
      "property2": "string"
    },
    "key": "string",
    "mediaCaption": "Transaction Receipt",
    "mediaCode": "ABC_PROMO",
    "mediaId": "23m234233232323",
    "mediaIdExt": "23m234233232323ext",
    "mediaIdInline": "23m234233232323inline",
    "mediaMimeType": "image/png",
    "mediaName": "TransactionReceipt.pdf",
    "mediaSize": 245000,
    "mediaSrc": "https://client.service.com/docs/media/12.png",
    "mediaSubType": "IMAGE",
    "mediaTemplate": "Hi <b>John</b>, this is your <i>image</i>",
    "mediaTemplateStyle": "background-color:white;width:400px;min-height:200px",
    "mediaType": "IMAGE",
    "mediaURL": "https://client.service.com/docs/media/12.png",
    "method": "string",
    "uploadUrl": "string"
  },
  "details": [
    {}
  ],
  "error": "string",
  "errors": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ],
  "exception": "string",
  "extra": {},
  "logs": [
    "string"
  ],
  "message": "This is success message in plain english",
  "messageKey": "MESSAGE_SUCCESS:MOBILE:12",
  "meta": {},
  "pagination": {
    "lastPage": 0,
    "nextPageUrl": "string",
    "pageNo": 0,
    "pageSize": 0,
    "prevPageUrl": "string",
    "sortBy": "string",
    "sortDir": "string",
    "total": 0
  },
  "params": {},
  "path": "/postman/email/send",
  "query": {},
  "redirectUrl": "/go/to/some/other/url.html",
  "results": [
    {
      "attachmentId": "23m234233232323",
      "drive": "Drive02",
      "expiresIn": 0,
      "headers": {
        "property1": "string",
        "property2": "string"
      },
      "key": "string",
      "mediaCaption": "Transaction Receipt",
      "mediaCode": "ABC_PROMO",
      "mediaId": "23m234233232323",
      "mediaIdExt": "23m234233232323ext",
      "mediaIdInline": "23m234233232323inline",
      "mediaMimeType": "image/png",
      "mediaName": "TransactionReceipt.pdf",
      "mediaSize": 245000,
      "mediaSrc": "https://client.service.com/docs/media/12.png",
      "mediaSubType": "IMAGE",
      "mediaTemplate": "Hi <b>John</b>, this is your <i>image</i>",
      "mediaTemplateStyle": "background-color:white;width:400px;min-height:200px",
      "mediaType": "IMAGE",
      "mediaURL": "https://client.service.com/docs/media/12.png",
      "method": "string",
      "uploadUrl": "string"
    }
  ],
  "serverVersion": "string",
  "status": 200,
  "statusKey": "SUCCESS",
  "timestamp": 1541276788518,
  "traceid": "string",
  "traces": [
    {}
  ],
  "warningKey": "string",
  "warnings": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ]
}

```

ApiResponse«MediaSign,object»

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|data|[MediaSign](#schemamediasign)|true|none|none|
|details|[object]|true|none|none|
|error|string|true|none|none|
|errors|[[ApiFieldError](#schemaapifielderror)]|true|none|none|
|exception|string|true|none|none|
|extra|object|true|none|none|
|logs|[string]|true|none|none|
|message|string|true|none|none|
|messageKey|string|true|none|none|
|meta|object|true|none|none|
|pagination|[ApiPagination](#schemaapipagination)|true|none|none|
|params|object|true|none|none|
|path|string|true|none|none|
|query|object|true|none|none|
|redirectUrl|string|true|none|none|
|results|[[MediaSign](#schemamediasign)]|true|none|none|
|serverVersion|string|true|none|none|
|status|string|true|none|none|
|statusKey|string|true|none|none|
|timestamp|integer(int64)|true|none|none|
|traceid|string|true|none|none|
|traces|[object]|true|none|none|
|warningKey|string|true|none|none|
|warnings|[[ApiFieldError](#schemaapifielderror)]|true|none|none|

<h2 id="tocS_ApiResponse_NexuzCustomerUpdate_object_">ApiResponse_NexuzCustomerUpdate_object_</h2>
<!-- backwards compatibility -->
<a id="schemaapiresponse_nexuzcustomerupdate_object_"></a>
<a id="schema_ApiResponse_NexuzCustomerUpdate_object_"></a>
<a id="tocSapiresponse_nexuzcustomerupdate_object_"></a>
<a id="tocsapiresponse_nexuzcustomerupdate_object_"></a>

```json
{
  "data": {
    "additionalInfo": {},
    "code": "string",
    "emails": [
      {
        "email": "string",
        "label": "string",
        "type": "string",
        "uuid": "string",
        "verified": true
      }
    ],
    "name": "string",
    "phones": [
      {
        "country": "string",
        "countryCallingCode": "string",
        "ext": "string",
        "label": "string",
        "nationalNumber": "string",
        "phone": "string",
        "type": "string",
        "uuid": "string",
        "verified": true,
        "whatsAppId": "string"
      }
    ]
  },
  "details": [
    {}
  ],
  "error": "string",
  "errors": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ],
  "exception": "string",
  "extra": {},
  "logs": [
    "string"
  ],
  "message": "This is success message in plain english",
  "messageKey": "MESSAGE_SUCCESS:MOBILE:12",
  "meta": {},
  "pagination": {
    "lastPage": 0,
    "nextPageUrl": "string",
    "pageNo": 0,
    "pageSize": 0,
    "prevPageUrl": "string",
    "sortBy": "string",
    "sortDir": "string",
    "total": 0
  },
  "params": {},
  "path": "/postman/email/send",
  "query": {},
  "redirectUrl": "/go/to/some/other/url.html",
  "results": [
    {
      "additionalInfo": {},
      "code": "string",
      "emails": [
        {
          "email": "string",
          "label": "string",
          "type": "string",
          "uuid": "string",
          "verified": true
        }
      ],
      "name": "string",
      "phones": [
        {
          "country": "string",
          "countryCallingCode": "string",
          "ext": "string",
          "label": "string",
          "nationalNumber": "string",
          "phone": "string",
          "type": "string",
          "uuid": "string",
          "verified": true,
          "whatsAppId": "string"
        }
      ]
    }
  ],
  "serverVersion": "string",
  "status": 200,
  "statusKey": "SUCCESS",
  "timestamp": 1541276788518,
  "traceid": "string",
  "traces": [
    {}
  ],
  "warningKey": "string",
  "warnings": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ]
}

```

ApiResponse«NexuzCustomerUpdate,object»

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|data|[NexuzCustomerUpdate](#schemanexuzcustomerupdate)|true|none|none|
|details|[object]|true|none|none|
|error|string|true|none|none|
|errors|[[ApiFieldError](#schemaapifielderror)]|true|none|none|
|exception|string|true|none|none|
|extra|object|true|none|none|
|logs|[string]|true|none|none|
|message|string|true|none|none|
|messageKey|string|true|none|none|
|meta|object|true|none|none|
|pagination|[ApiPagination](#schemaapipagination)|true|none|none|
|params|object|true|none|none|
|path|string|true|none|none|
|query|object|true|none|none|
|redirectUrl|string|true|none|none|
|results|[[NexuzCustomerUpdate](#schemanexuzcustomerupdate)]|true|none|none|
|serverVersion|string|true|none|none|
|status|string|true|none|none|
|statusKey|string|true|none|none|
|timestamp|integer(int64)|true|none|none|
|traceid|string|true|none|none|
|traces|[object]|true|none|none|
|warningKey|string|true|none|none|
|warnings|[[ApiFieldError](#schemaapifielderror)]|true|none|none|

<h2 id="tocS_ApiResponse_OutBoundReciept_object_">ApiResponse_OutBoundReciept_object_</h2>
<!-- backwards compatibility -->
<a id="schemaapiresponse_outboundreciept_object_"></a>
<a id="schema_ApiResponse_OutBoundReciept_object_"></a>
<a id="tocSapiresponse_outboundreciept_object_"></a>
<a id="tocsapiresponse_outboundreciept_object_"></a>

```json
{
  "data": {
    "campaignId": "string",
    "id": "gBEGkYiEB1VXAglK1ZEqA1YKPrU",
    "templateCode": "string",
    "templateId": "string",
    "type": "string"
  },
  "details": [
    {}
  ],
  "error": "string",
  "errors": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ],
  "exception": "string",
  "extra": {},
  "logs": [
    "string"
  ],
  "message": "This is success message in plain english",
  "messageKey": "MESSAGE_SUCCESS:MOBILE:12",
  "meta": {},
  "pagination": {
    "lastPage": 0,
    "nextPageUrl": "string",
    "pageNo": 0,
    "pageSize": 0,
    "prevPageUrl": "string",
    "sortBy": "string",
    "sortDir": "string",
    "total": 0
  },
  "params": {},
  "path": "/postman/email/send",
  "query": {},
  "redirectUrl": "/go/to/some/other/url.html",
  "results": [
    {
      "campaignId": "string",
      "id": "gBEGkYiEB1VXAglK1ZEqA1YKPrU",
      "templateCode": "string",
      "templateId": "string",
      "type": "string"
    }
  ],
  "serverVersion": "string",
  "status": 200,
  "statusKey": "SUCCESS",
  "timestamp": 1541276788518,
  "traceid": "string",
  "traces": [
    {}
  ],
  "warningKey": "string",
  "warnings": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ]
}

```

ApiResponse«OutBoundReciept,object»

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|data|[OutBoundReciept](#schemaoutboundreciept)|true|none|none|
|details|[object]|true|none|none|
|error|string|true|none|none|
|errors|[[ApiFieldError](#schemaapifielderror)]|true|none|none|
|exception|string|true|none|none|
|extra|object|true|none|none|
|logs|[string]|true|none|none|
|message|string|true|none|none|
|messageKey|string|true|none|none|
|meta|object|true|none|none|
|pagination|[ApiPagination](#schemaapipagination)|true|none|none|
|params|object|true|none|none|
|path|string|true|none|none|
|query|object|true|none|none|
|redirectUrl|string|true|none|none|
|results|[[OutBoundReciept](#schemaoutboundreciept)]|true|none|none|
|serverVersion|string|true|none|none|
|status|string|true|none|none|
|statusKey|string|true|none|none|
|timestamp|integer(int64)|true|none|none|
|traceid|string|true|none|none|
|traces|[object]|true|none|none|
|warningKey|string|true|none|none|
|warnings|[[ApiFieldError](#schemaapifielderror)]|true|none|none|

<h2 id="tocS_ApiResponse_OutboxMessage_object_">ApiResponse_OutboxMessage_object_</h2>
<!-- backwards compatibility -->
<a id="schemaapiresponse_outboxmessage_object_"></a>
<a id="schema_ApiResponse_OutboxMessage_object_"></a>
<a id="tocSapiresponse_outboxmessage_object_"></a>
<a id="tocsapiresponse_outboxmessage_object_"></a>

```json
{
  "data": {
    "action": "string",
    "attachments": [
      {
        "attachmentId": "23m234233232323",
        "drive": "Drive02",
        "mediaCaption": "Transaction Receipt",
        "mediaCode": "ABC_PROMO",
        "mediaId": "23m234233232323",
        "mediaIdExt": "23m234233232323ext",
        "mediaIdInline": "23m234233232323inline",
        "mediaMimeType": "image/png",
        "mediaName": "TransactionReceipt.pdf",
        "mediaSize": 245000,
        "mediaSrc": "https://client.service.com/docs/media/12.png",
        "mediaSubType": "IMAGE",
        "mediaTemplate": "Hi <b>John</b>, this is your <i>image</i>",
        "mediaTemplateStyle": "background-color:white;width:400px;min-height:200px",
        "mediaType": "IMAGE",
        "mediaURL": "https://client.service.com/docs/media/12.png"
      }
    ],
    "attempt": 0,
    "bulkSessionId": "string",
    "campaignTitle": "string",
    "cancelExisting": true,
    "collapseId": "string",
    "contact": {
      "channelType": "string",
      "contactId": "string",
      "contactType": "string",
      "csid": "string",
      "email": "string",
      "lane": "string",
      "name": "string",
      "phone": "string"
    },
    "contacts": [
      {
        "channelType": "string",
        "contactId": "wa919876543210",
        "contactType": "string",
        "country": "string",
        "csid": "string",
        "email": "John.Doe@company.co",
        "filters": [
          {
            "property1": {},
            "property2": {}
          }
        ],
        "keymap": [
          {
            "property1": "string",
            "property2": "string"
          }
        ],
        "lane": "string",
        "name": "John Doe",
        "phone": 919876543210,
        "prefix": "string",
        "tenant": "string",
        "userid": "string"
      }
    ],
    "csid": "string",
    "dump": {
      "meta": {},
      "request": {
        "body": {
          "empty": true,
          "first": {},
          "list": true,
          "map": true
        },
        "status": "string"
      },
      "response": {
        "body": {
          "empty": true,
          "first": {},
          "list": true,
          "map": true
        },
        "status": "string"
      }
    },
    "files": [
      null
    ],
    "filters": [
      "string"
    ],
    "footer": "string",
    "formatSubType": "string",
    "formatType": "string",
    "from": "string",
    "fromName": "string",
    "groupId": "string",
    "groupName": "string",
    "groups": [
      "string"
    ],
    "hsm": {
      "code": "FEEDBACK",
      "data": {
        "amount": 10,
        "currency": "INR"
      },
      "id": "60d236c6142e53561cb7716c",
      "lang": "en_US",
      "linked": "string"
    },
    "id": "string",
    "lines": [
      "string"
    ],
    "logs": [
      {}
    ],
    "message": "string",
    "messageId": "string",
    "messageIdExt": "string",
    "messageIdPre": "string",
    "messageIdRef": "string",
    "messageIdResend": "string",
    "messageTimestamp": 0,
    "meta": {},
    "model": {},
    "options": {},
    "order": {
      "orderId": "string",
      "status": "string",
      "statusBucket": "string",
      "statusCode": "string"
    },
    "origin": {
      "appType": "string",
      "appVenv": "string"
    },
    "priority": 0,
    "profileid": "string",
    "prompt": {
      "messageId": "string",
      "pageIndex": 0,
      "type": "string"
    },
    "queue": 0,
    "rawMessageFormat": {},
    "referenceKey": "string",
    "referral": {
      "body": "string",
      "bulkId": "string",
      "channelId": "string",
      "imageUrl": "string",
      "info": {},
      "mediaCaption": "string",
      "mediaName": "string",
      "mediaType": "string",
      "mediaUrl": "string",
      "messageId": "string",
      "messageIdExt": "string",
      "sessionId": "string",
      "sourceCategory": "campaign",
      "sourceId": "string",
      "sourceType": "feedback",
      "sourceUrl": "string",
      "templateCode": "string",
      "thumbUrl": "string",
      "title": "string"
    },
    "replyId": "string",
    "replyIdExt": "string",
    "replyTo": {},
    "resendBulkSessionId": "string",
    "resendType": "string",
    "route": {
      "queueCode": "string",
      "routerId": "string",
      "sendMode": "string",
      "senderApp": "string",
      "senderCode": "string",
      "senderType": "string"
    },
    "scheduler": {
      "data": {},
      "endAt": "string",
      "interval": "string",
      "repeat": true,
      "repeatCount": 0,
      "startAt": "string",
      "taskId": "string",
      "topic": "string"
    },
    "session": {
      "agent": "string",
      "bot": "string",
      "dept": "string",
      "firstMessage": true,
      "initMessage": true,
      "mode": "string",
      "queue": "string",
      "resolved": true,
      "routingId": "string",
      "sessionStamp": 0,
      "status": "string",
      "ticketHash": "string"
    },
    "sessionBulkId": "string",
    "sessionId": "string",
    "stamps": {
      "property1": 0,
      "property2": 0
    },
    "status": "SCHLD",
    "subject": "string",
    "superBulkSessionId": "string",
    "templateExt": {
      "code": "string",
      "template": {},
      "varMap": {}
    },
    "timeout": {
      "delivery": 0,
      "read": 0,
      "reply": 0
    },
    "timer": {
      "lastTime": 0,
      "logs": [
        {
          "duration": 0,
          "label": "string"
        }
      ]
    },
    "timestamp": 0,
    "to": [
      "string"
    ],
    "toBcc": [
      "string"
    ],
    "toCc": [
      "string"
    ],
    "toRecipients": [
      "string"
    ],
    "trace": [
      {}
    ],
    "type": "string",
    "vccards": [
      {
        "addresses": [
          {
            "city": "string",
            "country": "string",
            "countryCode": "string",
            "state": "string",
            "street": "string",
            "type": "string",
            "uuid": "string",
            "zip": "string"
          }
        ],
        "dates": [
          {
            "date": "string",
            "label": "string",
            "stamp": 0,
            "stampLocal": 0,
            "timeZone": "string",
            "type": "string",
            "uuid": "string"
          }
        ],
        "emails": [
          {
            "email": "string",
            "label": "string",
            "type": "string",
            "uuid": "string",
            "verified": true
          }
        ],
        "ims": [
          {
            "service": "string",
            "userid": "string"
          }
        ],
        "locations": [
          {
            "address": "string",
            "latitude": "string",
            "longitude": "string",
            "name": "string",
            "url": "string"
          }
        ],
        "name": {
          "firstName": "string",
          "formattedName": "string",
          "lastName": "string",
          "middleName": "string"
        },
        "phones": [
          {
            "country": "string",
            "countryCallingCode": "string",
            "ext": "string",
            "label": "string",
            "nationalNumber": "string",
            "phone": "string",
            "type": "string",
            "uuid": "string",
            "verified": true,
            "whatsAppId": "string"
          }
        ],
        "urls": [
          {
            "label": "string",
            "type": "string",
            "url": "string",
            "uuid": "string"
          }
        ],
        "work": [
          {
            "company": "string",
            "department": "string",
            "label": "string",
            "title": "string"
          }
        ]
      }
    ]
  },
  "details": [
    {}
  ],
  "error": "string",
  "errors": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ],
  "exception": "string",
  "extra": {},
  "logs": [
    "string"
  ],
  "message": "This is success message in plain english",
  "messageKey": "MESSAGE_SUCCESS:MOBILE:12",
  "meta": {},
  "pagination": {
    "lastPage": 0,
    "nextPageUrl": "string",
    "pageNo": 0,
    "pageSize": 0,
    "prevPageUrl": "string",
    "sortBy": "string",
    "sortDir": "string",
    "total": 0
  },
  "params": {},
  "path": "/postman/email/send",
  "query": {},
  "redirectUrl": "/go/to/some/other/url.html",
  "results": [
    {
      "action": "string",
      "attachments": [
        {
          "attachmentId": "23m234233232323",
          "drive": "Drive02",
          "mediaCaption": "Transaction Receipt",
          "mediaCode": "ABC_PROMO",
          "mediaId": "23m234233232323",
          "mediaIdExt": "23m234233232323ext",
          "mediaIdInline": "23m234233232323inline",
          "mediaMimeType": "image/png",
          "mediaName": "TransactionReceipt.pdf",
          "mediaSize": 245000,
          "mediaSrc": "https://client.service.com/docs/media/12.png",
          "mediaSubType": "IMAGE",
          "mediaTemplate": "Hi <b>John</b>, this is your <i>image</i>",
          "mediaTemplateStyle": "background-color:white;width:400px;min-height:200px",
          "mediaType": "IMAGE",
          "mediaURL": "https://client.service.com/docs/media/12.png"
        }
      ],
      "attempt": 0,
      "bulkSessionId": "string",
      "campaignTitle": "string",
      "cancelExisting": true,
      "collapseId": "string",
      "contact": {
        "channelType": "string",
        "contactId": "string",
        "contactType": "string",
        "csid": "string",
        "email": "string",
        "lane": "string",
        "name": "string",
        "phone": "string"
      },
      "contacts": [
        {
          "channelType": "string",
          "contactId": "wa919876543210",
          "contactType": "string",
          "country": "string",
          "csid": "string",
          "email": "John.Doe@company.co",
          "filters": [
            {
              "property1": {},
              "property2": {}
            }
          ],
          "keymap": [
            {
              "property1": "string",
              "property2": "string"
            }
          ],
          "lane": "string",
          "name": "John Doe",
          "phone": 919876543210,
          "prefix": "string",
          "tenant": "string",
          "userid": "string"
        }
      ],
      "csid": "string",
      "dump": {
        "meta": {},
        "request": {
          "body": {
            "empty": true,
            "first": {},
            "list": true,
            "map": true
          },
          "status": "string"
        },
        "response": {
          "body": {
            "empty": true,
            "first": {},
            "list": true,
            "map": true
          },
          "status": "string"
        }
      },
      "files": [
        null
      ],
      "filters": [
        "string"
      ],
      "footer": "string",
      "formatSubType": "string",
      "formatType": "string",
      "from": "string",
      "fromName": "string",
      "groupId": "string",
      "groupName": "string",
      "groups": [
        "string"
      ],
      "hsm": {
        "code": "FEEDBACK",
        "data": {
          "amount": 10,
          "currency": "INR"
        },
        "id": "60d236c6142e53561cb7716c",
        "lang": "en_US",
        "linked": "string"
      },
      "id": "string",
      "lines": [
        "string"
      ],
      "logs": [
        {}
      ],
      "message": "string",
      "messageId": "string",
      "messageIdExt": "string",
      "messageIdPre": "string",
      "messageIdRef": "string",
      "messageIdResend": "string",
      "messageTimestamp": 0,
      "meta": {},
      "model": {},
      "options": {},
      "order": {
        "orderId": "string",
        "status": "string",
        "statusBucket": "string",
        "statusCode": "string"
      },
      "origin": {
        "appType": "string",
        "appVenv": "string"
      },
      "priority": 0,
      "profileid": "string",
      "prompt": {
        "messageId": "string",
        "pageIndex": 0,
        "type": "string"
      },
      "queue": 0,
      "rawMessageFormat": {},
      "referenceKey": "string",
      "referral": {
        "body": "string",
        "bulkId": "string",
        "channelId": "string",
        "imageUrl": "string",
        "info": {},
        "mediaCaption": "string",
        "mediaName": "string",
        "mediaType": "string",
        "mediaUrl": "string",
        "messageId": "string",
        "messageIdExt": "string",
        "sessionId": "string",
        "sourceCategory": "campaign",
        "sourceId": "string",
        "sourceType": "feedback",
        "sourceUrl": "string",
        "templateCode": "string",
        "thumbUrl": "string",
        "title": "string"
      },
      "replyId": "string",
      "replyIdExt": "string",
      "replyTo": {},
      "resendBulkSessionId": "string",
      "resendType": "string",
      "route": {
        "queueCode": "string",
        "routerId": "string",
        "sendMode": "string",
        "senderApp": "string",
        "senderCode": "string",
        "senderType": "string"
      },
      "scheduler": {
        "data": {},
        "endAt": "string",
        "interval": "string",
        "repeat": true,
        "repeatCount": 0,
        "startAt": "string",
        "taskId": "string",
        "topic": "string"
      },
      "session": {
        "agent": "string",
        "bot": "string",
        "dept": "string",
        "firstMessage": true,
        "initMessage": true,
        "mode": "string",
        "queue": "string",
        "resolved": true,
        "routingId": "string",
        "sessionStamp": 0,
        "status": "string",
        "ticketHash": "string"
      },
      "sessionBulkId": "string",
      "sessionId": "string",
      "stamps": {
        "property1": 0,
        "property2": 0
      },
      "status": "SCHLD",
      "subject": "string",
      "superBulkSessionId": "string",
      "templateExt": {
        "code": "string",
        "template": {},
        "varMap": {}
      },
      "timeout": {
        "delivery": 0,
        "read": 0,
        "reply": 0
      },
      "timer": {
        "lastTime": 0,
        "logs": [
          {
            "duration": 0,
            "label": "string"
          }
        ]
      },
      "timestamp": 0,
      "to": [
        "string"
      ],
      "toBcc": [
        "string"
      ],
      "toCc": [
        "string"
      ],
      "toRecipients": [
        "string"
      ],
      "trace": [
        {}
      ],
      "type": "string",
      "vccards": [
        {
          "addresses": [
            {
              "city": "string",
              "country": "string",
              "countryCode": "string",
              "state": "string",
              "street": "string",
              "type": "string",
              "uuid": "string",
              "zip": "string"
            }
          ],
          "dates": [
            {
              "date": "string",
              "label": "string",
              "stamp": 0,
              "stampLocal": 0,
              "timeZone": "string",
              "type": "string",
              "uuid": "string"
            }
          ],
          "emails": [
            {
              "email": "string",
              "label": "string",
              "type": "string",
              "uuid": "string",
              "verified": true
            }
          ],
          "ims": [
            {
              "service": "string",
              "userid": "string"
            }
          ],
          "locations": [
            {
              "address": "string",
              "latitude": "string",
              "longitude": "string",
              "name": "string",
              "url": "string"
            }
          ],
          "name": {
            "firstName": "string",
            "formattedName": "string",
            "lastName": "string",
            "middleName": "string"
          },
          "phones": [
            {
              "country": "string",
              "countryCallingCode": "string",
              "ext": "string",
              "label": "string",
              "nationalNumber": "string",
              "phone": "string",
              "type": "string",
              "uuid": "string",
              "verified": true,
              "whatsAppId": "string"
            }
          ],
          "urls": [
            {
              "label": "string",
              "type": "string",
              "url": "string",
              "uuid": "string"
            }
          ],
          "work": [
            {
              "company": "string",
              "department": "string",
              "label": "string",
              "title": "string"
            }
          ]
        }
      ]
    }
  ],
  "serverVersion": "string",
  "status": 200,
  "statusKey": "SUCCESS",
  "timestamp": 1541276788518,
  "traceid": "string",
  "traces": [
    {}
  ],
  "warningKey": "string",
  "warnings": [
    {
      "body": {},
      "code": "string",
      "codeKey": "string",
      "codes": [
        "string"
      ],
      "description": "string",
      "descriptionKey": "string",
      "field": "string",
      "obzect": "string",
      "possibleValues": [
        {}
      ],
      "traceId": "string"
    }
  ]
}

```

ApiResponse«OutboxMessage,object»

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|data|[OutboxMessage](#schemaoutboxmessage)|true|none|none|
|details|[object]|true|none|none|
|error|string|true|none|none|
|errors|[[ApiFieldError](#schemaapifielderror)]|true|none|none|
|exception|string|true|none|none|
|extra|object|true|none|none|
|logs|[string]|true|none|none|
|message|string|true|none|none|
|messageKey|string|true|none|none|
|meta|object|true|none|none|
|pagination|[ApiPagination](#schemaapipagination)|true|none|none|
|params|object|true|none|none|
|path|string|true|none|none|
|query|object|true|none|none|
|redirectUrl|string|true|none|none|
|results|[[OutboxMessage](#schemaoutboxmessage)]|true|none|none|
|serverVersion|string|true|none|none|
|status|string|true|none|none|
|statusKey|string|true|none|none|
|timestamp|integer(int64)|true|none|none|
|traceid|string|true|none|none|
|traces|[object]|true|none|none|
|warningKey|string|true|none|none|
|warnings|[[ApiFieldError](#schemaapifielderror)]|true|none|none|

<h2 id="tocS_ApiResultsMetaCompactResponse_ChatMessageDTO_object_">ApiResultsMetaCompactResponse_ChatMessageDTO_object_</h2>
<!-- backwards compatibility -->
<a id="schemaapiresultsmetacompactresponse_chatmessagedto_object_"></a>
<a id="schema_ApiResultsMetaCompactResponse_ChatMessageDTO_object_"></a>
<a id="tocSapiresultsmetacompactresponse_chatmessagedto_object_"></a>
<a id="tocsapiresultsmetacompactresponse_chatmessagedto_object_"></a>

```json
{
  "message": "This is success message in plain english",
  "messageKey": "MESSAGE_SUCCESS:MOBILE:12",
  "meta": {},
  "pagination": {
    "lastPage": 0,
    "nextPageUrl": "string",
    "pageNo": 0,
    "pageSize": 0,
    "prevPageUrl": "string",
    "sortBy": "string",
    "sortDir": "string",
    "total": 0
  },
  "results": [
    {
      "action": "string",
      "attachments": [
        {
          "attachmentId": "23m234233232323",
          "drive": "Drive02",
          "mediaCaption": "Transaction Receipt",
          "mediaCode": "ABC_PROMO",
          "mediaId": "23m234233232323",
          "mediaIdExt": "23m234233232323ext",
          "mediaIdInline": "23m234233232323inline",
          "mediaMimeType": "image/png",
          "mediaName": "TransactionReceipt.pdf",
          "mediaSize": 245000,
          "mediaSrc": "https://client.service.com/docs/media/12.png",
          "mediaSubType": "IMAGE",
          "mediaTemplate": "Hi <b>John</b>, this is your <i>image</i>",
          "mediaTemplateStyle": "background-color:white;width:400px;min-height:200px",
          "mediaType": "IMAGE",
          "mediaURL": "https://client.service.com/docs/media/12.png"
        }
      ],
      "bulkSessionId": "string",
      "call": {
        "agentId": "string",
        "direction": "string",
        "duration": 0,
        "endStamp": 0,
        "event": "string",
        "id": "string",
        "sdpType": "string",
        "status": "string",
        "timestamp": 0
      },
      "contact": {
        "channelType": "string",
        "contactId": "wa919876543210",
        "contactType": "string",
        "country": "string",
        "createdBy": "string",
        "createdStamp": 0,
        "csid": "string",
        "email": "John.Doe@company.co",
        "emailVerified": true,
        "filters": [
          {
            "property1": {},
            "property2": {}
          }
        ],
        "firstInBoundStamp": 0,
        "firstOutBoundStamp": 0,
        "keymap": [
          {
            "property1": "string",
            "property2": "string"
          }
        ],
        "labelId": [
          "string"
        ],
        "lane": "string",
        "lastInBoundStamp": 0,
        "lastOptInStamp": 0,
        "lastOutBoundStamp": 0,
        "lastPushStamp": 0,
        "lastReplyStamp": 0,
        "name": "John Doe",
        "phone": 919876543210,
        "phoneVerified": true,
        "prefix": "string",
        "profile": {
          "code": "string",
          "contactId": "string",
          "email": "string",
          "id": "string",
          "labels": [
            {
              "format": "MM/DD/YY",
              "key": "CUSTOMER_TYPE",
              "name": "Customer Type",
              "type": "TEXT",
              "value": "Platinum"
            }
          ],
          "mobile": "string",
          "name": "string",
          "profileId": "string",
          "userId": "string"
        },
        "profilePic": "string",
        "sessionId": "string",
        "tenant": "string",
        "userid": "string",
        "vcallMeta": {
          "grantedAt": 0,
          "permission": true
        }
      },
      "form": {},
      "logs": [
        {}
      ],
      "messageId": "string",
      "messageIdExt": "string",
      "messageIdPre": "string",
      "messageIdRef": "string",
      "messageIdResend": "string",
      "messageRaw": "string",
      "messageTimestamp": 0,
      "messageTrail": "string",
      "meta": {},
      "name": "string",
      "options": {},
      "order": {
        "orderId": "string",
        "status": "string",
        "statusBucket": "string",
        "statusCode": "string"
      },
      "origin": {
        "appType": "string",
        "appVenv": "string"
      },
      "referral": {
        "body": "string",
        "bulkId": "string",
        "channelId": "string",
        "imageUrl": "string",
        "info": {},
        "mediaCaption": "string",
        "mediaName": "string",
        "mediaType": "string",
        "mediaUrl": "string",
        "messageId": "string",
        "messageIdExt": "string",
        "sessionId": "string",
        "sourceCategory": "campaign",
        "sourceId": "string",
        "sourceType": "feedback",
        "sourceUrl": "string",
        "templateCode": "string",
        "thumbUrl": "string",
        "title": "string"
      },
      "replyId": "string",
      "replyIdExt": "string",
      "route": {
        "queueCode": "string",
        "routerId": "string",
        "sendMode": "string",
        "senderApp": "string",
        "senderCode": "string",
        "senderType": "string"
      },
      "sender": "string",
      "sessionId": "string",
      "stamps": {
        "property1": 0,
        "property2": 0
      },
      "status": "string",
      "tags": {
        "categories": [
          "string"
        ],
        "cities": [
          "string"
        ],
        "countries": [
          "string"
        ],
        "langs": [
          "string"
        ],
        "locations": [
          "string"
        ],
        "organizations": [
          "string"
        ],
        "persons": [
          "string"
        ],
        "sentimentScore": 0,
        "sentiments": [
          "string"
        ],
        "weights": {
          "property1": 0,
          "property2": 0
        }
      },
      "template": "string",
      "templateId": "string",
      "text": "string",
      "timeout": {
        "delivery": 0,
        "read": 0,
        "reply": 0
      },
      "timer": {
        "lastTime": 0,
        "logs": [
          {
            "duration": 0,
            "label": "string"
          }
        ]
      },
      "timestamp": 0,
      "toBcc": [
        "string"
      ],
      "toCc": [
        "string"
      ],
      "toRecipients": [
        "string"
      ],
      "type": "string",
      "vccards": [
        {
          "addresses": [
            {
              "city": "string",
              "country": "string",
              "countryCode": "string",
              "state": "string",
              "street": "string",
              "type": "string",
              "uuid": "string",
              "zip": "string"
            }
          ],
          "dates": [
            {
              "date": "string",
              "label": "string",
              "stamp": 0,
              "stampLocal": 0,
              "timeZone": "string",
              "type": "string",
              "uuid": "string"
            }
          ],
          "emails": [
            {
              "email": "string",
              "label": "string",
              "type": "string",
              "uuid": "string",
              "verified": true
            }
          ],
          "ims": [
            {
              "service": "string",
              "userid": "string"
            }
          ],
          "locations": [
            {
              "address": "string",
              "latitude": "string",
              "longitude": "string",
              "name": "string",
              "url": "string"
            }
          ],
          "name": {
            "firstName": "string",
            "formattedName": "string",
            "lastName": "string",
            "middleName": "string"
          },
          "phones": [
            {
              "country": "string",
              "countryCallingCode": "string",
              "ext": "string",
              "label": "string",
              "nationalNumber": "string",
              "phone": "string",
              "type": "string",
              "uuid": "string",
              "verified": true,
              "whatsAppId": "string"
            }
          ],
          "urls": [
            {
              "label": "string",
              "type": "string",
              "url": "string",
              "uuid": "string"
            }
          ],
          "work": [
            {
              "company": "string",
              "department": "string",
              "label": "string",
              "title": "string"
            }
          ]
        }
      ]
    }
  ],
  "status": 200,
  "statusKey": "SUCCESS",
  "timestamp": 1541276788518,
  "traceid": "string"
}

```

ApiResultsMetaCompactResponse«ChatMessageDTO,object»

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|message|string|true|none|none|
|messageKey|string|true|none|none|
|meta|object|true|none|none|
|pagination|[ApiPagination](#schemaapipagination)|true|none|none|
|results|[[ChatMessageDTO](#schemachatmessagedto)]|true|none|none|
|status|string|true|none|none|
|statusKey|string|true|none|none|
|timestamp|integer(int64)|true|none|none|
|traceid|string|true|none|none|

<h2 id="tocS_ApiResultsMetaCompactResponse_InBoundEvent_object_">ApiResultsMetaCompactResponse_InBoundEvent_object_</h2>
<!-- backwards compatibility -->
<a id="schemaapiresultsmetacompactresponse_inboundevent_object_"></a>
<a id="schema_ApiResultsMetaCompactResponse_InBoundEvent_object_"></a>
<a id="tocSapiresultsmetacompactresponse_inboundevent_object_"></a>
<a id="tocsapiresultsmetacompactresponse_inboundevent_object_"></a>

```json
{
  "message": "This is success message in plain english",
  "messageKey": "MESSAGE_SUCCESS:MOBILE:12",
  "meta": {},
  "pagination": {
    "lastPage": 0,
    "nextPageUrl": "string",
    "pageNo": 0,
    "pageSize": 0,
    "prevPageUrl": "string",
    "sortBy": "string",
    "sortDir": "string",
    "total": 0
  },
  "results": [
    {
      "checksum": "string",
      "contact": {
        "channelType": "string",
        "contactId": "string",
        "contactType": "string",
        "csid": "string",
        "email": "string",
        "lane": "string",
        "name": "string",
        "phone": "string"
      },
      "contactId": "string",
      "eventCode": "string",
      "eventId": "string",
      "messageId": "string",
      "messageTimestamp": 0,
      "route": {
        "queueCode": "string",
        "routerId": "string",
        "sendMode": "string",
        "senderApp": "string",
        "senderCode": "string",
        "senderType": "string"
      },
      "session": {
        "agent": "string",
        "bot": "string",
        "dept": "string",
        "firstMessage": true,
        "initMessage": true,
        "mode": "string",
        "queue": "string",
        "resolved": true,
        "routingId": "string",
        "sessionStamp": 0,
        "status": "string",
        "ticketHash": "string"
      },
      "sessionAssigned": {
        "newAgent": "string",
        "newBot": "string",
        "newDept": "string",
        "oldAgent": "string",
        "oldBot": "string",
        "oldDept": "string"
      },
      "sessionBulkId": "string",
      "sessionId": "string",
      "sessionIds": [
        "string"
      ],
      "sessionRouted": {
        "params": {},
        "routingId": "string",
        "sessionStart": true,
        "sourceQueue": "string",
        "targetQueue": "string"
      },
      "timeout": {
        "delivery": 0,
        "read": 0,
        "reply": 0
      },
      "timestamp": 0,
      "trace": [
        {}
      ],
      "triggerType": "MESSAGE",
      "type": "SESSION_ROUTED"
    }
  ],
  "status": 200,
  "statusKey": "SUCCESS",
  "timestamp": 1541276788518,
  "traceid": "string"
}

```

ApiResultsMetaCompactResponse«InBoundEvent,object»

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|message|string|true|none|none|
|messageKey|string|true|none|none|
|meta|object|true|none|none|
|pagination|[ApiPagination](#schemaapipagination)|true|none|none|
|results|[[InBoundEvent](#schemainboundevent)]|true|none|none|
|status|string|true|none|none|
|statusKey|string|true|none|none|
|timestamp|integer(int64)|true|none|none|
|traceid|string|true|none|none|

<h2 id="tocS_ApiResultsMetaCompactResponse_MsgChannel_object_">ApiResultsMetaCompactResponse_MsgChannel_object_</h2>
<!-- backwards compatibility -->
<a id="schemaapiresultsmetacompactresponse_msgchannel_object_"></a>
<a id="schema_ApiResultsMetaCompactResponse_MsgChannel_object_"></a>
<a id="tocSapiresultsmetacompactresponse_msgchannel_object_"></a>
<a id="tocsapiresultsmetacompactresponse_msgchannel_object_"></a>

```json
{
  "message": "This is success message in plain english",
  "messageKey": "MESSAGE_SUCCESS:MOBILE:12",
  "meta": {},
  "pagination": {
    "lastPage": 0,
    "nextPageUrl": "string",
    "pageNo": 0,
    "pageSize": 0,
    "prevPageUrl": "string",
    "sortBy": "string",
    "sortDir": "string",
    "total": 0
  },
  "results": [
    {
      "channelId": "wa360:918828218374",
      "contactType": "WHATSAPP",
      "lane": 919999998888,
      "name": "Customer Support"
    }
  ],
  "status": 200,
  "statusKey": "SUCCESS",
  "timestamp": 1541276788518,
  "traceid": "string"
}

```

ApiResultsMetaCompactResponse«MsgChannel,object»

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|message|string|true|none|none|
|messageKey|string|true|none|none|
|meta|object|true|none|none|
|pagination|[ApiPagination](#schemaapipagination)|true|none|none|
|results|[[MsgChannel](#schemamsgchannel)]|true|none|none|
|status|string|true|none|none|
|statusKey|string|true|none|none|
|timestamp|integer(int64)|true|none|none|
|traceid|string|true|none|none|

<h2 id="tocS_ApiResultsMetaCompactResponse_PBContactDoc_object_">ApiResultsMetaCompactResponse_PBContactDoc_object_</h2>
<!-- backwards compatibility -->
<a id="schemaapiresultsmetacompactresponse_pbcontactdoc_object_"></a>
<a id="schema_ApiResultsMetaCompactResponse_PBContactDoc_object_"></a>
<a id="tocSapiresultsmetacompactresponse_pbcontactdoc_object_"></a>
<a id="tocsapiresultsmetacompactresponse_pbcontactdoc_object_"></a>

```json
{
  "message": "This is success message in plain english",
  "messageKey": "MESSAGE_SUCCESS:MOBILE:12",
  "meta": {},
  "pagination": {
    "lastPage": 0,
    "nextPageUrl": "string",
    "pageNo": 0,
    "pageSize": 0,
    "prevPageUrl": "string",
    "sortBy": "string",
    "sortDir": "string",
    "total": 0
  },
  "results": [
    {
      "changestamp": 0,
      "contactId": "string",
      "csid": "string",
      "email": {
        "email": "string",
        "label": "string",
        "type": "string",
        "uuid": "string",
        "verified": true
      },
      "name": {
        "firstName": "string",
        "formattedName": "string",
        "lastName": "string",
        "middleName": "string"
      },
      "phone": {
        "country": "string",
        "countryCallingCode": "string",
        "ext": "string",
        "label": "string",
        "nationalNumber": "string",
        "phone": "string",
        "type": "string",
        "uuid": "string",
        "verified": true,
        "whatsAppId": "string"
      },
      "type": "SMS"
    }
  ],
  "status": 200,
  "statusKey": "SUCCESS",
  "timestamp": 1541276788518,
  "traceid": "string"
}

```

ApiResultsMetaCompactResponse«PBContactDoc,object»

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|message|string|true|none|none|
|messageKey|string|true|none|none|
|meta|object|true|none|none|
|pagination|[ApiPagination](#schemaapipagination)|true|none|none|
|results|[[PBContactDoc](#schemapbcontactdoc)]|true|none|none|
|status|string|true|none|none|
|statusKey|string|true|none|none|
|timestamp|integer(int64)|true|none|none|
|traceid|string|true|none|none|

<h2 id="tocS_ApiResultsMetaCompactResponse_object_object_">ApiResultsMetaCompactResponse_object_object_</h2>
<!-- backwards compatibility -->
<a id="schemaapiresultsmetacompactresponse_object_object_"></a>
<a id="schema_ApiResultsMetaCompactResponse_object_object_"></a>
<a id="tocSapiresultsmetacompactresponse_object_object_"></a>
<a id="tocsapiresultsmetacompactresponse_object_object_"></a>

```json
{
  "message": "This is success message in plain english",
  "messageKey": "MESSAGE_SUCCESS:MOBILE:12",
  "meta": {},
  "pagination": {
    "lastPage": 0,
    "nextPageUrl": "string",
    "pageNo": 0,
    "pageSize": 0,
    "prevPageUrl": "string",
    "sortBy": "string",
    "sortDir": "string",
    "total": 0
  },
  "results": [
    {}
  ],
  "status": 200,
  "statusKey": "SUCCESS",
  "timestamp": 1541276788518,
  "traceid": "string"
}

```

ApiResultsMetaCompactResponse«object,object»

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|message|string|true|none|none|
|messageKey|string|true|none|none|
|meta|object|true|none|none|
|pagination|[ApiPagination](#schemaapipagination)|true|none|none|
|results|[object]|true|none|none|
|status|string|true|none|none|
|statusKey|string|true|none|none|
|timestamp|integer(int64)|true|none|none|
|traceid|string|true|none|none|

<h2 id="tocS_Iterable_FileStore_">Iterable_FileStore_</h2>
<!-- backwards compatibility -->
<a id="schemaiterable_filestore_"></a>
<a id="schema_Iterable_FileStore_"></a>
<a id="tocSiterable_filestore_"></a>
<a id="tocsiterable_filestore_"></a>

```json
{}

```

Iterable«FileStore»

### Properties

*None*

<h2 id="tocS_Iterable_Path_">Iterable_Path_</h2>
<!-- backwards compatibility -->
<a id="schemaiterable_path_"></a>
<a id="schema_Iterable_Path_"></a>
<a id="tocSiterable_path_"></a>
<a id="tocsiterable_path_"></a>

```json
{}

```

Iterable«Path»

### Properties

*None*

<h2 id="tocS_Map_string_object_">Map_string_object_</h2>
<!-- backwards compatibility -->
<a id="schemamap_string_object_"></a>
<a id="schema_Map_string_object_"></a>
<a id="tocSmap_string_object_"></a>
<a id="tocsmap_string_object_"></a>

```json
{
  "property1": {},
  "property2": {}
}

```

Map«string,object»

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|**additionalProperties**|object|false|none|none|

<h2 id="tocS_Map_string_string_">Map_string_string_</h2>
<!-- backwards compatibility -->
<a id="schemamap_string_string_"></a>
<a id="schema_Map_string_string_"></a>
<a id="tocSmap_string_string_"></a>
<a id="tocsmap_string_string_"></a>

```json
{
  "property1": "string",
  "property2": "string"
}

```

Map«string,string»

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|**additionalProperties**|string|false|none|none|

<h2 id="tocS_RestObjectRequest_MapModel_">RestObjectRequest_MapModel_</h2>
<!-- backwards compatibility -->
<a id="schemarestobjectrequest_mapmodel_"></a>
<a id="schema_RestObjectRequest_MapModel_"></a>
<a id="tocSrestobjectrequest_mapmodel_"></a>
<a id="tocsrestobjectrequest_mapmodel_"></a>

```json
{
  "body": {
    "empty": true,
    "first": {},
    "list": true,
    "map": true
  },
  "status": "string"
}

```

RestObjectRequest«MapModel»

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|body|[MapModel](#schemamapmodel)|true|none|none|
|status|string|true|none|none|

