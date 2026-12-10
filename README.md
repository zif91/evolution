# Evolution CMS — тестовая сборка r4

r4 объединяет ветку сообщества `3.2.0` (коммит `a494f77a3`) и тестовый r3 с интеграцией DocumentManager. Для этой сборки нужен PHP 8.3+.

**[Скачать ZIP ядра r4 с зависимостями](https://github.com/zif91/evolution/releases/download/illuminate-13-20261210-r4/evolution-illuminate13-r4.zip)** · [Описание и контрольные суммы](https://github.com/zif91/evolution/releases/tag/illuminate-13-20261210-r4)

Для установки через браузер используйте ZIP ядра из выпуска. В архиве исходников GitHub зависимости устанавливаются командой `composer install` из каталога `core`. Дополнительные пакеты поставляются отдельно. Обновление существующего сайта проверяйте на копии с резервной копией файлов и БД.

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
2. Скачайте **ZIP ядра r4** по ссылке выше. Архив `fixed-packages.zip` содержит дополнительные пакеты и не заменяет ядро.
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
