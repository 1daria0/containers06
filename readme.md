# IWNO6: Взаимодействие контейнеров
## Цель работы 

Выполнив данную работу мы научились управлять взаимодействованием нескольких контейнеров.

## Задание

Создать php приложение на базе двух контейнеров: `nginx`, `php-fpm`.

## Выполнение

1. Создала репозиторий `containers06` и скопировала его себе на компьютер.

```
D:\CV(2026)> git clone https://github.com/1daria0/containers06.git
```

2. Cоздала внутреннюю структуру папок.

```
D:\CV(2026)\containers06> mkdir -p mounts/site

D:\CV(2026)\containers06> mkdir nginx
```

3. Скопировала готовый PHP-сайт в папку mounts/site. 

```
cp -r D:\Projects\PHP\PHPLab_6\form_oop.php* mounts/site/
```

4. Создала конфигурацию Nginx.

```
D:\CV(2026)\containers06> $nginxConf = @"
>> server {
>>     listen 80;
>>     server_name _;
>>     root /var/www/html;
>>     index form_oop.php;
>>     location / {
>>         try_files `$uri `$uri/ /form_oop.php?`$args;
>>     }
>>     location ~ \.php$ {
>>         fastcgi_pass backend:9000;
>>         fastcgi_index form_oop.php;
>>         fastcgi_param SCRIPT_FILENAME `$document_root`$fastcgi_script_name;
>>         include fastcgi_params;
>>     }
>> }
>> "@
D:\CV(2026)\containers06> $nginxConf | Out-File -FilePath nginx\default.conf -Encoding utf8
```

5. Создала .gitignore

```
D:\CV(2026)\containers06> @"
>> # Ignore files and directories
>> mounts/site/*
>> "@ | Out-File -FilePath .gitignore -Encoding utf8
```

6. Создала сеть Docker.

```
D:\CV(2026)\containers06> docker network create internal
```

7. Запустила контейнер backend.

```
D:\CV(2026)\containers06> docker run -d `
>>   --name backend `
>>   --network internal `
>>   -v ${PWD}\mounts\site:/var/www/html `
>>   php:7.4-fpm
```

8. Запустила контейнер frontend.

```
D:\CV(2026)\containers06> docker run -d `
>>   --name frontend `
>>   --network internal `
>>   -p 80:80 `
>>   -v ${PWD}\mounts\site:/var/www/html `
>>   -v ${PWD}\nginx\default.conf:/etc/nginx/conf.d/default.conf `
>>   nginx:1.23-alpine
```

9. Проверила работу сайта 

В адресной строке ввела `http://localhost` и открылся сайт PHP.

10. Останавливаем и удаляем контейнеры.

```
D:\CV(2026)\containers06> docker stop frontend backend

D:\CV(2026)\containers06> docker rm frontend backend

D:\CV(2026)\containers06> docker network rm internal
```

## Контрольные вопросы 

**1. Каким образом в данном примере контейнеры могут взаимодействовать друг с другом?** 
Контейнеры взаимодействуют через пользовательскую сеть `internal`. Nginx обращается к PHP-FPM по имени контейнера `backend` и порту 9000, используя директиву `fastcgi_pass backend:9000` в конфигурации. Docker предоставляет внутренний DNS-сервер, который преобразует имя `backend` в IP-адрес контейнера в этой сети.

**2. Как видят контейнеры друг друга в рамках сети internal?**  
В пользовательской сети `internal` контейнеры могут обращаться друг к другу по своим именам, которые автоматически регистрируются в DNS сети. Также они видят все порты, открытые друг у друга, но изолированы от внешней сети.

**3. Почему необходимо было переопределять конфигурацию nginx?**  
Стандартная конфигурация nginx не умеет передавать PHP-запросы внешнему PHP-FPM. В ней либо отсутствует блок `location ~ \.php$`, либо `fastcgi_pass` указывает на сокет или локальный порт. Нам же нужно, чтобы nginx перенаправлял запросы к `.php` файлам на контейнер `backend:9000`. Поэтому мы монтируем свой `default.conf`, где явно задана эта настройка.