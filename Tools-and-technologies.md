При разработке используем

**Средства разработки**
* VS2017 15.6 (возможно будет меняться)
* Swagger (https://swagger.io/swagger-editor/, https://app.swaggerhub.com)

**Frameworks**:
* Web frameworks: ASP.NET Core 2.0 (cross-platform, server Kestrel)
* Все проекта должны быть на .NET Core 2

**Units tests:**
* xUnit
* [Moq](https://www.nuget.org/packages/moq/)
* [FluentAssertions](http://fluentassertions.com/)

**Dependency injection**:
* IServiceCollection (как часть для ASP. NET Core)
* Autofac 

**Logging**:
* [Microsoft.Extensions.Logging.ILogger<<T>>](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.ilogger-1?view=aspnetcore-2.0) (Описание [здесь](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging/?tabs=aspnetcore2x))
* [Serilog](https://github.com/serilog/serilog-aspnetcore)

**ORM**:
* EfCore

**Database**:
* Пока под вопросом

**Build**:
* [Appveyour](https://www.appveyor.com/)

**Deployment environment**:
* Docker
* Azure