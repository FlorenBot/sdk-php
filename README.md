# php-sdk

REST API бэкенда для FlorenBot


## Installation & Usage

### Requirements

PHP 8.1 and later.

### Composer

To install the bindings via [Composer](https://getcomposer.org/), add the following to `composer.json`:

```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/GIT_USER_ID/GIT_REPO_ID.git"
    }
  ],
  "require": {
    "GIT_USER_ID/GIT_REPO_ID": "*@dev"
  }
}
```

Then run `composer install`

### Manual Installation

Download the files and include `autoload.php`:

```php
<?php
require_once('/path/to/php-sdk/vendor/autoload.php');
```

## Getting Started

Please follow the [installation procedure](#installation--usage) and then run the following:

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

## API Endpoints

All URIs are relative to *http://localhost:8080*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*ClansApi* | [**apiV1ClansGet**](docs/Api/ClansApi.md#apiv1clansget) | **GET** /api/v1/clans | Список всех кланов
*ClansApi* | [**apiV1ClansJoinPost**](docs/Api/ClansApi.md#apiv1clansjoinpost) | **POST** /api/v1/clans/join | Вступление в клан по инвайт-коду
*ClansApi* | [**apiV1ClansLeavePost**](docs/Api/ClansApi.md#apiv1clansleavepost) | **POST** /api/v1/clans/leave | Выход из клана
*ClansApi* | [**apiV1ClansMeBanPost**](docs/Api/ClansApi.md#apiv1clansmebanpost) | **POST** /api/v1/clans/me/ban | Блокировка участника в клане
*ClansApi* | [**apiV1ClansMeDelete**](docs/Api/ClansApi.md#apiv1clansmedelete) | **DELETE** /api/v1/clans/me | Удаление своего клана
*ClansApi* | [**apiV1ClansMeGet**](docs/Api/ClansApi.md#apiv1clansmeget) | **GET** /api/v1/clans/me | Текущий клан пользователя
*ClansApi* | [**apiV1ClansMeInviteCodeDelete**](docs/Api/ClansApi.md#apiv1clansmeinvitecodedelete) | **DELETE** /api/v1/clans/me/invite-code | Удаление инвайт-кода клана
*ClansApi* | [**apiV1ClansMeInviteCodeExpireDelete**](docs/Api/ClansApi.md#apiv1clansmeinvitecodeexpiredelete) | **DELETE** /api/v1/clans/me/invite-code/expire | Удаление срока действия инвайт-кода
*ClansApi* | [**apiV1ClansMeInviteCodeExpirePost**](docs/Api/ClansApi.md#apiv1clansmeinvitecodeexpirepost) | **POST** /api/v1/clans/me/invite-code/expire | Установка срока действия инвайт-кода
*ClansApi* | [**apiV1ClansMeInviteCodeGet**](docs/Api/ClansApi.md#apiv1clansmeinvitecodeget) | **GET** /api/v1/clans/me/invite-code | Получение инвайт-кода клана
*ClansApi* | [**apiV1ClansMeInviteCodePost**](docs/Api/ClansApi.md#apiv1clansmeinvitecodepost) | **POST** /api/v1/clans/me/invite-code | Создание инвайт-кода клана
*ClansApi* | [**apiV1ClansMeInviteCodeRevokePost**](docs/Api/ClansApi.md#apiv1clansmeinvitecoderevokepost) | **POST** /api/v1/clans/me/invite-code/revoke | Перевыпуск инвайт-кода клана
*ClansApi* | [**apiV1ClansMeKickPost**](docs/Api/ClansApi.md#apiv1clansmekickpost) | **POST** /api/v1/clans/me/kick | Исключение участника из клана
*ClansApi* | [**apiV1ClansMeMembersGet**](docs/Api/ClansApi.md#apiv1clansmemembersget) | **GET** /api/v1/clans/me/members | Участники клана
*ClansApi* | [**apiV1ClansMeRoleGet**](docs/Api/ClansApi.md#apiv1clansmeroleget) | **GET** /api/v1/clans/me/role | Роль пользователя в клане
*ClansApi* | [**apiV1ClansPost**](docs/Api/ClansApi.md#apiv1clanspost) | **POST** /api/v1/clans | Создание клана
*ModersApi* | [**apiV1ModersDeleteCheckGet**](docs/Api/ModersApi.md#apiv1modersdeletecheckget) | **GET** /api/v1/moders/delete-check | Проверка прав и данных для удаления сообщения
*ModersApi* | [**apiV1ModersMutePreparePost**](docs/Api/ModersApi.md#apiv1modersmutepreparepost) | **POST** /api/v1/moders/mute/prepare | Подготовка параметров мута
*ModersApi* | [**apiV1ModersResolveTargetPost**](docs/Api/ModersApi.md#apiv1modersresolvetargetpost) | **POST** /api/v1/moders/resolve-target | Определение целевого пользователя для модерации
*PromosApi* | [**apiV1PromosActivatePost**](docs/Api/PromosApi.md#apiv1promosactivatepost) | **POST** /api/v1/promos/activate | Активация промокода
*PromosApi* | [**apiV1PromosCodeDelete**](docs/Api/PromosApi.md#apiv1promoscodedelete) | **DELETE** /api/v1/promos/{code} | Удаление промокода
*PromosApi* | [**apiV1PromosCodeExpireDelete**](docs/Api/PromosApi.md#apiv1promoscodeexpiredelete) | **DELETE** /api/v1/promos/{code}/expire | Удаление срока действия промокода
*PromosApi* | [**apiV1PromosCodeExpirePost**](docs/Api/PromosApi.md#apiv1promoscodeexpirepost) | **POST** /api/v1/promos/{code}/expire | Установка срока действия промокода
*PromosApi* | [**apiV1PromosCodePatch**](docs/Api/PromosApi.md#apiv1promoscodepatch) | **PATCH** /api/v1/promos/{code} | Редактирование промокода
*PromosApi* | [**apiV1PromosGet**](docs/Api/PromosApi.md#apiv1promosget) | **GET** /api/v1/promos | Список промокодов пользователя
*PromosApi* | [**apiV1PromosPost**](docs/Api/PromosApi.md#apiv1promospost) | **POST** /api/v1/promos | Создание промокода
*PromosApi* | [**apiV1PromosStatsGet**](docs/Api/PromosApi.md#apiv1promosstatsget) | **GET** /api/v1/promos/stats | Статистика по промокодам
*StandardApi* | [**apiV1StandardBalanceGet**](docs/Api/StandardApi.md#apiv1standardbalanceget) | **GET** /api/v1/standard/balance | Баланс пользователя
*StandardApi* | [**apiV1StandardBonusPost**](docs/Api/StandardApi.md#apiv1standardbonuspost) | **POST** /api/v1/standard/bonus | Ежедневный бонус
*StandardApi* | [**apiV1StandardHelpContextGet**](docs/Api/StandardApi.md#apiv1standardhelpcontextget) | **GET** /api/v1/standard/help-context | Контекст ролей для /help
*StandardApi* | [**apiV1StandardProfileGet**](docs/Api/StandardApi.md#apiv1standardprofileget) | **GET** /api/v1/standard/profile | Профиль пользователя
*StandardApi* | [**apiV1StandardProfileInitPost**](docs/Api/StandardApi.md#apiv1standardprofileinitpost) | **POST** /api/v1/standard/profile/init | Инициализация профиля в ЛС
*StandardApi* | [**apiV1StandardStartGroupPost**](docs/Api/StandardApi.md#apiv1standardstartgrouppost) | **POST** /api/v1/standard/start/group | Регистрация группового чата
*StandardApi* | [**apiV1StandardTopBalanceGet**](docs/Api/StandardApi.md#apiv1standardtopbalanceget) | **GET** /api/v1/standard/top/balance | Топ по балансу
*StandardApi* | [**apiV1StandardTopMessagesGet**](docs/Api/StandardApi.md#apiv1standardtopmessagesget) | **GET** /api/v1/standard/top/messages | Топ по сообщениям
*StandardApi* | [**apiV1StandardVipPost**](docs/Api/StandardApi.md#apiv1standardvippost) | **POST** /api/v1/standard/vip | Выдача или проверка VIP-статуса

## Models

- [ApiV1PromosStatsGet200Response](docs/Model/ApiV1PromosStatsGet200Response.md)
- [BackendRoutesHandlersBonusRequest](docs/Model/BackendRoutesHandlersBonusRequest.md)
- [BackendRoutesHandlersClanAPIResponse](docs/Model/BackendRoutesHandlersClanAPIResponse.md)
- [BackendRoutesHandlersClanRequest](docs/Model/BackendRoutesHandlersClanRequest.md)
- [BackendRoutesHandlersModerAPIResponse](docs/Model/BackendRoutesHandlersModerAPIResponse.md)
- [BackendRoutesHandlersPrepareMuteRequest](docs/Model/BackendRoutesHandlersPrepareMuteRequest.md)
- [BackendRoutesHandlersProfileInitRequest](docs/Model/BackendRoutesHandlersProfileInitRequest.md)
- [BackendRoutesHandlersPromoAPIResponse](docs/Model/BackendRoutesHandlersPromoAPIResponse.md)
- [BackendRoutesHandlersPromoRequest](docs/Model/BackendRoutesHandlersPromoRequest.md)
- [BackendRoutesHandlersPromoStatItem](docs/Model/BackendRoutesHandlersPromoStatItem.md)
- [BackendRoutesHandlersResolveTargetRequest](docs/Model/BackendRoutesHandlersResolveTargetRequest.md)
- [BackendRoutesHandlersStandardAPIResponse](docs/Model/BackendRoutesHandlersStandardAPIResponse.md)
- [BackendRoutesHandlersStandardDataPayload](docs/Model/BackendRoutesHandlersStandardDataPayload.md)
- [BackendRoutesHandlersStartGroupRequest](docs/Model/BackendRoutesHandlersStartGroupRequest.md)
- [BackendRoutesHandlersVipRequest](docs/Model/BackendRoutesHandlersVipRequest.md)
- [FlorenbotBackendEngineStructsUser](docs/Model/FlorenbotBackendEngineStructsUser.md)

## Authorization
Endpoints do not require authorization.

## Tests

To run the tests, use:

```bash
composer install
vendor/bin/phpunit
```

## Author



## About this package

This PHP package is automatically generated by the [OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `1.0`
    - Generator version: `7.28.0`
- Build package: `org.openapitools.codegen.languages.PhpClientCodegen`
