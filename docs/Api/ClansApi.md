# php-sdk\ClansApi



All URIs are relative to http://localhost:8080, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**apiV1ClansGet()**](ClansApi.md#apiV1ClansGet) | **GET** /api/v1/clans | Список всех кланов |
| [**apiV1ClansJoinPost()**](ClansApi.md#apiV1ClansJoinPost) | **POST** /api/v1/clans/join | Вступление в клан по инвайт-коду |
| [**apiV1ClansLeavePost()**](ClansApi.md#apiV1ClansLeavePost) | **POST** /api/v1/clans/leave | Выход из клана |
| [**apiV1ClansMeBanPost()**](ClansApi.md#apiV1ClansMeBanPost) | **POST** /api/v1/clans/me/ban | Блокировка участника в клане |
| [**apiV1ClansMeDelete()**](ClansApi.md#apiV1ClansMeDelete) | **DELETE** /api/v1/clans/me | Удаление своего клана |
| [**apiV1ClansMeGet()**](ClansApi.md#apiV1ClansMeGet) | **GET** /api/v1/clans/me | Текущий клан пользователя |
| [**apiV1ClansMeInviteCodeDelete()**](ClansApi.md#apiV1ClansMeInviteCodeDelete) | **DELETE** /api/v1/clans/me/invite-code | Удаление инвайт-кода клана |
| [**apiV1ClansMeInviteCodeExpireDelete()**](ClansApi.md#apiV1ClansMeInviteCodeExpireDelete) | **DELETE** /api/v1/clans/me/invite-code/expire | Удаление срока действия инвайт-кода |
| [**apiV1ClansMeInviteCodeExpirePost()**](ClansApi.md#apiV1ClansMeInviteCodeExpirePost) | **POST** /api/v1/clans/me/invite-code/expire | Установка срока действия инвайт-кода |
| [**apiV1ClansMeInviteCodeGet()**](ClansApi.md#apiV1ClansMeInviteCodeGet) | **GET** /api/v1/clans/me/invite-code | Получение инвайт-кода клана |
| [**apiV1ClansMeInviteCodePost()**](ClansApi.md#apiV1ClansMeInviteCodePost) | **POST** /api/v1/clans/me/invite-code | Создание инвайт-кода клана |
| [**apiV1ClansMeInviteCodeRevokePost()**](ClansApi.md#apiV1ClansMeInviteCodeRevokePost) | **POST** /api/v1/clans/me/invite-code/revoke | Перевыпуск инвайт-кода клана |
| [**apiV1ClansMeKickPost()**](ClansApi.md#apiV1ClansMeKickPost) | **POST** /api/v1/clans/me/kick | Исключение участника из клана |
| [**apiV1ClansMeMembersGet()**](ClansApi.md#apiV1ClansMeMembersGet) | **GET** /api/v1/clans/me/members | Участники клана |
| [**apiV1ClansMeRoleGet()**](ClansApi.md#apiV1ClansMeRoleGet) | **GET** /api/v1/clans/me/role | Роль пользователя в клане |
| [**apiV1ClansPost()**](ClansApi.md#apiV1ClansPost) | **POST** /api/v1/clans | Создание клана |


## `apiV1ClansGet()`

```php
apiV1ClansGet(): \php-sdk\Model\BackendRoutesHandlersClanAPIResponse
```

Список всех кланов

Возвращает список всех зарегистрированных кланов

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\ClansApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->apiV1ClansGet();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClansApi->apiV1ClansGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\php-sdk\Model\BackendRoutesHandlersClanAPIResponse**](../Model/BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1ClansJoinPost()`

```php
apiV1ClansJoinPost($request): \php-sdk\Model\BackendRoutesHandlersClanAPIResponse
```

Вступление в клан по инвайт-коду

Добавляет пользователя в клан по коду приглашения (только вне групповых чатов)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\ClansApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$request = new \php-sdk\Model\BackendRoutesHandlersClanRequest(); // \php-sdk\Model\BackendRoutesHandlersClanRequest | Данные для вступления в клан

try {
    $result = $apiInstance->apiV1ClansJoinPost($request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClansApi->apiV1ClansJoinPost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **request** | [**\php-sdk\Model\BackendRoutesHandlersClanRequest**](../Model/BackendRoutesHandlersClanRequest.md)| Данные для вступления в клан | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersClanAPIResponse**](../Model/BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1ClansLeavePost()`

```php
apiV1ClansLeavePost($request): \php-sdk\Model\BackendRoutesHandlersClanAPIResponse
```

Выход из клана

Позволяет участнику (кроме владельца) выйти из текущего клана

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\ClansApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$request = new \php-sdk\Model\BackendRoutesHandlersClanRequest(); // \php-sdk\Model\BackendRoutesHandlersClanRequest | ID пользователя

try {
    $result = $apiInstance->apiV1ClansLeavePost($request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClansApi->apiV1ClansLeavePost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **request** | [**\php-sdk\Model\BackendRoutesHandlersClanRequest**](../Model/BackendRoutesHandlersClanRequest.md)| ID пользователя | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersClanAPIResponse**](../Model/BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1ClansMeBanPost()`

```php
apiV1ClansMeBanPost($request): \php-sdk\Model\BackendRoutesHandlersClanAPIResponse
```

Блокировка участника в клане

Блокирует целевого участника в клане с указанием причины (доступно admin и owner)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\ClansApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$request = new \php-sdk\Model\BackendRoutesHandlersClanRequest(); // \php-sdk\Model\BackendRoutesHandlersClanRequest | Параметры блокировки участника

try {
    $result = $apiInstance->apiV1ClansMeBanPost($request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClansApi->apiV1ClansMeBanPost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **request** | [**\php-sdk\Model\BackendRoutesHandlersClanRequest**](../Model/BackendRoutesHandlersClanRequest.md)| Параметры блокировки участника | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersClanAPIResponse**](../Model/BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1ClansMeDelete()`

```php
apiV1ClansMeDelete($user_id): \php-sdk\Model\BackendRoutesHandlersClanAPIResponse
```

Удаление своего клана

Удаляет клан, если пользователь является его владельцем

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\ClansApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$user_id = 56; // int | ID пользователя

try {
    $result = $apiInstance->apiV1ClansMeDelete($user_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClansApi->apiV1ClansMeDelete: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **user_id** | **int**| ID пользователя | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersClanAPIResponse**](../Model/BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1ClansMeGet()`

```php
apiV1ClansMeGet($user_id): \php-sdk\Model\BackendRoutesHandlersClanAPIResponse
```

Текущий клан пользователя

Возвращает информацию о клане, в котором состоит пользователь

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\ClansApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$user_id = 56; // int | ID пользователя

try {
    $result = $apiInstance->apiV1ClansMeGet($user_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClansApi->apiV1ClansMeGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **user_id** | **int**| ID пользователя | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersClanAPIResponse**](../Model/BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1ClansMeInviteCodeDelete()`

```php
apiV1ClansMeInviteCodeDelete($user_id, $chat_type): \php-sdk\Model\BackendRoutesHandlersClanAPIResponse
```

Удаление инвайт-кода клана

Удаляет действующий инвайт-код клана (доступно admin и owner)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\ClansApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$user_id = 56; // int | ID пользователя
$chat_type = 'chat_type_example'; // string | Тип чата

try {
    $result = $apiInstance->apiV1ClansMeInviteCodeDelete($user_id, $chat_type);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClansApi->apiV1ClansMeInviteCodeDelete: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **user_id** | **int**| ID пользователя | |
| **chat_type** | **string**| Тип чата | [optional] |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersClanAPIResponse**](../Model/BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1ClansMeInviteCodeExpireDelete()`

```php
apiV1ClansMeInviteCodeExpireDelete($user_id, $chat_type): \php-sdk\Model\BackendRoutesHandlersClanAPIResponse
```

Удаление срока действия инвайт-кода

Удаляет активный таймер истечения инвайт-кода клана из Redis

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\ClansApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$user_id = 56; // int | ID пользователя
$chat_type = 'chat_type_example'; // string | Тип чата

try {
    $result = $apiInstance->apiV1ClansMeInviteCodeExpireDelete($user_id, $chat_type);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClansApi->apiV1ClansMeInviteCodeExpireDelete: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **user_id** | **int**| ID пользователя | |
| **chat_type** | **string**| Тип чата | [optional] |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersClanAPIResponse**](../Model/BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1ClansMeInviteCodeExpirePost()`

```php
apiV1ClansMeInviteCodeExpirePost($request): \php-sdk\Model\BackendRoutesHandlersClanAPIResponse
```

Установка срока действия инвайт-кода

Задаёт время жизни инвайт-кода клана и сохраняет таймер в Redis

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\ClansApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$request = new \php-sdk\Model\BackendRoutesHandlersClanRequest(); // \php-sdk\Model\BackendRoutesHandlersClanRequest | Данные пользователя, тип чата и длительность

try {
    $result = $apiInstance->apiV1ClansMeInviteCodeExpirePost($request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClansApi->apiV1ClansMeInviteCodeExpirePost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **request** | [**\php-sdk\Model\BackendRoutesHandlersClanRequest**](../Model/BackendRoutesHandlersClanRequest.md)| Данные пользователя, тип чата и длительность | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersClanAPIResponse**](../Model/BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1ClansMeInviteCodeGet()`

```php
apiV1ClansMeInviteCodeGet($user_id): \php-sdk\Model\BackendRoutesHandlersClanAPIResponse
```

Получение инвайт-кода клана

Возвращает текущий инвайт-код клана (доступно admin и owner)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\ClansApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$user_id = 56; // int | ID пользователя

try {
    $result = $apiInstance->apiV1ClansMeInviteCodeGet($user_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClansApi->apiV1ClansMeInviteCodeGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **user_id** | **int**| ID пользователя | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersClanAPIResponse**](../Model/BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1ClansMeInviteCodePost()`

```php
apiV1ClansMeInviteCodePost($request): \php-sdk\Model\BackendRoutesHandlersClanAPIResponse
```

Создание инвайт-кода клана

Генерирует и сохраняет новый инвайт-код для клана (доступно admin и owner)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\ClansApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$request = new \php-sdk\Model\BackendRoutesHandlersClanRequest(); // \php-sdk\Model\BackendRoutesHandlersClanRequest | Данные пользователя и тип чата

try {
    $result = $apiInstance->apiV1ClansMeInviteCodePost($request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClansApi->apiV1ClansMeInviteCodePost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **request** | [**\php-sdk\Model\BackendRoutesHandlersClanRequest**](../Model/BackendRoutesHandlersClanRequest.md)| Данные пользователя и тип чата | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersClanAPIResponse**](../Model/BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1ClansMeInviteCodeRevokePost()`

```php
apiV1ClansMeInviteCodeRevokePost($request): \php-sdk\Model\BackendRoutesHandlersClanAPIResponse
```

Перевыпуск инвайт-кода клана

Отзывает текущий инвайт-код и выпускает новый (доступно admin и owner)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\ClansApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$request = new \php-sdk\Model\BackendRoutesHandlersClanRequest(); // \php-sdk\Model\BackendRoutesHandlersClanRequest | Данные пользователя и тип чата

try {
    $result = $apiInstance->apiV1ClansMeInviteCodeRevokePost($request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClansApi->apiV1ClansMeInviteCodeRevokePost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **request** | [**\php-sdk\Model\BackendRoutesHandlersClanRequest**](../Model/BackendRoutesHandlersClanRequest.md)| Данные пользователя и тип чата | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersClanAPIResponse**](../Model/BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1ClansMeKickPost()`

```php
apiV1ClansMeKickPost($request): \php-sdk\Model\BackendRoutesHandlersClanAPIResponse
```

Исключение участника из клана

Исключает целевого участника из клана по причине (доступно admin и owner)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\ClansApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$request = new \php-sdk\Model\BackendRoutesHandlersClanRequest(); // \php-sdk\Model\BackendRoutesHandlersClanRequest | Параметры исключения участника

try {
    $result = $apiInstance->apiV1ClansMeKickPost($request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClansApi->apiV1ClansMeKickPost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **request** | [**\php-sdk\Model\BackendRoutesHandlersClanRequest**](../Model/BackendRoutesHandlersClanRequest.md)| Параметры исключения участника | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersClanAPIResponse**](../Model/BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1ClansMeMembersGet()`

```php
apiV1ClansMeMembersGet($user_id, $filter): \php-sdk\Model\BackendRoutesHandlersClanAPIResponse
```

Участники клана

Возвращает список участников клана текущего пользователя с фильтрацией active или noactive

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\ClansApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$user_id = 56; // int | ID пользователя
$filter = 'active'; // string | Фильтр участников (active или noactive)

try {
    $result = $apiInstance->apiV1ClansMeMembersGet($user_id, $filter);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClansApi->apiV1ClansMeMembersGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **user_id** | **int**| ID пользователя | |
| **filter** | **string**| Фильтр участников (active или noactive) | [optional] [default to &#39;active&#39;] |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersClanAPIResponse**](../Model/BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1ClansMeRoleGet()`

```php
apiV1ClansMeRoleGet($user_id): \php-sdk\Model\BackendRoutesHandlersClanAPIResponse
```

Роль пользователя в клане

Возвращает текущую роль пользователя в его клане

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\ClansApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$user_id = 56; // int | ID пользователя

try {
    $result = $apiInstance->apiV1ClansMeRoleGet($user_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClansApi->apiV1ClansMeRoleGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **user_id** | **int**| ID пользователя | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersClanAPIResponse**](../Model/BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `apiV1ClansPost()`

```php
apiV1ClansPost($request): \php-sdk\Model\BackendRoutesHandlersClanAPIResponse
```

Создание клана

Создаёт новый клан при достаточном балансе пользователя (стоимость 1000)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new php-sdk\Api\ClansApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$request = new \php-sdk\Model\BackendRoutesHandlersClanRequest(); // \php-sdk\Model\BackendRoutesHandlersClanRequest | Данные для создания клана

try {
    $result = $apiInstance->apiV1ClansPost($request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClansApi->apiV1ClansPost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **request** | [**\php-sdk\Model\BackendRoutesHandlersClanRequest**](../Model/BackendRoutesHandlersClanRequest.md)| Данные для создания клана | |

### Return type

[**\php-sdk\Model\BackendRoutesHandlersClanAPIResponse**](../Model/BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
