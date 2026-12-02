# php-sdk\StandardApi



All URIs are relative to http://localhost:8080, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**apiV1StandardBalanceGet()**](StandardApi.md#apiV1StandardBalanceGet) | **GET** /api/v1/standard/balance | Баланс пользователя |
| [**apiV1StandardBonusPost()**](StandardApi.md#apiV1StandardBonusPost) | **POST** /api/v1/standard/bonus | Ежедневный бонус |
| [**apiV1StandardHelpContextGet()**](StandardApi.md#apiV1StandardHelpContextGet) | **GET** /api/v1/standard/help-context | Контекст ролей для /help |
| [**apiV1StandardProfileGet()**](StandardApi.md#apiV1StandardProfileGet) | **GET** /api/v1/standard/profile | Профиль пользователя |
| [**apiV1StandardProfileInitPost()**](StandardApi.md#apiV1StandardProfileInitPost) | **POST** /api/v1/standard/profile/init | Инициализация профиля в ЛС |
| [**apiV1StandardStartGroupPost()**](StandardApi.md#apiV1StandardStartGroupPost) | **POST** /api/v1/standard/start/group | Регистрация группового чата |
| [**apiV1StandardTopBalanceGet()**](StandardApi.md#apiV1StandardTopBalanceGet) | **GET** /api/v1/standard/top/balance | Топ по балансу |
| [**apiV1StandardTopMessagesGet()**](StandardApi.md#apiV1StandardTopMessagesGet) | **GET** /api/v1/standard/top/messages | Топ по сообщениям |
| [**apiV1StandardVipPost()**](StandardApi.md#apiV1StandardVipPost) | **POST** /api/v1/standard/vip | Выдача или проверка VIP-статуса |


## `apiV1StandardBalanceGet()`

```php
apiV1StandardBalanceGet($user_id): \php-sdk\Model\BackendRoutesHandlersStandardAPIResponse
```

Баланс пользователя

Возвращает текущий баланс пользователя напрямую из БД

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\StandardApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$user_id = 56; // int | ID пользователя

try {
    $result = $apiInstance->apiV1StandardBalanceGet($user_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StandardApi->apiV1StandardBalanceGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **user_id** | **int**| ID пользователя | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersStandardAPIResponse**](../Model/BackendRoutesHandlersStandardAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1StandardBonusPost()`

```php
apiV1StandardBonusPost($request): \php-sdk\Model\BackendRoutesHandlersStandardAPIResponse
```

Ежедневный бонус

Начисляет ежедневный бонус пользователю или возвращает оставшееся время ожидания

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\StandardApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$request = new \php-sdk\Model\BackendRoutesHandlersBonusRequest(); // \php-sdk\Model\BackendRoutesHandlersBonusRequest | Данные пользователя

try {
    $result = $apiInstance->apiV1StandardBonusPost($request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StandardApi->apiV1StandardBonusPost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **request** | [**\php-sdk\Model\BackendRoutesHandlersBonusRequest**](../Model/BackendRoutesHandlersBonusRequest.md)| Данные пользователя | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersStandardAPIResponse**](../Model/BackendRoutesHandlersStandardAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1StandardHelpContextGet()`

```php
apiV1StandardHelpContextGet($user_id, $chat_id): \php-sdk\Model\BackendRoutesHandlersStandardAPIResponse
```

Контекст ролей для /help

Возвращает роль пользователя и флаги прав для формирования меню команд

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\StandardApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$user_id = 56; // int | ID пользователя
$chat_id = 56; // int | ID чата

try {
    $result = $apiInstance->apiV1StandardHelpContextGet($user_id, $chat_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StandardApi->apiV1StandardHelpContextGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **user_id** | **int**| ID пользователя | |
| **chat_id** | **int**| ID чата | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersStandardAPIResponse**](../Model/BackendRoutesHandlersStandardAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1StandardProfileGet()`

```php
apiV1StandardProfileGet($user_id, $chat_id, $chat_type, $username, $first_name): \php-sdk\Model\BackendRoutesHandlersStandardAPIResponse
```

Профиль пользователя

Возвращает подробный профиль пользователя и данные чата из БД

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\StandardApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$user_id = 56; // int | ID пользователя
$chat_id = 56; // int | ID чата
$chat_type = 'chat_type_example'; // string | Тип чата
$username = 'username_example'; // string | Username пользователя
$first_name = 'first_name_example'; // string | Имя пользователя

try {
    $result = $apiInstance->apiV1StandardProfileGet($user_id, $chat_id, $chat_type, $username, $first_name);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StandardApi->apiV1StandardProfileGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **user_id** | **int**| ID пользователя | |
| **chat_id** | **int**| ID чата | [optional] |
| **chat_type** | **string**| Тип чата | [optional] |
| **username** | **string**| Username пользователя | [optional] |
| **first_name** | **string**| Имя пользователя | [optional] |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersStandardAPIResponse**](../Model/BackendRoutesHandlersStandardAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1StandardProfileInitPost()`

```php
apiV1StandardProfileInitPost($request): \php-sdk\Model\BackendRoutesHandlersStandardAPIResponse
```

Инициализация профиля в ЛС

Создаёт или возвращает профиль пользователя при старте в личных сообщениях

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\StandardApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$request = new \php-sdk\Model\BackendRoutesHandlersProfileInitRequest(); // \php-sdk\Model\BackendRoutesHandlersProfileInitRequest | Данные пользователя

try {
    $result = $apiInstance->apiV1StandardProfileInitPost($request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StandardApi->apiV1StandardProfileInitPost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **request** | [**\php-sdk\Model\BackendRoutesHandlersProfileInitRequest**](../Model/BackendRoutesHandlersProfileInitRequest.md)| Данные пользователя | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersStandardAPIResponse**](../Model/BackendRoutesHandlersStandardAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1StandardStartGroupPost()`

```php
apiV1StandardStartGroupPost($request): \php-sdk\Model\BackendRoutesHandlersStandardAPIResponse
```

Регистрация группового чата

Инициализирует чат и роли при вызове /start в группе или супергруппе

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\StandardApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$request = new \php-sdk\Model\BackendRoutesHandlersStartGroupRequest(); // \php-sdk\Model\BackendRoutesHandlersStartGroupRequest | Данные пользователя и чата

try {
    $result = $apiInstance->apiV1StandardStartGroupPost($request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StandardApi->apiV1StandardStartGroupPost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **request** | [**\php-sdk\Model\BackendRoutesHandlersStartGroupRequest**](../Model/BackendRoutesHandlersStartGroupRequest.md)| Данные пользователя и чата | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersStandardAPIResponse**](../Model/BackendRoutesHandlersStandardAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1StandardTopBalanceGet()`

```php
apiV1StandardTopBalanceGet($limit): \php-sdk\Model\BackendRoutesHandlersStandardAPIResponse
```

Топ по балансу

Возвращает список пользователей с наибольшим балансом

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\StandardApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$limit = 10; // int | Лимит записей

try {
    $result = $apiInstance->apiV1StandardTopBalanceGet($limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StandardApi->apiV1StandardTopBalanceGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **limit** | **int**| Лимит записей | [optional] [default to 10] |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersStandardAPIResponse**](../Model/BackendRoutesHandlersStandardAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1StandardTopMessagesGet()`

```php
apiV1StandardTopMessagesGet($limit): \php-sdk\Model\BackendRoutesHandlersStandardAPIResponse
```

Топ по сообщениям

Возвращает список пользователей по количеству сообщений

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\StandardApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$limit = 10; // int | Лимит записей

try {
    $result = $apiInstance->apiV1StandardTopMessagesGet($limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StandardApi->apiV1StandardTopMessagesGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **limit** | **int**| Лимит записей | [optional] [default to 10] |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersStandardAPIResponse**](../Model/BackendRoutesHandlersStandardAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1StandardVipPost()`

```php
apiV1StandardVipPost($request): \php-sdk\Model\BackendRoutesHandlersStandardAPIResponse
```

Выдача или проверка VIP-статуса

Активирует VIP-статус для пользователя или сообщает, что он уже активен

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\StandardApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$request = new \php-sdk\Model\BackendRoutesHandlersVipRequest(); // \php-sdk\Model\BackendRoutesHandlersVipRequest | ID пользователя

try {
    $result = $apiInstance->apiV1StandardVipPost($request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StandardApi->apiV1StandardVipPost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **request** | [**\php-sdk\Model\BackendRoutesHandlersVipRequest**](../Model/BackendRoutesHandlersVipRequest.md)| ID пользователя | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersStandardAPIResponse**](../Model/BackendRoutesHandlersStandardAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
