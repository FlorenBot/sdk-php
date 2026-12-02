# php-sdk\PromosApi



All URIs are relative to http://localhost:8080, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**apiV1PromosActivatePost()**](PromosApi.md#apiV1PromosActivatePost) | **POST** /api/v1/promos/activate | Активация промокода |
| [**apiV1PromosCodeDelete()**](PromosApi.md#apiV1PromosCodeDelete) | **DELETE** /api/v1/promos/{code} | Удаление промокода |
| [**apiV1PromosCodeExpireDelete()**](PromosApi.md#apiV1PromosCodeExpireDelete) | **DELETE** /api/v1/promos/{code}/expire | Удаление срока действия промокода |
| [**apiV1PromosCodeExpirePost()**](PromosApi.md#apiV1PromosCodeExpirePost) | **POST** /api/v1/promos/{code}/expire | Установка срока действия промокода |
| [**apiV1PromosCodePatch()**](PromosApi.md#apiV1PromosCodePatch) | **PATCH** /api/v1/promos/{code} | Редактирование промокода |
| [**apiV1PromosGet()**](PromosApi.md#apiV1PromosGet) | **GET** /api/v1/promos | Список промокодов пользователя |
| [**apiV1PromosPost()**](PromosApi.md#apiV1PromosPost) | **POST** /api/v1/promos | Создание промокода |
| [**apiV1PromosStatsGet()**](PromosApi.md#apiV1PromosStatsGet) | **GET** /api/v1/promos/stats | Статистика по промокодам |


## `apiV1PromosActivatePost()`

```php
apiV1PromosActivatePost($request): \php-sdk\Model\BackendRoutesHandlersPromoAPIResponse
```

Активация промокода

Активирует промокод для пользователя и начисляет бонус на баланс

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\PromosApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$request = new \php-sdk\Model\BackendRoutesHandlersPromoRequest(); // \php-sdk\Model\BackendRoutesHandlersPromoRequest | Данные для активации промокода

try {
    $result = $apiInstance->apiV1PromosActivatePost($request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PromosApi->apiV1PromosActivatePost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **request** | [**\php-sdk\Model\BackendRoutesHandlersPromoRequest**](../Model/BackendRoutesHandlersPromoRequest.md)| Данные для активации промокода | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersPromoAPIResponse**](../Model/BackendRoutesHandlersPromoAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1PromosCodeDelete()`

```php
apiV1PromosCodeDelete($code, $user_id, $chat_id): \php-sdk\Model\BackendRoutesHandlersPromoAPIResponse
```

Удаление промокода

Удаляет промокод по коду (доступно владельцу промокода или создателю чата)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\PromosApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$code = 'code_example'; // string | Код промокода
$user_id = 56; // int | ID пользователя
$chat_id = 56; // int | ID чата

try {
    $result = $apiInstance->apiV1PromosCodeDelete($code, $user_id, $chat_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PromosApi->apiV1PromosCodeDelete: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **code** | **string**| Код промокода | |
| **user_id** | **int**| ID пользователя | |
| **chat_id** | **int**| ID чата | [optional] |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersPromoAPIResponse**](../Model/BackendRoutesHandlersPromoAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1PromosCodeExpireDelete()`

```php
apiV1PromosCodeExpireDelete($code, $user_id): \php-sdk\Model\BackendRoutesHandlersPromoAPIResponse
```

Удаление срока действия промокода

Снимает ограничение по времени с промокода и удаляет таймер из Redis

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\PromosApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$code = 'code_example'; // string | Код промокода
$user_id = 56; // int | ID пользователя

try {
    $result = $apiInstance->apiV1PromosCodeExpireDelete($code, $user_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PromosApi->apiV1PromosCodeExpireDelete: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **code** | **string**| Код промокода | |
| **user_id** | **int**| ID пользователя | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersPromoAPIResponse**](../Model/BackendRoutesHandlersPromoAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1PromosCodeExpirePost()`

```php
apiV1PromosCodeExpirePost($code, $request): \php-sdk\Model\BackendRoutesHandlersPromoAPIResponse
```

Установка срока действия промокода

Задаёт время истечения промокода и сохраняет таймер в Redis

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\PromosApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$code = 'code_example'; // string | Код промокода
$request = new \php-sdk\Model\BackendRoutesHandlersPromoRequest(); // \php-sdk\Model\BackendRoutesHandlersPromoRequest | Длительность действия промокода

try {
    $result = $apiInstance->apiV1PromosCodeExpirePost($code, $request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PromosApi->apiV1PromosCodeExpirePost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **code** | **string**| Код промокода | |
| **request** | [**\php-sdk\Model\BackendRoutesHandlersPromoRequest**](../Model/BackendRoutesHandlersPromoRequest.md)| Длительность действия промокода | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersPromoAPIResponse**](../Model/BackendRoutesHandlersPromoAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1PromosCodePatch()`

```php
apiV1PromosCodePatch($code, $request): \php-sdk\Model\BackendRoutesHandlersPromoAPIResponse
```

Редактирование промокода

Обновляет параметры промокода его владельцем

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\PromosApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$code = 'code_example'; // string | Код промокода
$request = new \php-sdk\Model\BackendRoutesHandlersPromoRequest(); // \php-sdk\Model\BackendRoutesHandlersPromoRequest | Новые параметры промокода

try {
    $result = $apiInstance->apiV1PromosCodePatch($code, $request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PromosApi->apiV1PromosCodePatch: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **code** | **string**| Код промокода | |
| **request** | [**\php-sdk\Model\BackendRoutesHandlersPromoRequest**](../Model/BackendRoutesHandlersPromoRequest.md)| Новые параметры промокода | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersPromoAPIResponse**](../Model/BackendRoutesHandlersPromoAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1PromosGet()`

```php
apiV1PromosGet($user_id): \php-sdk\Model\BackendRoutesHandlersPromoAPIResponse
```

Список промокодов пользователя

Возвращает промокоды, созданные указанным пользователем

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\PromosApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$user_id = 56; // int | ID пользователя

try {
    $result = $apiInstance->apiV1PromosGet($user_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PromosApi->apiV1PromosGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **user_id** | **int**| ID пользователя | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersPromoAPIResponse**](../Model/BackendRoutesHandlersPromoAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1PromosPost()`

```php
apiV1PromosPost($request): \php-sdk\Model\BackendRoutesHandlersPromoAPIResponse
```

Создание промокода

Создаёт новый промокод при достаточном балансе пользователя (минимум 2000)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\PromosApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$request = new \php-sdk\Model\BackendRoutesHandlersPromoRequest(); // \php-sdk\Model\BackendRoutesHandlersPromoRequest | Данные для создания промокода

try {
    $result = $apiInstance->apiV1PromosPost($request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PromosApi->apiV1PromosPost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **request** | [**\php-sdk\Model\BackendRoutesHandlersPromoRequest**](../Model/BackendRoutesHandlersPromoRequest.md)| Данные для создания промокода | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersPromoAPIResponse**](../Model/BackendRoutesHandlersPromoAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1PromosStatsGet()`

```php
apiV1PromosStatsGet(): \php-sdk\Model\ApiV1PromosStatsGet200Response
```

Статистика по промокодам

Возвращает статистику активаций и дат создания/обновления промокодов

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\PromosApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->apiV1PromosStatsGet();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PromosApi->apiV1PromosStatsGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\php-sdk\Model\ApiV1PromosStatsGet200Response**](../Model/ApiV1PromosStatsGet200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
