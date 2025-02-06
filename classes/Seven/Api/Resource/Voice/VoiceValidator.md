***

# VoiceValidator





* Full name: `\Seven\Api\Resource\Voice\VoiceValidator`



## Properties


### params



```php
protected \Seven\Api\Resource\Voice\VoiceParams $params
```






***

## Methods


### __construct



```php
public __construct(\Seven\Api\Resource\Voice\VoiceParams $params): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$params` | **\Seven\Api\Resource\Voice\VoiceParams** |  |





***

### validate



```php
public validate(): void
```











**Throws:**

- [`\Seven\Api\Exception\InvalidRequiredArgumentException|\Seven\Api\Exception\InvalidOptionalArgumentException`](../../Exception/InvalidRequiredArgumentException|/Seven/Api/Exception/InvalidOptionalArgumentException.md)



***

### from



```php
public from(): void
```











**Throws:**

- [`InvalidOptionalArgumentException`](../../Exception/InvalidOptionalArgumentException.md)



***

### ringtime



```php
public ringtime(): void
```











**Throws:**

- [`InvalidOptionalArgumentException`](../../Exception/InvalidOptionalArgumentException.md)



***

### text



```php
public text(): void
```











**Throws:**

- [`InvalidRequiredArgumentException`](../../Exception/InvalidRequiredArgumentException.md)



***

### to



```php
public to(): void
```











**Throws:**

- [`InvalidRequiredArgumentException`](../../Exception/InvalidRequiredArgumentException.md)



***


***
> Automatically generated on 2025-02-06
