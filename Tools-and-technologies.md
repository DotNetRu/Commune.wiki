При разработке используем

**Средства разработки**
* VS2017 15.6 (возможно будет меняться)

В проекте
* ASP.NET Core 2.0 (cross-platform, server Kestrel)
* Все проекты должны поддерживать .NET Core

Units tests:
* xUnit
* Moq
* [FluentAssertions](http://fluentassertions.com/)

Dependency injection:
* Autofac + IServiceCollection (для ASP. NET Core)

Logging:
* [Microsoft.Extensions.Logging.ILogger<T>](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.ilogger-1?view=aspnetcore-2.0) (Описание [здесь](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging/?tabs=aspnetcore2x))
* [Serilog](https://github.com/serilog/serilog-aspnetcore)

ORM:
* EfCore

Database:
* Пока под вопросом

Deployment environment:
* Docker
* Azure


