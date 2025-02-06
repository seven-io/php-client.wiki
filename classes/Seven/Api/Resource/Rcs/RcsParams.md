***

# RcsParams





* Full name: `\Seven\Api\Resource\Rcs\RcsParams`
* This class implements:
[`\Seven\Api\Library\ParamsInterface`](../../Library/ParamsInterface.md)



## Properties


### delay



```php
protected ?\DateTime $delay
```






***

### foreign_id



```php
protected ?string $foreign_id
```






***

### from



```php
protected ?string $from
```






***

### label



```php
protected ?string $label
```






***

### performance_tracking



```php
protected ?bool $performance_tracking
```






***

### text



```php
protected string $text
```






***

### to



```php
protected string $to
```






***

### ttl



```php
protected ?int $ttl
```






***

### fallback



```php
protected ?\Seven\Api\Resource\Rcs\RcsFallbackType $fallback
```






***

## Methods


### __construct



```php
public __construct(string $text, string $to): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$text` | **string** |  |
| `$to` | **string** |  |





***

### getTo



```php
public getTo(): string
```












***

### getDelay



```php
public getDelay(): ?\DateTime
```












***

### setDelay



```php
public setDelay(?\DateTime $delay): self
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$delay` | **?\DateTime** |  |





***

### getForeignId



```php
public getForeignId(): ?string
```












***

### setForeignId



```php
public setForeignId(?string $foreignId): self
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$foreignId` | **?string** |  |





***

### getFrom



```php
public getFrom(): ?string
```












***

### setFrom



```php
public setFrom(?string $from): self
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$from` | **?string** |  |





***

### getLabel



```php
public getLabel(): ?string
```












***

### setLabel



```php
public setLabel(?string $label): self
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$label` | **?string** |  |





***

### getPerformanceTracking



```php
public getPerformanceTracking(): ?bool
```












***

### setPerformanceTracking



```php
public setPerformanceTracking(?bool $performanceTracking): self
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$performanceTracking` | **?bool** |  |





***

### getText



```php
public getText(): string
```












***

### setText



```php
public setText(string $text): self
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$text` | **string** |  |





***

### getTTL



```php
public getTTL(): ?int
```












***

### setTTL



```php
public setTTL(?int $ttl): self
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$ttl` | **?int** |  |





***

### toArray



```php
public toArray(): array
```












***

### getFallback



```php
public getFallback(): ?\Seven\Api\Resource\Rcs\RcsFallbackType
```












***

### setFallback



```php
public setFallback(?\Seven\Api\Resource\Rcs\RcsFallbackType $fallback): self
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$fallback` | **?\Seven\Api\Resource\Rcs\RcsFallbackType** |  |





***


***
> Automatically generated on 2025-02-06
