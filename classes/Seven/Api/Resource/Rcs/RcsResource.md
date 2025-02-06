***

# RcsResource





* Full name: `\Seven\Api\Resource\Rcs\RcsResource`
* Parent class: [`\Seven\Api\Resource\Resource`](../Resource.md)




## Methods


### delete



```php
public delete(int $id): \Seven\Api\Resource\Rcs\RcsDeleted
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **int** |  |




**Throws:**

- [`ForbiddenIpException`](../../Exception/ForbiddenIpException.md)

- [`SigningHashVerificationException`](../../Exception/SigningHashVerificationException.md)

- [`UnexpectedApiResponseException`](../../Exception/UnexpectedApiResponseException.md)

- [`RandomException`](../../../../Random/RandomException.md)

- [`InvalidApiKeyException`](../../Exception/InvalidApiKeyException.md)

- [`MissingAccessRightsException`](../../Exception/MissingAccessRightsException.md)



***

### dispatch



```php
public dispatch(\Seven\Api\Resource\Rcs\RcsParams $params): \Seven\Api\Resource\Rcs\Rcs
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$params` | **\Seven\Api\Resource\Rcs\RcsParams** |  |




**Throws:**

- [`InvalidOptionalArgumentException`](../../Exception/InvalidOptionalArgumentException.md)

- [`InvalidRequiredArgumentException`](../../Exception/InvalidRequiredArgumentException.md)

- [`RandomException`](../../../../Random/RandomException.md)

- [`ForbiddenIpException`](../../Exception/ForbiddenIpException.md)

- [`InvalidApiKeyException`](../../Exception/InvalidApiKeyException.md)

- [`MissingAccessRightsException`](../../Exception/MissingAccessRightsException.md)

- [`SigningHashVerificationException`](../../Exception/SigningHashVerificationException.md)

- [`UnexpectedApiResponseException`](../../Exception/UnexpectedApiResponseException.md)



***

### validate



```php
public validate(\Seven\Api\Resource\Rcs\RcsParams $params): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$params` | **\Seven\Api\Resource\Rcs\RcsParams** |  |




**Throws:**

- [`InvalidOptionalArgumentException`](../../Exception/InvalidOptionalArgumentException.md)

- [`InvalidRequiredArgumentException`](../../Exception/InvalidRequiredArgumentException.md)



***

### event



```php
public event(\Seven\Api\Resource\Rcs\RcsEventParams $params): \Seven\Api\Resource\Rcs\RcsEventDispatched
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$params` | **\Seven\Api\Resource\Rcs\RcsEventParams** |  |




**Throws:**

- [`ForbiddenIpException`](../../Exception/ForbiddenIpException.md)

- [`SigningHashVerificationException`](../../Exception/SigningHashVerificationException.md)

- [`RandomException`](../../../../Random/RandomException.md)

- [`UnexpectedApiResponseException`](../../Exception/UnexpectedApiResponseException.md)

- [`InvalidApiKeyException`](../../Exception/InvalidApiKeyException.md)

- [`MissingAccessRightsException`](../../Exception/MissingAccessRightsException.md)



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
