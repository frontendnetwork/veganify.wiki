<img width="80px" src="https://raw.githubusercontent.com/JokeNetwork/vegancheck.me/main/img/hero_icon.png" align="right" alt="VeganCheck Logo">

# VeganCheck.me API Documentation
<a href="https://github.com/sponsors/philipbrembeck"><img src="https://img.shields.io/badge/Sponsor%20on%20GitHub-white.svg?logo=githubsponsors" alt="Consider Sponsoring"></a>
<a href="https://www.paypal.com/donate/?hosted_button_id=J7TEA8GBPN536"><img src="https://shields.io/badge/VeganCheck.me-Donate%20with%20PayPal-blue?style=flat&labelColor=2c3e50&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAB4AAAAeCAYAAAA7MK6iAAAEs2lUWHRYTUw6Y29tLmFkb2JlLnhtcAAAAAAAPD94cGFja2V0IGJlZ2luPSLvu78iIGlkPSJXNU0wTXBDZWhpSHpyZVN6TlRjemtjOWQiPz4KPHg6eG1wbWV0YSB4bWxuczp4PSJhZG9iZTpuczptZXRhLyIgeDp4bXB0az0iWE1QIENvcmUgNS41LjAiPgogPHJkZjpSREYgeG1sbnM6cmRmPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5LzAyLzIyLXJkZi1zeW50YXgtbnMjIj4KICA8cmRmOkRlc2NyaXB0aW9uIHJkZjphYm91dD0iIgogICAgeG1sbnM6ZXhpZj0iaHR0cDovL25zLmFkb2JlLmNvbS9leGlmLzEuMC8iCiAgICB4bWxuczp0aWZmPSJodHRwOi8vbnMuYWRvYmUuY29tL3RpZmYvMS4wLyIKICAgIHhtbG5zOnBob3Rvc2hvcD0iaHR0cDovL25zLmFkb2JlLmNvbS9waG90b3Nob3AvMS4wLyIKICAgIHhtbG5zOnhtcD0iaHR0cDovL25zLmFkb2JlLmNvbS94YXAvMS4wLyIKICAgIHhtbG5zOnhtcE1NPSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvbW0vIgogICAgeG1sbnM6c3RFdnQ9Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC9zVHlwZS9SZXNvdXJjZUV2ZW50IyIKICAgZXhpZjpQaXhlbFhEaW1lbnNpb249IjMwIgogICBleGlmOlBpeGVsWURpbWVuc2lvbj0iMzAiCiAgIGV4aWY6Q29sb3JTcGFjZT0iMSIKICAgdGlmZjpJbWFnZVdpZHRoPSIzMCIKICAgdGlmZjpJbWFnZUxlbmd0aD0iMzAiCiAgIHRpZmY6UmVzb2x1dGlvblVuaXQ9IjIiCiAgIHRpZmY6WFJlc29sdXRpb249IjcyLzEiCiAgIHRpZmY6WVJlc29sdXRpb249IjcyLzEiCiAgIHBob3Rvc2hvcDpDb2xvck1vZGU9IjMiCiAgIHBob3Rvc2hvcDpJQ0NQcm9maWxlPSJzUkdCIElFQzYxOTY2LTIuMSIKICAgeG1wOk1vZGlmeURhdGU9IjIwMjEtMTEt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" alt="Donate"></a>
<a href="https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwiu55i698D0AhUBhv0HHREZAfQQFnoECAcQAQ&url=https%3A%2F%2Fworld.openfoodfacts.org%2Fdonate-to-open-food-facts&usg=AOvVaw0TQJPEYo7QsZ3ZCoob11bD"><img src="https://shields.io/badge/OpenFoodFacts-Donate%20with%20PayPal-blue?style=flat&labelColor=white&logo=data:image/png;base64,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" alt="Donate to OpenFoodFacts"></a>


## Introduction
The VeganCheck.me API is currently in it's early **alpha**-phase. 

