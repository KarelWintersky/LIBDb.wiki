Для генерации sitemap предлагается использовать [kwTools.SitemapGenerator](https://github.com/KarelWintersky/kwTools.SitemapGenerator).

1. Создаем пользователя с правами SELECT для доступа к базам:
```
CREATE USER 'sitemapcreator'@'localhost' IDENTIFIED BY 'sitemappassword';
GRANT SELECT ON database.* TO `sitemapcreator`@`localhost`;
FLUSH PRIVILEGES;
```
Здесь database база данных развернутого проекта.

2. Создаем конфигурационный файл
```

```