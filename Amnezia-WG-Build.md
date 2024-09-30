Сборка пакетов AmneziaWG для OpenWRT
Так как пакетов AmneziaWG до сих пор нет в официальном репозитории OpenWRT, их придется собирать самостоятельно. Процесс несложный и автоматизированный.

Создаем форк
Создаем форк [репозитория](https://github.com/yury-sannikov/awg-openwrt) с исходными файлами AmneziaWG. Затем в созданном форке переходим во вкладку Actions и нажать большую зеленую кнопку, чтобы разрешить для этого репозитория выполнение Github Actions: enable-gh-workflow
![](https://private-user-images.githubusercontent.com/11143109/356662997-874ecfe4-3e58-44c3-960e-d935ab7bfc9c.jpeg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Mjc3MjQ0MTUsIm5iZiI6MTcyNzcyNDExNSwicGF0aCI6Ii8xMTE0MzEwOS8zNTY2NjI5OTctODc0ZWNmZTQtM2U1OC00NGMzLTk2MGUtZDkzNWFiN2JmYzljLmpwZWc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwOTMwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDkzMFQxOTIxNTVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1kOTg4NWZlMTU4OTBmM2JiMzY3Y2FlNjFlMDBiMWU4MmJlYzFiYTkwNzY5MTQyNzU5NDc1NDBmMWU5NjEyMmU4JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.M0GGKS_7yLkwTF1mmCL0vrvGkPWnM4jeX-VLhXomGm0)

Указываем переменные для сборки
Далее в созданном форке нужно отредактировать в файле .github/workflows/build-module.yml переменные для сборки (build_env):

* tag - версия OpenWRT
* pkgarch - архитектура пакетов
* target - целевая платформа или серия устройств, для которых будет выполнена сборка
* subtarget - подкатегория целевой платформы
* vermagic - контрольная сумма, которая должна соответствовать определенной версии ядра

Переменные target, subtarget и tag проще всего посмотреть в LuCi: вкладка Status => System => Target Platform. Здесь до слэша указано значение target, а после - subtarget. Строчкой ниже Firmware Version - версия OpenWRT.

![](https://private-user-images.githubusercontent.com/11143109/356663095-819cda4b-eacc-4e1f-91c5-6f42937a6ce0.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Mjc3MjQ0MTUsIm5iZiI6MTcyNzcyNDExNSwicGF0aCI6Ii8xMTE0MzEwOS8zNTY2NjMwOTUtODE5Y2RhNGItZWFjYy00ZTFmLTkxYzUtNmY0MjkzN2E2Y2UwLmpwZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA5MzAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwOTMwVDE5MjE1NVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTU1ZDkyMjQ4YmYzMGY3MmM2Mjk1ZDE1OGU5ODY4ZDZmYzEzMDNhNWExNWU2MDNkZTlkODliYjU1OTExMTFiNjImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.1ddahgHXMkOUu0wbDWQvGcMAVnhj1Rlha8n1Sy3-W2Q)

Переменные pkgarch и vermagic можно получить, подключившись к роутеру по SSH и выполнив команду

opkg info kernel
pkgarch - значение поля Architecture, vermagic - последняя часть Version

![](https://private-user-images.githubusercontent.com/11143109/356663346-34cbcbe6-095d-47fd-8a42-4667ffbe7265.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Mjc3MjQ0MTUsIm5iZiI6MTcyNzcyNDExNSwicGF0aCI6Ii8xMTE0MzEwOS8zNTY2NjMzNDYtMzRjYmNiZTYtMDk1ZC00N2ZkLThhNDItNDY2N2ZmYmU3MjY1LmpwZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA5MzAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwOTMwVDE5MjE1NVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWFkZjEyNDhkNGI4MzUyNmE5YWZmZWM4ZDdhODRhYjU5NWY0NGNlMmM3ZjNkNDRjNzJjZGMxYTc1MmYwMzlhMGImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.OKkW-ZZCjROrysDAgJ_6OAWdDFH2DMFt1Kk4F4iGaRw)

Указываем нужные переменные, сохраняем и коммитим изменения

Запуск сборки пакетов
Теперь нужно создать релиз, чтобы запустить процесс сборки пакетов. Для этого в нашем форке переходим в Releases и кликаем кнопку Draft a new release. В открывшемся окне нажимаем Choose a tag, в выпадающем списке вводим новый тег вида vX.X.X (например, v1.0.0) и жмем внизу зеленую кнопку Publish release. В результате будет создан новый релиз и запущена джоба сборки пакетов. Спустя примерно 2 часа, если сборка пройдет без ошибок, на странице релиза в Assets добавятся 3 пакета с расширением .ipk: amneziawg-tools, kmod-amneziawg, luci-app-amneziawg.

Установка пакетов
Установить пакеты можно через LuCi: во вкладке System => Software нажать Upload Package, выбрать полученные пакеты и установить (пакет luci-app-amneziawg зависит от amneziawg-tools, поэтому устанавливается после него).

Автор: [Slava-Shchipunov](https://github.com/Slava-Shchipunov)