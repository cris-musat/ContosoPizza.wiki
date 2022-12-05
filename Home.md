* dotnet --list-sdks

* dotnet new webapi -f net6.0

1. dotnet dev-certs https --clean
1. dotnet dev-certs https --trust

1. dotnet build
1. dotnet run

* dotnet tool install -g Microsoft.dotnet-httpprepl
> httprepl https://localhost:7062

### POST request 
* post -c "{"name":"Hawaii", "isGlutenFree":false}"
