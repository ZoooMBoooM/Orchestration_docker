### Домашнее задание к занятию 4 «Оркестрация группой Docker контейнеров на примере Docker Compose» - Князев Евгений

# Задача 1<br>

https://hub.docker.com/repository/docker/zooombooom/custom-nginx/general

# Задача 2<br>

1. Запустите ваш образ custom-nginx:1.0.0 командой docker run в соответвии с требованиями:
имя контейнера "ФИО-custom-nginx-t2"
контейнер работает в фоне
контейнер опубликован на порту хост системы 127.0.0.1:8080

![Screenshot_1](./screenshots/Screenshot_1.jpg)

2. Не удаляя, переименуйте контейнер в "custom-nginx-t2"

![Screenshot_2](./screenshots/Screenshot_2.jpg)

3. Выполните команду date +"%d-%m-%Y %T.%N %Z" ; sleep 0.150 ; docker ps ; ss -tlpn | grep 127.0.0.1:8080  ; docker logs custom-nginx-t2 -n1 ; docker exec -it custom-nginx-t2 base64 /usr/share/nginx/html/index.html

![Screenshot_3](./screenshots/Screenshot_3.jpg)

4. Убедитесь с помощью curl или веб браузера, что индекс-страница доступна.

![Screenshot_4](./screenshots/Screenshot_4.jpg)

# Задача 3

Воспользуйтесь docker help или google, чтобы узнать как подключиться к стандартному потоку ввода/вывода/ошибок контейнера "custom-nginx-t2".
Подключитесь к контейнеру и нажмите комбинацию Ctrl-C.
Выполните docker ps -a и объясните своими словами почему контейнер остановился.

![Screenshot_5](./screenshots/Screenshot_5.jpg)

Объяснение: контейнер работает пока работает его основной процесс. Ctrl + C прервал процес nginx, после чего docker остановил контейнер.

Перезапустите контейнер
Зайдите в интерактивный терминал контейнера "custom-nginx-t2" с оболочкой bash.
Установите любимый текстовый редактор(vim, nano итд) с помощью apt-get.

![Screenshot_6](./screenshots/Screenshot_6.jpg)

Отредактируйте файл "/etc/nginx/conf.d/default.conf", заменив порт "listen 80" на "listen 81".

![Screenshot_7](./screenshots/Screenshot_7.jpg)

Запомните(!) и выполните команду nginx -s reload, а затем внутри контейнера curl http://127.0.0.1:80 ; curl http://127.0.0.1:81.

![Screenshot_8](./screenshots/Screenshot_8.jpg)

Выйдите из контейнера, набрав в консоли exit или Ctrl-D.
Проверьте вывод команд: ss -tlpn | grep 127.0.0.1:8080 , docker port custom-nginx-t2, curl http://127.0.0.1:8080. Кратко объясните суть возникшей проблемы.

![Screenshot_9](./screenshots/Screenshot_9.jpg)

Объяснение: ошибка возникает, т.к. был изменен порт, который слушает nginx с 80 на 81, а проброс с хоста остался на 8080:80.

Удалите запущенный контейнер "custom-nginx-t2", не останавливая его.

![Screenshot_10](./screenshots/Screenshot_10.jpg)

# Задача 4

Запустите первый контейнер из образа centos c любым тегом в фоновом режиме, подключив папку текущий рабочий каталог $(pwd) на хостовой машине в /data контейнера, используя ключ -v.
Запустите второй контейнер из образа debian в фоновом режиме, подключив текущий рабочий каталог $(pwd) в /data контейнера.

![Screenshot_11](./screenshots/Screenshot_11.jpg)

Подключитесь к первому контейнеру с помощью docker exec и создайте текстовый файл любого содержания в /data.
Добавьте ещё один файл в текущий каталог $(pwd) на хостовой машине.
Подключитесь во второй контейнер и отобразите листинг и содержание файлов в /data контейнера.

![Screenshot_12](./screenshots/Screenshot_12.jpg)

# Задача 5

1. Создайте отдельную директорию(например /tmp/netology/docker/task5) и 2 файла внутри него: "compose.yaml" и "docker-compose.yaml".

![Screenshot_13](./screenshots/Screenshot_13.jpg)

![Screenshot_14](./screenshots/Screenshot_14.jpg)

![Screenshot_15](./screenshots/Screenshot_15.jpg)

И выполните команду "docker compose up -d". Какой из файлов был запущен и почему?

![Screenshot_16](./screenshots/Screenshot_16.jpg)

Объяснение: существует приоритет файлов конфигурации: compose.yaml, compose.yml, docker-compose.yaml, docker-compose.yml, поэтому запустился compose.yaml.

2. Отредактируйте файл compose.yaml так, чтобы были запущенны оба файла

![Screenshot_17](./screenshots/Screenshot_17.jpg)

![Screenshot_18](./screenshots/Screenshot_18.jpg)

3. Выполните в консоли вашей хостовой ОС необходимые команды чтобы залить образ custom-nginx как custom-nginx:latest в запущенное вами, локальное registry.

![Screenshot_19](./screenshots/Screenshot_19.jpg)

4. Откройте страницу "https://127.0.0.1:9000" и произведите начальную настройку portainer.(логин и пароль адмнистратора)

![Screenshot_20](./screenshots/Screenshot_20.jpg)

5. Перейдите на страницу "http://127.0.0.1:9000/#!/2/docker/containers", выберите контейнер с nginx и нажмите на кнопку "inspect". В представлении <> Tree разверните поле "Config" и сделайте скриншот от поля "AppArmorProfile" до "Driver".

![Screenshot_21](./screenshots/Screenshot_21.jpg)
![Screenshot_22](./screenshots/Screenshot_22.jpg)

6. Удалите любой из манифестов компоуза(например compose.yaml). Выполните команду "docker compose up -d". Прочитайте warning, объясните суть предупреждения и выполните предложенное действие.

![Screenshot_23](./screenshots/Screenshot_23.jpg)

Объеснение: Docker Compose перестал видеть сервис portainer. Контейнер task5-portainer-1 остался запущен, но Compose считает его "осиротевшим" — он не управляется текущим файлом конфигурации.

7. Погасите compose-проект ОДНОЙ командой

![Screenshot_24](./screenshots/Screenshot_24.jpg)