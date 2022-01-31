## Example codes
**Already available:** [Simple PHP](#simple-php-request) • [PHP](#php) • [Simple JavaScript](s#simple-javascript-fetch-request) • [JavaScript + HTML](#javascript--html) • [Simple Python](#simple-python-request) • [Python](#python) • [Simple C#](#simple-c-request)

**Coming up:** Vue.js • Angular.js • React.js • Feel free to contribute yourself!
***

Replace _alpha_ in the following examples with your own `AUTH-KEY` to make sure you're not getting a [429 error](https://github.com/JokeNetwork/vegancheck.me/wiki#error-responses).

Please use those examples only as a reference, always check if there is an error code thrown and validate your request.

### Simple requests
#### Simple PHP request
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

#### Simple Javascript Fetch request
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
#### Simple Python request
````py
import requests

reqUrl = "https://vegancheck.me/api/v0/product?product=12345"
headersList = {
 "AUTH-KEY": "alpha"
}
response = requests.request("POST", reqUrl, headers=headersList)
print(response.json())
````
#### Simple C# request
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

### Specific Requests
#### PHP
````php
<?php 
// Call with file_get_contents() [Discouraged]
$opts = [
      "http" => [
          "method" => "GET",
          "header" => "AUTH-KEY: alpha\r\n",
          "ignore_errors" => true
      ]
  ];
$context = stream_context_create($opts);
$file = file_get_contents('https://vegancheck.me/api/v0/product?product=12345', false, $context);
$json = json_decode($file);

echo $json->data->name.$json->data->is_vegan;
?>
````
````php
<?php
// Call with cURL
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, 'https://vegancheck.me/api/v0/product');
curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1);
curl_setopt($ch, CURLOPT_POST, 1);
curl_setopt($ch, CURLOPT_POSTFIELDS, '{"product": "12345"}');

$headers = array();
$headers[] = 'Auth-Key: alpha';
$headers[] = 'Content-Type: application/json';
curl_setopt($ch, CURLOPT_HTTPHEADER, $headers);

$resp = curl_exec($ch);
curl_close($ch);

$data = json_decode($resp);
$status = $data->status;

if ($status == "200"){
	echo $data->data->name.' '.$data->data->is_vegan;
}
elseif ($status == "404"){
	echo "Not found in database!";
}
elseif ($status == "429"){
	echo "Ratelimit exceeded for today :(";
}
?>
````
#### Javascript + HTML
  ````html
  <script>
  let headersList = {
      "AUTH-KEY": "alpha"
  };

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
      const obj = JSON.parse(data);
      document.getElementById("result").innerHTML = obj.data.name + ", " + obj.data.is_vegan;
  });
  </script>

  <p id="result"></p>
  ````

#### Python
````py
import requests

reqUrl = "https://vegancheck.me/api/v0/product?product=12345"
headersList = {
 "AUTH-KEY": "alpha"
}
response = requests.request("POST", reqUrl, headers=headersList)

name = response.json()['data']['name']
is_vegan = response.json()['data']['is_vegan']
print("Is '{}' vegan? {}".format(name, is_vegan))
````