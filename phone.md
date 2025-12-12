Мобильный клиент из раздела [Releases](https://github.com/MatsuriDayo/NekoBoxForAndroid/releases)

Добавим правила маршрутизации для сайтов браузера (пропустите, если вас не интересует браузер), также, как и для ПК. Жмём на значок меню в левом верхнем углу и переходим в "Маршруты". Включаем пункты: "Блокировать рекламу", "Блокировать аналитику", "Правило домена для Russia" и "Правило IP для Russia".

В правиле "Правило домена для Russia" меняем строку `geosite:ru` на строку `geosite:category-ru` (почему-то в версии 1.3.2 nekoray это вызывает проблему).

Добавляем правила для русских сайтов (о настройке маршрутизации на Андроид версии nekoray неплохо написано [здесь](https://telegra.ph/NekoBox-dlya-Android-moshchnyj-klient-dlya-OutlineShadowSocks-02-18)). В правом верхнем углу нажмите на значок "дороги" с плюсиком и в поле "domain" вставьте правила, перечисленные ниже:
>    ```JSON
>    keyword:yandex
>    keyword:yastatic
>    keyword:yadi.sk
>    keyword:xn--80aswg
>    keyword:xn--d1acpjx3f.xn--p1ai
>    keyword:xn--c1avg
>    keyword:xn--80asehdb
>    keyword:xn--p1acf
>    keyword:xn--p1ai
>    keyword:google.com
>    keyword:gstatic.com
>    keyword:yahoo
>    keyword:bing
>    keyword:tineye
>    keyword:duckduckgo
>    keyword:apple
>    keyword:vk.com
>    keyword:userapi.com
>    keyword:vk-cdn.me
>    keyword:mvk.com
>    keyword:vk-cdn.net
>    keyword:vk-portal.net
>    keyword:vk.cc
>    keyword:icq
>    keyword:livejournal
>    keyword:microsoft
>    keyword:live.com
>    keyword:login.live
>    keyword:tradingviewkeyword
>    domain:.ru
>    domain:.su
>    domain:.by
>    ```

Затем нажмите ОК и в самом низу в поле "outbound" выберите "Обход" (на самом деле это значит пускать трафик напрямую, а не через прокси). Нажмите на галочку в верхнем правом углу и убедитесь, что правило включено. При желании, здесь же можно указать и приложения, но мы их укажем через режим TUN/VPN.

Снова открываем боковое меню и идём в раздел "Настройки". Убеждаемся, что включены "Сервисный режим" - VPN, "Реализация TUN" - Mixed, а также включён анализ трафика (режим sniff result for routing). 
Далее включаем "Режим VPN для приложений" (в разделе Настройка маршрута) и нажимаем на него, откроется окно, где можно выбрать приложения для проксирования. Сверху выбираем "прокси" и добавляем приложения, которые хотим проксировать.
