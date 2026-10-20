# Evolution CMS — тестовая сборка Illuminate 13

Этот форк содержит экспериментальную адаптацию Evolution CE 3.1.31 к **Illuminate 13 / PHP 8.3+**. Основная ветка — `upgrade/illuminate-13`.

**[Скачать готовый ZIP ядра r3](https://github.com/zif91/evolution/releases/download/illuminate-13-installer-20261010-r3/evolution-illuminate13-fixed.zip)** · [Описание выпуска и SHA256SUMS](https://github.com/zif91/evolution/releases/tag/illuminate-13-installer-20261010-r3) · [Результаты проверки установщика](docs/INSTALLER-TEST-2026-10-10.md)

Для повторяемого тестирования используйте ZIP из релиза. **Code → Download ZIP** на главной странице этого форка скачивает текущую ветку `upgrade/illuminate-13`, тоже с `core/vendor`; она может содержать изменения после r3. Перед скачиванием из другой ветки проверьте её название. Старые `3.1.x` и `3.3.x` сохранены отдельно и не являются этой тестовой сборкой.

Требуется **PHP 8.3 или новее** в веб-сервере. PHP 8.1 из старых инструкций для r3 не подходит. Используйте `vendor` из того же архива: каталог от другой версии CMS несовместим.

Это **prerelease**. Через браузер проверены чистая установка, обычное и расширенное обновления копии сайта. Полный путь через Updater с пользовательскими Composer-пакетами пока не подтверждён; тестируйте на отдельной копии с резервной копией файлов и БД. [Границы совместимости](UPGRADE-LARAVEL-13.md).

![evocms](https://user-images.githubusercontent.com/523389/167645693-694ca1c1-fb53-45d5-aa63-e3d8c5e1cc84.jpg)

[![CMS Evolution](https://img.shields.io/badge/CMS-Evolution-brightgreen.svg)](https://github.com/evocms-community/evolution) [![Тестовые выпуски](https://img.shields.io/badge/Illuminate_13-prerelease-orange)](https://github.com/zif91/evolution/releases) ![PHP version](https://img.shields.io/badge/PHP->=v8.3-green.svg?php=8.3) [![Documentation](https://img.shields.io/badge/Documentation-processed-orange.svg)](https://github.com/evocms-community/docs/)


## What is Evolution CMS
**Evolution CMS** is an open source Content Management System and Application Framework.

## History
Initially inspired by **Etomite 0.6**, then continued as **MODX Evolution 0.7 - 1.0.8** - it is an ongoing project written by *Raymond Irving* and a core team of contributors **MODX**, now its **Evolution CMS** maintained by a team of contributors at the **Evolution CMS Project**.

## License
**Evolution CMS** is distributed under the **GPL license** and is now run by a professional team of developers from all over the world. Visit the Forums for more information.

## Features
**Evolution CMS** provides a fast, lightweight and powerful framework to deploy and secure your websites and web applications.

For example, it gives you a true system for registered web users and groups that is separate from administration users. You can grant some web users access to one page and others access to another page.

For content management, you can easily duplicate documents, folders (and all their children!), chunks and snippets.

The most significant, though, is **Evolution CMS's** ability to empower you to quickly and easily create and maintain a rich and dynamic website like never before.

## Установка тестовой сборки

1. Выберите PHP 8.3+ в настройках локального веб-сервера.
2. Скачайте **ZIP ядра r3** по ссылке выше. Архив `fixed-packages.zip` содержит дополнительные пакеты и не заменяет ядро.
3. Для новой установки распакуйте ядро в отдельный каталог сайта, создайте пустую тестовую БД и откройте `/install/` в браузере.
4. Пройдите веб-мастер, затем проверьте вход в менеджер и страницы сайта.

Для существующего сайта используйте отдельную копию файлов и БД и режим обновления. Не выбирайте новую установку поверх рабочего сайта. [Что проверено и что ещё не подтверждено](docs/INSTALLER-TEST-2026-10-10.md).

Команда `composer create-project evocms/evolution` и [официальный установщик](https://github.com/evocms-community/installer) относятся к upstream Evolution и не выбирают автоматически эту экспериментальную ветку нашего форка. [Официальная документация Evolution](https://github.com/evocms-community/docs/).

## Docker
To run **Evolution CMS** using docker make **docker-compose up -d** command in your terminal. Additional configs and access parameters you can find in **docker-compose.yml** file and **docker** folder 

## References
| Reference  | Website |
| ------------- | ------------- |
| Official Website | https://evo-cms.com/ |
| | https://evocms.ru/ |
| Community Forums | https://forum.evo-cms.com/ |
| | https://community.evocms.ru/ |
| Documentation | https://docs.evo-cms.com |
| | https://github.com/evocms-community/docs |
| | https://evolution-docs.com |
| Downloads (этот форк) | https://github.com/zif91/evolution/releases |
| Translations | https://app.transifex.com/evo-cms-community/evolution-3x/dashboard/ |
| Add-ons | https://extras.evocms.ru |
| Telegram group | https://t.me/evo_cms |
| Youtube| https://www.youtube.com/channel/UCS7ZUn62Qln_OhHSVaFTTig |
