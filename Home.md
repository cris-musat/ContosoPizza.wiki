* dotnet --list-sdks
`<br />`
* dotnet new webapi -f net6.0
`<br />`
1. dotnet dev-certs https --clean
1. dotnet dev-certs https --trust
`<br />`
1. dotnet build
1. dotnet run
`<br />`
* dotnet tool install -g Microsoft.dotnet-httpprepl
> httprepl https://localhost:7062
`<br />`
### POST request 
* post -c "{"name":"Hawaii", "isGlutenFree":false}"