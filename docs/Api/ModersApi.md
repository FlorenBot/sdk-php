# php-sdk\ModersApi



All URIs are relative to http://localhost:8080, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**apiV1ModersDeleteCheckGet()**](ModersApi.md#apiV1ModersDeleteCheckGet) | **GET** /api/v1/moders/delete-check | Проверка прав и данных для удаления сообщения |
| [**apiV1ModersMutePreparePost()**](ModersApi.md#apiV1ModersMutePreparePost) | **POST** /api/v1/moders/mute/prepare | Подготовка параметров мута |
| [**apiV1ModersResolveTargetPost()**](ModersApi.md#apiV1ModersResolveTargetPost) | **POST** /api/v1/moders/resolve-target | Определение целевого пользователя для модерации |


## `apiV1ModersDeleteCheckGet()`

```php
apiV1ModersDeleteCheckGet($user_id, $chat_id): \php-sdk\Model\BackendRoutesHandlersModerAPIResponse
```

Проверка прав и данных для удаления сообщения

Проверяет корректность user_id и chat_id, а также наличие пользователя и чата в БД

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\ModersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$user_id = 56; // int | ID пользователя
$chat_id = 56; // int | ID чата

try {
    $result = $apiInstance->apiV1ModersDeleteCheckGet($user_id, $chat_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ModersApi->apiV1ModersDeleteCheckGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **user_id** | **int**| ID пользователя | |
| **chat_id** | **int**| ID чата | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersModerAPIResponse**](../Model/BackendRoutesHandlersModerAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1ModersMutePreparePost()`

```php
apiV1ModersMutePreparePost($request): \php-sdk\Model\BackendRoutesHandlersModerAPIResponse
```

Подготовка параметров мута

Вычисляет timestamp окончания мута (until_date) и отображаемое имя пользователя

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\ModersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$request = new \php-sdk\Model\BackendRoutesHandlersPrepareMuteRequest(); // \php-sdk\Model\BackendRoutesHandlersPrepareMuteRequest | Параметры мута

try {
    $result = $apiInstance->apiV1ModersMutePreparePost($request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ModersApi->apiV1ModersMutePreparePost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **request** | [**\php-sdk\Model\BackendRoutesHandlersPrepareMuteRequest**](../Model/BackendRoutesHandlersPrepareMuteRequest.md)| Параметры мута | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersModerAPIResponse**](../Model/BackendRoutesHandlersModerAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1ModersResolveTargetPost()`

```php
apiV1ModersResolveTargetPost($request): \php-sdk\Model\BackendRoutesHandlersModerAPIResponse
```

Определение целевого пользователя для модерации

Разрешает ID пользователя по reply_user_id или username_arg и возвращает данные профиля из БД

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\ModersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$request = new \php-sdk\Model\BackendRoutesHandlersResolveTargetRequest(); // \php-sdk\Model\BackendRoutesHandlersResolveTargetRequest | Параметры поиска пользователя

try {
    $result = $apiInstance->apiV1ModersResolveTargetPost($request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ModersApi->apiV1ModersResolveTargetPost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **request** | [**\php-sdk\Model\BackendRoutesHandlersResolveTargetRequest**](../Model/BackendRoutesHandlersResolveTargetRequest.md)| Параметры поиска пользователя | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersModerAPIResponse**](../Model/BackendRoutesHandlersModerAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
