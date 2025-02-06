***

# ContactsResource





* Full name: `\Seven\Api\Resource\Contacts\ContactsResource`
* Parent class: [`\Seven\Api\Resource\Resource`](../Resource.md)




## Methods


### delete



```php
public delete(int $id): void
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

### create



```php
public create(\Seven\Api\Resource\Contacts\Contact $contact): \Seven\Api\Resource\Contacts\Contact
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$contact` | **\Seven\Api\Resource\Contacts\Contact** |  |




**Throws:**

- [`ForbiddenIpException`](../../Exception/ForbiddenIpException.md)

- [`SigningHashVerificationException`](../../Exception/SigningHashVerificationException.md)

- [`UnexpectedApiResponseException`](../../Exception/UnexpectedApiResponseException.md)

- [`RandomException`](../../../../Random/RandomException.md)

- [`MissingAccessRightsException`](../../Exception/MissingAccessRightsException.md)

- [`InvalidApiKeyException`](../../Exception/InvalidApiKeyException.md)



***

### update



```php
public update(\Seven\Api\Resource\Contacts\Contact $contact): \Seven\Api\Resource\Contacts\Contact
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$contact` | **\Seven\Api\Resource\Contacts\Contact** |  |




**Throws:**

- [`ForbiddenIpException`](../../Exception/ForbiddenIpException.md)

- [`SigningHashVerificationException`](../../Exception/SigningHashVerificationException.md)

- [`RandomException`](../../../../Random/RandomException.md)

- [`UnexpectedApiResponseException`](../../Exception/UnexpectedApiResponseException.md)

- [`MissingAccessRightsException`](../../Exception/MissingAccessRightsException.md)

- [`InvalidApiKeyException`](../../Exception/InvalidApiKeyException.md)



***

### list



```php
public list(\Seven\Api\Resource\Contacts\ListParams $params = new ListParams()): \Seven\Api\Resource\Contacts\ListContacts
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$params` | **\Seven\Api\Resource\Contacts\ListParams** |  |




**Throws:**

- [`ForbiddenIpException`](../../Exception/ForbiddenIpException.md)

- [`SigningHashVerificationException`](../../Exception/SigningHashVerificationException.md)

- [`UnexpectedApiResponseException`](../../Exception/UnexpectedApiResponseException.md)

- [`RandomException`](../../../../Random/RandomException.md)

- [`MissingAccessRightsException`](../../Exception/MissingAccessRightsException.md)

- [`InvalidApiKeyException`](../../Exception/InvalidApiKeyException.md)



***

### get



```php
public get(int $id): \Seven\Api\Resource\Contacts\Contact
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

- [`MissingAccessRightsException`](../../Exception/MissingAccessRightsException.md)

- [`InvalidApiKeyException`](../../Exception/InvalidApiKeyException.md)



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
