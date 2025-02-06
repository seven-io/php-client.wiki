***

# VoiceResource





* Full name: `\Seven\Api\Resource\Voice\VoiceResource`
* Parent class: [`\Seven\Api\Resource\Resource`](../Resource.md)




## Methods


### call



```php
public call(\Seven\Api\Resource\Voice\VoiceParams $params): \Seven\Api\Resource\Voice\Voice
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$params` | **\Seven\Api\Resource\Voice\VoiceParams** |  |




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
public validate(\Seven\Api\Resource\Voice\VoiceParams $params): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$params` | **\Seven\Api\Resource\Voice\VoiceParams** |  |




**Throws:**

- [`InvalidRequiredArgumentException`](../../Exception/InvalidRequiredArgumentException.md)

- [`InvalidOptionalArgumentException`](../../Exception/InvalidOptionalArgumentException.md)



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
