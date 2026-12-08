# Общие ресурсы perkd

| Файл | Что это |
|---|---|
| `favicon.svg` | Иконка perkd: зелёный квадрат со свечением, фон под светлую и тёмную тему системы; в Firefox свечение «дышит» |
| `favicon.ico` | Та же иконка 16/32/48 px для браузеров без поддержки SVG |

Подключение в шаблоне модуля:

```html
<link rel="icon" href="/static/favicon.svg" type="image/svg+xml">
<link rel="icon" href="/favicon.ico" sizes="48x48">
```

Пока нет общего пакета `perkd-ui`, модули кладут копию в свой `static/`. Образец — price-tracker.