The API combines **parts** of the [OpenFoodFacts Database](https://openfoodfacts.org/), the [OpenBeautyFacts Database](https://openbeautyfacts.org/), the [Brocade.io Database](https://brocade.io) and the [Open EAN/GTIN Database](https://opengtindb.org).
It gives out the following information about a product through the products EAN/UPC/GTIN code:

* Name of the product
* Is it vegan?
* Is it vegetarian?
* Does it contain palmoil?
* The nutriscore of the product
* If it has been tested on animals
* Where this data comes from

## How to use
### JSON End-Point
The APIs base path is `https://vegancheck.me/api/v0/product` and gives out a JSON response. 

### Authenticate
To use the API, you currently have to authenticate using the non-standard HTTP-Header `AUTH-KEY`.

For testing purposes, you can use the key "alpha", but as of now, it is limited to 5 requests/day. 
If you need your own key with a higher limit, please contact us at info@philip.media.

**Attention:** We're planning to drop the authentication and implement a general rate limit of 1,000 requests/day. 

### Parameters
The following parameters are available as of now:
| parameter | usage                               | method              |
|-----------|-------------------------------------|---------------------|
| product   | transmit the barcode of the product | url-parameter       |
| ean       | transmit the barcode of the product | post (form-encoded) |

* The URL-parameter `product` can be passed directly through the url of the request as in:
  ````bash
   curl -X GET https://vegancheck.me/api/v0/product?product={productcode}
  ````

* The post-parameter `ean` can be passed through the request together with a `form-encoded` header:
  ````bash
  curl -X POST \
    'https://vegancheck.me/api/v0/product' \
    --header 'AUTH-KEY: alpha' \
    --header 'Content-Type: application/x-www-form-urlencoded' \
    --data-urlencode 'ean={productcode}'
  ````

Both requests get you the exact same results and you can use the one you like more. At least one of those methods is required, otherwise the API will throw an error. 

### Responses
We use standardized HTTP status codes as responses. 
Depending on which language you want to use to implement the API in, you may have to disable error-handling or ignore errors.

#### Positive Response
A successful request will throw a result like this:
````json
{
  "code": "OK",
  "status": "200",
  "message": "Success",
  "data": {
    "name": "Testproduct",
    "is_vegan": "true",
    "is_vegetarian": "true",
    "contains_palmoil": "false",
    "nutriscore": "E",
    "not_tested_on_animals": "n/a",
    "data_source": {
      "database": "OpenFoodFacts",
      "uri": "https://world.openfoodfacts.org/product/..."
    }
  }
}
````
Please note:
* The field `nutriscore` will always return `n/a` when `data_source→database` is OpenBeautyFacts, Brocade.io or Open EAN Database. 
* The field `not_tested_on_animals` will always return `n/a` if `data_source→database` is **not** OpenBeautyFacts. 
* All fields, except `name`, will return `n/a` if `data_source→database` is Open EAN Database.
* `n/a` is not an error but just means that we don't have any data about the field.

#### Error responses
The following error responses can be expected:

* `400` - Missing required parameter, please make sure you sent at least one of the parameters mentioned in [Parameters](#Parameters):
  ````json
  {
    "code": "bad_request",
    "status": "400",
    "message": "Missing parameter: product"
  }
  ````
* `400` - Required parameter is empty, please make sure the parameter you sent wasn't empty:
  ````json
  {
    "code": "bad_request",
    "status": "400",
    "message": "Empty parameter: product"
  }
  ````
* `401` - Please make sure you sent the `AUTH-KEY` as a header:
  ````json
  {
    "code": "access_denied",
    "status": "401",
    "message": "Please use header AUTH-KEY to authorize."
  }
  ````
* `401` - The `AUTH-KEY` you sent is unknown:
  ````json
  {
    "code": "access_denied",
    "status": "401",
    "message": "AUTH-KEY not registered."
  }
  ````
* `404` - We couldn't find that product in the databases:
  ````json
  {
    "code": "not_found",
    "status": "404",
    "message": "Product was not found in database"
  }
  ````
* `429` - Your rate limit has exceeded. Please try again later/try another `AUTH-KEY`:
  ````json
  {
    "code": "ratelimit_exceeded",
    "status": "429",
    "message": "Try again after 24 hours"
  }
  ````

### Example codes

* Simple PHP request
  ````php
  <?php
  $opts = [
      "http" => [
          "method" => "GET",
          "header" => "AUTH-KEY: alpha\r\n",
          "ignore_errors" => true
      ]
  ];
  $context = stream_context_create($opts);
  $file = file_get_contents('https://vegancheck.me/api/v0/product?product=12345', false, $context);
  echo $file;
  ?>
  ````

* Simple Javascript Fetch request
  ````javascript
  let headersList = {
   "AUTH-KEY": "alpha"
  }

  let bodyContent = new FormData();
  bodyContent.append("ean", "12345");

  fetch("https://vegancheck.me/api/v0/product", { 
    method: "POST",
    body: bodyContent,
    headers: headersList
  }).then(function(response) {
    return response.text();
  }).then(function(data) {
    console.log(data);
  })
  ````

* Simple C# Request
  ````c#
  var client = new HttpClient();
  var request = new HttpRequestMessage();
  request.RequestUri = new Uri("https://vegancheck.me/api/v0/product");
  request.Method = HttpMethod.Post;

  request.Headers.Add("AUTH-KEY", "alpha");

  var content = new MultipartFormDataContent();
  content.Add(new StringContent("12345"), "ean");
  request.Content = content;

  var response = await client.SendAsync(request);
  var result = await response.Content.ReadAsStringAsync();
  Console.WriteLine(result);
  ````
