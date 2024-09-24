## `Fetch\Response`

The `Response` class extends Symfony’s `Response` class and wraps around Guzzle’s `ResponseInterface` to provide a convenient API for handling HTTP responses in the FetchPHP library. This class allows easy access to the response body, headers, and status codes while offering additional methods for decoding the response as JSON, plain text, and binary data.

### Properties

- **`protected string $bodyContents`**  
  A string that stores the buffered content of the response body. This allows the body to be read multiple times without re-fetching it from the stream.

- **`protected ResponseInterface $guzzleResponse`**  
  The original Guzzle `ResponseInterface` object used to create the Fetch `Response` object.

---

### Methods

#### `__construct(ResponseInterface $guzzleResponse)`

Initializes the `Response` object using a Guzzle `ResponseInterface`. The body contents are buffered, and the status code and headers are inherited from the Guzzle response.

- **Parameters**:
  - `ResponseInterface $guzzleResponse`: The Guzzle response object from which to initialize the Fetch `Response`.

- **Returns**: 
  - `void`

#### `json(bool $assoc = true): mixed`

Decodes the response body as JSON. This method returns an associative array if `$assoc` is `true`, otherwise, it returns a standard object. If the response body is not valid JSON, an exception is thrown.

- **Parameters**:
  - `bool $assoc`: Optional. Whether to decode the JSON as an associative array (`true`) or as an object (`false`). Default is `true`.

- **Returns**: 
  - `mixed`: The JSON-decoded response body.

- **Throws**:
  - `RuntimeException` if the JSON cannot be decoded.

#### `text(): string`

Returns the body of the response as plain text.

- **Returns**: 
  - `string`: The plain text representation of the response body.

#### `blob(): resource|false`

Returns the body of the response as a stream resource (similar to a "blob" in JavaScript). This can be used for handling binary data. The stream is stored in memory and can be read or manipulated like a file.

- **Returns**: 
  - `resource|false`: A stream resource containing the response body or `false` if the stream cannot be created.

#### `arrayBuffer(): string`

Returns the body of the response as a binary string (array buffer).

- **Returns**: 
  - `string`: The binary string representation of the response body.

#### `statusText(): string`

Returns the HTTP status text (e.g., "OK" for a `200` response) based on the response status code. It utilizes Symfony's `$statusTexts` to map the status code to its corresponding text.

- **Returns**: 
  - `string`: The status text corresponding to the response’s status code.

#### `ok(): bool`

Checks whether the response was successful by evaluating if the status code is in the `200-299` range.

- **Returns**: 
  - `bool`: `true` if the response status code is between `200` and `299`, otherwise `false`.

#### `isInformational(): bool`

Checks if the response status is in the informational range (`100-199`).

- **Returns**: 
  - `bool`: `true` if the status code is between `100` and `199`, otherwise `false`.

#### `isRedirection(): bool`

Checks if the response status is in the redirection range (`300-399`).

- **Returns**: 
  - `bool`: `true` if the status code is between `300` and `399`, otherwise `false`.

#### `isClientError(): bool`

Checks if the response status is in the client error range (`400-499`).

- **Returns**: 
  - `bool`: `true` if the status code is between `400` and `499`, otherwise `false`.

#### `isServerError(): bool`

Checks if the response status is in the server error range (`500-599`).

- **Returns**: 
  - `bool`: `true` if the status code is between `500` and `599`, otherwise `false`.

---

### Usage Examples

#### JSON Response Handling

```php
use Fetch\Http;

$response = Http::makeRequest('https://jsonplaceholder.typicode.com/todos/1', [], false);
$data = $response->json();  // Returns the decoded JSON as an associative array
print_r($data);
```

#### Get Response as Plain Text

```php
use Fetch\Http;

$response = Http::makeRequest('https://example.com/text-file.txt', [], false);
$text = $response->text();  // Returns the body content as plain text
echo $text;
```

#### Binary Data Handling (Blob)

```php
use Fetch\Http;

$response = Http::makeRequest('https://example.com/image.png', [], false);
$stream = $response->blob();  // Returns the body content as a stream
if ($stream) {
    // Save the stream as a file
    file_put_contents('image.png', stream_get_contents($stream));
    fclose($stream);
}
```

#### Check Response Status

```php
use Fetch\Http;

$response = Http::makeRequest('https://example.com/api/data', [], false);

if ($response->ok()) {
    echo "Request was successful!";
} elseif ($response->isClientError()) {
    echo "Client error occurred!";
} elseif ($response->isServerError()) {
    echo "Server error occurred!";
}
```

---

### Error Handling

If the response contains invalid JSON or there’s an issue reading the response body, the `json()` method will throw a `RuntimeException`. This helps ensure that only valid JSON data is processed.

```php
try {
    $response = Http::makeRequest('https://example.com/api/data', [], false);
    $data = $response->json();
} catch (RuntimeException $e) {
    echo "Error decoding JSON: " . $e->getMessage();
}
```