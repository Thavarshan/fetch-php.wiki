The FetchPHP API provides a clean and intuitive interface for handling HTTP requests and responses using Guzzle as the underlying HTTP client. It mimics the JavaScript `fetch` API, making it familiar to developers accustomed to web development in JavaScript, while leveraging the robustness of Guzzle to handle both synchronous and asynchronous requests in PHP.

### Core Components

1. **`Http` Class**:
    - The `Http` class abstracts away the complexities of making HTTP requests using Guzzle. It provides methods for performing both synchronous and asynchronous requests while managing a reusable Guzzle client using the singleton pattern.
    - It optimizes performance by reusing the Guzzle client across requests, and also allows users to pass in a custom client for specific configurations.

2. **`Response` Class**:
    - The `Response` class wraps around Guzzle’s `ResponseInterface` and extends Symfony’s `Response` class to provide utilities for working with HTTP responses. It includes methods for parsing response bodies (e.g., `json()`, `text()`, `blob()`, `arrayBuffer()`), and status helpers (`ok()`, `isClientError()`, `isServerError()`).

3. **Global `fetch` and `fetch_async` Functions**:
    - The API exposes two main functions, `fetch` and `fetch_async`, for performing synchronous and asynchronous HTTP requests respectively. The deprecated `fetchAsync` is also provided for backward compatibility.

### Main Code

```php
<?php

use Fetch\Http;
use Fetch\Response;
use GuzzleHttp\Promise\PromiseInterface;

if (! function_exists('fetch')) {
    /**
     * Performs an HTTP request using Guzzle and returns a structured response.
     *
     * @param string $url
     * @param array  $options
     *
     * @return \Fetch\Response
     */
    function fetch(string $url, array $options = []): Response
    {
        return Http::makeRequest($url, $options, false);
    }
}

if (! function_exists('fetch_async')) {
    /**
     * Asynchronous version of the fetch function.
     *
     * @param string $url
     * @param array  $options
     *
     * @return \GuzzleHttp\Promise\PromiseInterface
     */
    function fetch_async(string $url, array $options = []): PromiseInterface
    {
        return Http::makeRequest($url, $options, async: true);
    }
}

if (! function_exists('fetchAsync')) {
    /**
     * Asynchronous version of the fetch function.
     *
     * @param string $url
     * @param array  $options
     *
     * @return \GuzzleHttp\Promise\PromiseInterface
     *
     * @deprecated v1.1.0 Use fetch_async instead
     */
    function fetchAsync(string $url, array $options = []): PromiseInterface
    {
        trigger_error('Function fetchAsync is deprecated. Use fetch_async instead.', \E_USER_DEPRECATED);

        return Http::makeRequest($url, $options, async: true);
    }
}
```

### Key Features

- **Synchronous and Asynchronous Requests**: 
  FetchPHP supports both synchronous and asynchronous HTTP requests using the `fetch` and `fetch_async` functions. The deprecated `fetchAsync` function is still available for backward compatibility but should be replaced with `fetch_async` in future implementations.
  
- **Singleton Guzzle Client**: 
  The Guzzle client is instantiated once and reused for subsequent requests, enhancing performance by avoiding redundant instantiations for multiple requests.

- **Custom Guzzle Client Support**: 
  Users can pass a custom Guzzle client in the `options` array, enabling more granular control over request configuration (e.g., setting a base URI, adding headers, etc.).

- **Response Parsing**: 
  The `Response` class provides convenient methods to process the response body as JSON, text, binary data, or a stream (blob).

- **Error Handling**: 
  Both synchronous and asynchronous requests are equipped with robust error handling mechanisms. The `Response` class includes methods to easily check response status and manage errors.

### Example Usage

#### Synchronous Request

```php
$response = fetch('https://jsonplaceholder.typicode.com/todos/1');

// Get JSON response
$data = $response->json();
print_r($data);
```

#### Asynchronous Request

```php
$promise = fetch_async('https://jsonplaceholder.typicode.com/todos/1');

$promise->then(function ($response) {
    $data = $response->json();
    print_r($data);
})->wait();
```

---

### Conclusion

FetchPHP provides a simplified, powerful way to make HTTP requests in PHP, combining the flexibility of Guzzle with a familiar, JavaScript-like API. The singleton pattern used for the Guzzle client ensures optimized performance, while the global `fetch` and `fetch_async` functions streamline both synchronous and asynchronous HTTP interactions. With its robust response handling and customizable client options, FetchPHP is ideal for developers looking to enhance their PHP applications with efficient, modern HTTP capabilities.