***

# PricingResource





* Full name: `\Seven\Api\Resource\Pricing\PricingResource`
* Parent class: [`\Seven\Api\Resource\Resource`](../Resource.md)




## Methods


### get



```php
public get(\Seven\Api\Resource\Pricing\PricingParams $params = new PricingParams()): \Seven\Api\Resource\Pricing\Pricing
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$params` | **\Seven\Api\Resource\Pricing\PricingParams** |  |




**Throws:**

- [`ForbiddenIpException`](../../Exception/ForbiddenIpException.md)

- [`InvalidApiKeyException`](../../Exception/InvalidApiKeyException.md)

- [`InvalidOptionalArgumentException`](../../Exception/InvalidOptionalArgumentException.md)

- [`MissingAccessRightsException`](../../Exception/MissingAccessRightsException.md)

- [`RandomException`](../../../../Random/RandomException.md)

- [`SigningHashVerificationException`](../../Exception/SigningHashVerificationException.md)

- [`UnexpectedApiResponseException`](../../Exception/UnexpectedApiResponseException.md)



***

### validate



```php
public validate(\Seven\Api\Resource\Pricing\PricingParams $params): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$params` | **\Seven\Api\Resource\Pricing\PricingParams** |  |




**Throws:**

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
