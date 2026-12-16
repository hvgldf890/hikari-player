<p align="center">
  <img src="assets/hikari.png" width="86" alt="">
</p>
<h1 align="center">Hikari Desktop</h1>
<p align="center">
  Новые серии, расписание и личная полка с аниме в одном окне.
</p>

<p align="center">
  <a href="https://github.com/hvgldf890/hikari-player/releases/download/v0.0.0.0-beta/Hikari-Setup-Windows-x64.exe"><img src="assets/windows.svg" width="264" alt="Скачать Hikari для Windows x64"></a>
</p>
<p align="center">
  <a href="https://github.com/hvgldf890/hikari-player/releases/tag/v0.0.0.0-beta">0.0.0.0 Beta</a>　·　Windows 10 и 11　·　x64　·　155 МБ
</p>

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/home-light.png">
  <img src="assets/home.png" width="100%" alt="Главная Hikari с новыми сериями, подборкой по жанрам и тройкой лидеров месяца">
</picture>

## Что посмотреть сегодня?

Нажмите **«Встряхнуть»** на главной, чтобы сменить подборку по жанрам. Если уже знаете, что ищете, откройте поиск клавишами <kbd>Ctrl</kbd> + <kbd>K</kbd>.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="assets/catalog.png"><img src="assets/catalog.png" width="100%" alt="Каталог с фильтрами по статусу, жанру и типу"></a>
      <p><strong>Каталог</strong><br>Выберите жанр и формат. Можно оставить только завершённые сериалы или посмотреть, что скоро выйдет.</p>
    </td>
    <td width="50%" valign="top">
      <a href="assets/schedule.png"><img src="assets/schedule.png" width="100%" alt="Расписание новых серий по дням недели"></a>
      <p><strong>Расписание</strong><br>Загляните в календарь, чтобы узнать, когда выйдет следующая серия. Время указано по Москве.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="assets/popular.png"><img src="assets/popular.png" width="100%" alt="Рейтинг аниме за последние 30 дней"></a>
      <p><strong>Популярное за 30 дней</strong><br>Посмотрите тройку лидеров или пролистайте всю тридцатку.</p>
    </td>
    <td width="50%" valign="top">
      <a href="assets/classics-light.png"><img src="assets/classics-light.png" width="100%" alt="Проверенная классика в светлой теме"></a>
      <p><strong>Проверенная классика</strong><br>От «Атаки титанов» до «Тетради смерти». Вернитесь к любимому сериалу или найдите тот, который пропустили.</p>
    </td>
  </tr>
</table>

## Первый запуск

1. [Скачайте установщик](https://github.com/hvgldf890/hikari-player/releases/download/v0.0.0.0-beta/Hikari-Setup-Windows-x64.exe) и запустите `Hikari-Setup-Windows-x64.exe`.
2. Откройте Hikari через меню «Пуск». Для загрузки каталога нужен интернет.
3. Войдите в аккаунт, чтобы сохранять тайтлы на полке и возвращаться к серии с того момента, где остановились.

Крестик сворачивает Hikari в область уведомлений. Чтобы закрыть приложение полностью, нажмите правой кнопкой на значок у часов и выберите **«Выйти»**.

<details>
<summary>Как проверить установщик</summary>

У первой беты пока нет цифровой подписи. Windows может показать предупреждение. Чтобы сверить файл, откройте PowerShell в папке с установщиком и выполните команду

```powershell
Get-FileHash -Algorithm SHA256 .\Hikari-Setup-Windows-x64.exe
```

Сравните полученное значение с SHA-256 на [странице выпуска](https://github.com/hvgldf890/hikari-player/releases/tag/v0.0.0.0-beta).

</details>

## Помогите проверить первую бету

Если открытие каталога затянулось или кнопка уехала за край окна, [расскажите, как это повторить](https://github.com/hvgldf890/hikari-player/issues/new). Укажите версию Windows, размер окна и сколько пришлось ждать. Обсуждение открытое, поэтому перед отправкой скриншота скройте личные данные.

