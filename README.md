<p align="center">
  <img src="docs/banner.png" alt="Wiksent — IT support &amp; automation" width="100%">
</p>

<h1 align="center">Wiksent</h1>

<p align="center">
  ИТ-поддержка и автоматизация · <i>IT support &amp; Service Desk automation</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/PowerShell-5391FE?logo=powershell&logoColor=white" alt="PowerShell">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/go2rtc-2E8B57?logo=webrtc&logoColor=white" alt="go2rtc">
  <img src="https://img.shields.io/badge/Jira-0052CC?logo=jira&logoColor=white" alt="Jira">
  <img src="https://img.shields.io/badge/Confluence-172B4D?logo=confluence&logoColor=white" alt="Confluence">
  <img src="https://img.shields.io/badge/Zabbix-D40000?logo=zabbix&logoColor=white" alt="Zabbix">
  <img src="https://img.shields.io/badge/GitLab%20CI-FC6D26?logo=gitlab&logoColor=white" alt="GitLab CI">
</p>

---

### Коротко

ИТ-поддержка и системное администрирование: процессы Service Desk, Jira/Confluence,
инфраструктура Windows. Автоматизирую рутину: Python, PowerShell, Jira REST API, LLM-агенты.
Иногда довожу до релиза собственные инструменты — когда готового решения под задачу нет.

### Чем занимаюсь

- **Инфраструктура и поддержка** — Windows, Active Directory, GPO, DNS/DHCP, VPN, сеть,
  периферия; удалённая диагностика (PowerShell, WinRM).
- **Service Desk** — Jira/Confluence, ScriptRunner, SLA, маршрутизация и эскалации,
  регламенты и база знаний.
- **Автоматизация** — Python, REST API, Telegram Bot API, LLM-провайдеры, GitLab CI, тесты;
  агент для классификации и маршрутизации заявок.
- **Мониторинг и учёт** — Zabbix, Grafana, 1С:КА.
- **Документация** — инструкции, статьи, база знаний.

### Проекты

| Проект | Что это |
|---|---|
| [**stoglaz**](https://github.com/Wiksent/stoglaz) | Веб-стена для RTSP-камер: своя панель вместо мобильного приложения. go2rtc + WebView2, установщик для Windows, 43 автотеста. <br> [Скачать](https://github.com/Wiksent/stoglaz/releases/latest) · [Подробнее](https://github.com/Wiksent/stoglaz#stoglaz--сто-глаз-на-одном-экране) |
| [**hp-lj1000-win11**](https://github.com/Wiksent/hp-lj1000-win11) | 64-битный драйвер + установщик для HP LaserJet 1000 (2001) на Windows 10/11. <br> [Скачать](https://github.com/Wiksent/hp-lj1000-win11/releases/latest) · [Как это работает](https://github.com/Wiksent/hp-lj1000-win11#как-это-работает) |

---

### Stoglaz — стена для RTSP-камер

<p align="center">
  <img src="https://raw.githubusercontent.com/Wiksent/stoglaz/main/docs/screenshot.png" alt="Stoglaz — панель камер" width="100%">
</p>

У камер TP-Link Tapo нет приложения для ПК, а смотреть 11 уличных камер с телефона
неудобно. Пять лет эмуляторов Android ни к чему не привели — так появилась своя стена
на **go2rtc**, которая просто хорошо делает одно дело.

- **Своя панель** — сетка камер с перетаскиванием, размером, зумом, полным экраном, снимками.
- **Без облака** — камеры идут напрямую по RTSP, пароли остаются локально.
- **Модули** — диагностика (пинг, качество потока, журнал), Wi-Fi точки ASUS,
  котёл ReglerPro с тревогой перегрева, автовосстановление зависших потоков.
- **Приложение Windows** — `Stoglaz.exe` на WebView2: своё окно, значок, трей, автозапуск go2rtc.
- **Установщик и конфиги** — понятная папка `config`, настройки сохраняются при удалении.

Не записывает видео на диск и не детектирует движение — для этого есть NVR.
Задача панели — показать все камеры сразу и честно сказать, что с ними происходит.

### Принципы

- Сначала диагноз, потом код: понять, *почему* не работает, а не «попробовать драйвер от другой модели».
- Всё воспроизводимо: скрипты, CI, релизы с хешами.
- Уважать чужой труд: атрибуция и лицензии.
- Интерфейс — для человека: понятные подписи важнее модных эффектов.

---

<p align="center"><i>Открыт к задачам по автоматизации поддержки и Service Desk.</i></p>
