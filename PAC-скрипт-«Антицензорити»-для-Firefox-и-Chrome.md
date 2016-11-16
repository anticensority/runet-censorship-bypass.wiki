Постоянная ссылка: https://rebrand.ly/ac-anticensority

--------------------

PAC-скрипт _«Антицензорити»_ определяет блокировки по доменному имени или IP-адресу.  
Также мы содержим [PAC-скрипт _«Антизапрет»_](https://antizapret.prostovpn.org).

__Внимание__: В отличие от PAC-скрипта _«Антизапрет»_ в этом PAC-скрипте нет своих встроенных прокси-серверов, вам придётся предоставить свои прокси (это возможно в расширении) или локальный Тор. Некоторую информацию о Торе можно подчерпнуть на странице https://git.io/ac-tor (даже если вы не используете расширение).

## Chrome и Windows/Linux

Для браузера __Chrome__ скрипт работает только через наше расширение.*

*__Не устанавливайте, пожалуйста, скрипт, как URL в СИСТЕМНЫХ настройках Windows/IE/Chrome__, т.к. у Windows проблемы с кешированием, что сильно нагружает ~наши~ сервера GitHub'а. У Linux'а проблем с кешированием нет.

## Firefox

Для браузера __Firefox__ скрипт можно установить в настройках как URL:

1. В Firefox открыть адрес `about:preferences#advanced`, вкладка `"Network / Сеть"`.
2. Скопировать URL: https://raw.githubusercontent.com/anticensority/generated-pac-scripts/master/anticensority.pac
3. Или этот URL: __https://git.io/ac-anticensority-pac__
4. Вставить URL в `кнопка "Settings / Настройки" > пункт "Automatic proxy configuration URL / URL автоматической настройки сервиса прокси"`.

UPD: https://rebrand.ly/ac-anticensority-pac сейчас заблочен.

## Android

P.S. У меня после устновки скрипта на Android перестало грузиться приложение YouTube!

Android 5.0+: Настройки → Wi-Fi → Нажать и удерживать активную Wi-Fi сеть → Изменить настройки → Установить «Прокси» в «Proxy Auto-Configuration», вставить ссылку __https://git.io/ac-anticensority-pac__

## Ссылки

[Репозитрий скрипта](//github.com/anticensorship-russia/generated-pac-scripts/)