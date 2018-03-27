# Описание задачи
Для интеграции серверной части с клиентами, необходимо описать контракт взаимодействия, желательно в легко доступной форме, как для клиентов, так и для разработчиков.

# Предложение
Контракт серверной части будет представлять собой Rest API. Для его описания предлагается использовать язык raml. Он достаточно простой для понимания, а также по нему может генерироваться html документация. Также он позволяет писать в стиле Contract First, т.е. сначала сделать api, а потом уже его реализацию. Плюс есть вспомогательные утилиты, которые могут генерировать  для различных языков клиентские обертки по выбранному контракту.

# Полезные ссылки:
* [Проектирование Rest API](https://docs.microsoft.com/ru-ru/azure/architecture/best-practices/api-design)
* [Сайт, посвященный raml](http://raml.org)
## Описание языка
* https://github.com/raml-org/raml-spec/blob/master/versions/raml-10/raml-10.md
* https://raml.org/developers/raml-100-tutorial
* https://raml.org/developers/raml-200-tutorial
## Средства для просмотра, редактирования
* RAML Package for ATOM (https://atom.io/packages/raml)
* API Workbench (http://apiworkbench.com/)
* API Console (https://github.com/mulesoft/api-console)

## Различные проекты, связанные с raml (утилиты, библиотеки и т.п.)
* https://raml.org/projects
* https://github.com/search?utf8=%E2%9C%93&q=RAML
* https://github.com/raml2html/raml2html (генерация html по raml)