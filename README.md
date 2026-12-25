# Todo.Core

Простая .NET-библиотека для работы со списком задач (add / remove / find / mark done).

## Установка через NuGet (GitHub Packages)

### 1. Настройка источника пакетов

Создайте или обновите `nuget.config` в корне проекта-потребителя:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="github" value="https://nuget.pkg.github.com/liana935/index.json" />
  </packageSources>
</configuration>