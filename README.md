```csharp
var vasily = new Developer();

vasily.Name = "Vasily Domakov";
vasily.Country = "Russia";

vasily.Links = {
    Telegram = "@DropTrigger",
    Vk = "vasil1x",
    Mail = "vasya.domakov@mail.ru"
};

vasily.Skills = new() {
    DotNet(),
    AspNetCore(),
    Docker(),
    TypeScript(),
    React(),
    Mvvm(),
    MsSql(),
    PostgreSql(),
    Sql(),
};
```
