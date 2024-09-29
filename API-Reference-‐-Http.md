## `Fetch\Http`

The `Http` class is a core component of the FetchPHP library that abstracts HTTP request handling using the Guzzle HTTP client. It provides methods for making both synchronous and asynchronous requests, while managing a reusable singleton instance of the Guzzle client.

### Properties

- **`protected static ?Client $client`**  
  A static property that holds an instance of the Guzzle client. By default, the client is `null` and is instantiated only when required, ensuring that all requests share the same client unless overridden.

---

### Methods

#### `static getClient(array $options = []): Client`

Returns the Guzzle client instance. If the client is `null`, it instantiates a new Guzzle client using the provided options.

- **Parameters**:
  - `array $options`: Optional. An array of options for configuring the Guzzle client. These options can include:
    - `base_uri`: Base URI for requests.
    - `timeout`: Request timeout in seconds.
    - `allow_redirects`: Whether to follow redirects (default: `true`).
    - `cookies`: Enable or disable cookies (default: `false`).
    - `verify`: SSL certificate verification (default: `true`).
    - `proxy`: Proxy settings for the client.

- **Returns**: 
  - `Client`: The Guzzle client instance.

#### `static setClient(Client $client): void`

Sets the Guzzle client instance manually. This method can be used to override the default client instance with a custom Guzzle client.

- **Parameters**:
  - `Client $client`: A custom Guzzle client instance to set.

- **Returns**: 
  - `void`

#### `static makeRequest(string $url, array $options, bool $async): PromiseInterface|Response`

The main method for performing HTTP requests. This method supports both synchronous and asynchronous requests, based on the `async` parameter. For asynchronous requests, it returns a Guzzle `PromiseInterface`, while for synchronous requests, it returns a `Response`.

- **Parameters**:
  - `string $url`: The URL to which the request is made.
  - `array $options`: Options for configuring the request. These can include:
    - `method`: The HTTP method (default: `'GET'`).
    - `headers`: An array of HTTP headers.
    - `body`: The request body.
    - `json`: JSON data to send as the request body (automatically sets `Content-Type: application/json`).
    - `multipart`: Multipart form data for file uploads.
    - `query`: Associative array of query parameters.
    - `auth`: HTTP Basic or Digest authentication credentials.
    - `timeout`, `allow_redirects`, `cookies`, `verify`, `proxy`: Additional Guzzle client options.
    - `client`: A custom Guzzle client instance (optional).
  - `bool $async`: Whether to make the request asynchronously (`true`) or synchronously (`false`).

- **Returns**:
  - `PromiseInterface` for asynchronous requests or `Response` for synchronous requests.

#### `protected static handleRequestException(RequestException $e): Response`

Handles exceptions thrown by Guzzle during an HTTP request and converts them into a `Response` object. This ensures consistent handling of errors within FetchPHP.

- **Parameters**:
  - `RequestException $e`: The exception thrown by Guzzle during the request.

- **Returns**:
  - `Response`: A `Response` object with the error details.

#### `protected static createErrorResponse(RequestException $e): Response`

Creates a mock error response for situations where no valid response is received from Guzzle. This method is used as a fallback when handling exceptions, returning a `500` HTTP status with the exception message as the body.

- **Parameters**:
  - `RequestException $e`: The exception that triggered the error response.

- **Returns**:
  - `Response`: A `Response` object with a 500 HTTP status and the exception message as the body.

---

### Usage Examples

#### Synchronous Request

```php
use Fetch\Http;

$response = Http::makeRequest('https://example.com/api/data', [
    'method' => 'GET',
], false);

$data = $response->json();
print_r($data);
```

This example makes a synchronous `GET` request and retrieves the JSON-decoded response.

#### Asynchronous Request

```php
use Fetch\Http;

$promise = Http::makeRequest('https://example.com/api/data', [
    'method' => 'GET',
], true);

$promise->then(function ($response) {
    $data = $response->json();
    print_r($data);
})->wait();
```

This example demonstrates an asynchronous `GET` request where the response is processed once the promise resolves.

#### Custom Guzzle Client

```php
use GuzzleHttp\Client;
use Fetch\Http;

$customClient = new Client([
    'base_uri' => 'https://api.example.com',
    'timeout' => 5.0,
]);

Http::setClient($customClient);

$response = Http::makeRequest('/data', [
    'method' => 'GET',
], false);

$data = $response->json();
print_r($data);
```

In this example, we create a custom Guzzle client and set it using `Http::setClient`. The request is then made using this custom client, ensuring the options defined for the client are applied to all requests.