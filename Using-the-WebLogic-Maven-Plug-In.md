# Инстукция по использованию WebLogic Maven Plug-In

Данная инструкция предназначается для работы с сервером *weblogic* версии *12.2.1*. Также на вашем компьютере должен быть установлен *maven*. Подробные инструкции доступны по ссылке: *[Using the WebLogic Maven Plug-In](https://docs.oracle.com/middleware/1221/wls/WLPRG/maven.htm)*.

0) Проверьте все файлы с расширением *.bat* на правильность указанных параметров.   
Список файлов с расширением *.bat*:

1. *Installing_weblogic-maven-plugin_v12.2.1.bat* 
2. *wlst-start-server_base_domain_weblogic-maven-plugin.bat* 
3. *wlst-start-server_weblogic-maven-plugin.bat*
4. *wlst-stop-server_base_domain_weblogic-maven-plugin.bat*
5. *wlst-stop-server_weblogic-maven-plugin.bat*
6. *create-domain_weblogic-maven-plugin.bat*
7. *appc_weblogic-maven-plugin.bat*
8. *deploy_weblogic-maven-plugin.bat*
9. *redeploy_weblogic-maven-plugin.bat*

Список необходимых параметров: 
* *-Dsource=modules/view/target/view.war* - путь к архиву с веб-приложением
* *-Duser=weblogic* - имя пользователя сервера *weblogic* (желательно с админ правами)
* *-Dpassword=12345678* - пароль пользователя сервера *weblogic*
* *-DdomainHome=c:\oracle\middleware\oracle_home\user_projects\domains\maven-domain* - путь к домену (директория) 
* *-Dadminurl=t3://127.0.0.1:7001* - url-адресс по которому можно обратиться к серверу (!сервер должен быть запущен) 
 ...    
В каждом файле указанны необходимые параметры.

1.1) **Инсталяция weblogic-maven-plugin.** Для установки *weblogic-maven-plugin* в локальный maven репозитарий запустите *Installing_weblogic-maven-plugin_v12.2.1.bat*.
После выполнения каждого шага убедитесь, что BUILD SUCCESS. Если невозможно проследить  правильность выполнения файла, откройте окно команд и выполните операции из файла в нем. Выполнение  инсталяции weblogic-maven-plugin занимает 5-15 мин.

1.2) **Сборка проекта.** Сборку проекта можно выполнить с помощью окна комманд:
* *mvn clean install*

1.3) **Запуск сервера (домена).** Следует проверить файлы на правильность указанного пути в переменной *domainHome*. Файл *create-domain_weblogic-maven-plugin.bat* позволяет создать домен в укзанной в переменной *domainHome* директории. Далее следует запустить сервер с помощью файлов *wlst-start-server_weblogic-maven-plugin.bat* или *wlst-start-server_base_domain_weblogic-maven-plugin.bat* (отличие только в переменной *domainHome*). Сервер будет запущен в фоновом процессе.

2.1) **Подготовка приложения к деплою.** Проверьте правильность указанных переменных в файле *appc_weblogic-maven-plugin.bat*. Для подготовки архива с приложением к деплою, выполните файл *appc_weblogic-maven-plugin.bat* (запущенный сервер не требуется). 

2.2) **Деплой приложения.** Проверьте правильность указанных переменных в файле *deploy_weblogic-maven-plugin.bat*, после чего выполните указанный файл (требуется запущенный сервер).

2.3) **Редеплой приложения.** Проверьте правильность указанных переменных в файле *redeploy_weblogic-maven-plugin.bat*, после чего выполните указанный файл (требуется запущенный сервер).

3) **Остановка сервера.** Проверьте правильность указанных переменных в файле *wlst-stop-server_weblogic-maven-plugin.bat* или *wlst-stop-server_base_domain_weblogic-maven-plugin.bat*, после чего выполните соответствующий.

Функционал работы с плагином может быть расширен, для этого смотрите ссылку [в начале инструкции](#top). Также, переменные могут быть указанны в файле *pom.xml*.