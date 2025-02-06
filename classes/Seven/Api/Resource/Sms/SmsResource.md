***

# SmsResource





* Full name: `\Seven\Api\Resource\Sms\SmsResource`
* Parent class: [`\Seven\Api\Resource\Resource`](../Resource.md)




## Methods


### delete



```php
public delete(int $ids): \Seven\Api\Resource\Sms\SmsDelete
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$ids` | **int** |  |




**Throws:**

- [`ForbiddenIpException`](../../Exception/ForbiddenIpException.md)

- [`SigningHashVerificationException`](../../Exception/SigningHashVerificationException.md)

- [`RandomException`](../../../../Random/RandomException.md)

- [`UnexpectedApiResponseException`](../../Exception/UnexpectedApiResponseException.md)

- [`InvalidApiKeyException`](../../Exception/InvalidApiKeyException.md)

- [`MissingAccessRightsException`](../../Exception/MissingAccessRightsException.md)



***

### dispatch



```php
public dispatch(\Seven\Api\Resource\Sms\SmsParams $params): \Seven\Api\Resource\Sms\Sms
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$params` | **\Seven\Api\Resource\Sms\SmsParams** |  |




**Throws:**

- [`ForbiddenIpException`](../../Exception/ForbiddenIpException.md)

- [`InvalidApiKeyException`](../../Exception/InvalidApiKeyException.md)

- [`InvalidOptionalArgumentException`](../../Exception/InvalidOptionalArgumentException.md)

- [`InvalidRequiredArgumentException`](../../Exception/InvalidRequiredArgumentException.md)

- [`MissingAccessRightsException`](../../Exception/MissingAccessRightsException.md)

- [`RandomException`](../../../../Random/RandomException.md)

- [`SigningHashVerificationException`](../../Exception/SigningHashVerificationException.md)

- [`UnexpectedApiResponseException`](../../Exception/UnexpectedApiResponseException.md)



***

### validate



```php
public validate(\Seven\Api\Resource\Sms\SmsParams $params): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$params` | **\Seven\Api\Resource\Sms\SmsParams** |  |




**Throws:**

- [`InvalidOptionalArgumentException`](../../Exception/InvalidOptionalArgumentException.md)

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
