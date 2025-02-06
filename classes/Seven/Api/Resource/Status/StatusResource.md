***

# StatusResource





* Full name: `\Seven\Api\Resource\Status\StatusResource`
* Parent class: [`\Seven\Api\Resource\Resource`](../Resource.md)




## Methods


### get



```php
public get(int $msgIds): \Seven\Api\Resource\Status\Status[]
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$msgIds` | **int** |  |




**Throws:**

- [`InvalidRequiredArgumentException`](../../Exception/InvalidRequiredArgumentException.md)

- [`UnexpectedApiResponseException`](../../Exception/UnexpectedApiResponseException.md)

- [`RandomException`](../../../../Random/RandomException.md)

- [`ForbiddenIpException`](../../Exception/ForbiddenIpException.md)

- [`InvalidApiKeyException`](../../Exception/InvalidApiKeyException.md)

- [`MissingAccessRightsException`](../../Exception/MissingAccessRightsException.md)

- [`SigningHashVerificationException`](../../Exception/SigningHashVerificationException.md)



***

### validate



```php
public validate(\Seven\Api\Resource\Status\StatusParams $params): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$params` | **\Seven\Api\Resource\Status\StatusParams** |  |




**Throws:**

- [`InvalidRequiredArgumentException`](../../Exception/InvalidRequiredArgumentException.md)



***


## Inherited methods


### __construct



```php
public __construct(\Seven\Api\Client $client): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$client` | **\Seven\Api\Client** |  |





***


***
> Automatically generated on 2025-02-06
