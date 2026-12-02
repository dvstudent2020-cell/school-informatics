<!-- ===================== ШАПКА ===================== -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f766e,50:2563eb,100:7c3aed&height=220&section=header&text=School%20Informatics&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=10%E2%80%9311%20%D0%BA%D0%BB%D0%B0%D1%81%20%C2%B7%20Grades%2010%E2%80%9311&descAlignY=56&descSize=18" width="100%" alt="School Informatics" />

<a href="#-теми">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=800&color=22D3EE&center=true&vCenter=true&width=520&lines=%D0%91%D0%B0%D0%B7%D0%B8%20%D0%B4%D0%B0%D0%BD%D0%B8%D1%85%20%E2%86%92%20SQL-%D0%B7%D0%B0%D0%BF%D0%B8%D1%82%D0%B8;%D0%97%D0%B2%D1%83%D0%BA%20%E2%86%92%20%D0%BC%D0%BE%D0%BD%D1%82%D0%B0%D0%B6%20%D1%96%20%D0%B5%D1%84%D0%B5%D0%BA%D1%82%D0%B8;HTML%20%E2%86%92%20%D0%BF%D0%B5%D1%80%D1%88%D1%96%20%D1%81%D1%82%D0%BE%D1%80%D1%96%D0%BD%D0%BA%D0%B8;%D0%9A%D0%BE%D0%B6%D0%B5%D0%BD%20%D0%BA%D1%80%D0%BE%D0%BA%20%E2%80%94%20%D1%83%20%D0%BA%D0%BE%D0%BC%D1%96%D1%82%D0%B0%D1%85" alt="Typing animation" />
</a>

<br>

<img src="https://skillicons.dev/icons?i=sqlite,html,css,python,vscode,git,github&theme=dark" height="44" alt="SQLite, HTML, CSS, Python, VS Code, Git, GitHub" />

<br><br>

<img src="https://img.shields.io/github/last-commit/dvstudent2020-cell/school-informatics?style=for-the-badge&color=0f766e&label=%D0%BE%D1%81%D1%82%D0%B0%D0%BD%D0%BD%D1%96%D0%B9%20%D0%BA%D0%BE%D0%BC%D1%96%D1%82" alt="Last commit" />
<img src="https://img.shields.io/github/commit-activity/m/dvstudent2020-cell/school-informatics?style=for-the-badge&color=2563eb&label=%D0%BA%D0%BE%D0%BC%D1%96%D1%82%D1%96%D0%B2%20%D0%B7%D0%B0%20%D0%BC%D1%96%D1%81%D1%8F%D1%86%D1%8C" alt="Commit activity" />
<img src="https://img.shields.io/github/repo-size/dvstudent2020-cell/school-informatics?style=for-the-badge&color=7c3aed&label=%D1%80%D0%BE%D0%B7%D0%BC%D1%96%D1%80" alt="Repo size" />

</div>

<!-- ===================== УКРАЇНСЬКА ===================== -->

## 🇺🇦 Про репозиторій

Тут зібрані мої роботи з інформатики за шкільною програмою. Кожне завдання — окрема папка: умова своїми словами, результат і скріни.

> [!TIP]
> **Усі роботи виконано самостійно.** Історія комітів показує, як кожна робота просувалася крок за кроком — від першої таблиці до останнього виправлення.

## 📚 Теми

| | Тема | Інструменти | Прогрес |
|:-:|---|---|:-:|
| 🗄️ | **Бази даних** | dat.A · SQLite · SQL | ![](https://img.shields.io/badge/4%2F4-done-0f766e?style=flat-square) |
| 🎧 | **Обробка звуку** | Audacity 4 | ![](https://img.shields.io/badge/1%2F1-done-0f766e?style=flat-square) |
| 🌐 | [**HTML**](grade-10/03-html) | VS Code · Septertech | ![](https://img.shields.io/badge/2%2F2-done-0f766e?style=flat-square) |

<details>
<summary><b>🗄️ Бази даних — що зроблено</b></summary>
<br>

- [x] Структура таблиць БД «Бібліотека»: ключі та зв'язки
- [x] Пошук, сортування та фільтрування даних
- [x] Запити на вибірку (Запит41–46), зокрема з об'єднанням таблиць
- [x] Підсумковий тест — 20/20

**Схема бази даних:**

```mermaid
erDiagram
    AUTHORS ||--o{ BOOKS : "пише"
    BOOKS   ||--o{ LOANS : "видається"
    AUTHORS ||--o{ LOANS : "автор книги"

    AUTHORS {
        TEXT id_author PK "ID_АВТОРА"
        TEXT first_name "ІМЯ"
        TEXT last_name "ПРІЗВИЩЕ"
        INT  birth_year "РІК_НАРОДЖЕННЯ"
        TEXT country "КРАЇНА_ПОХОДЖЕННЯ"
    }
    BOOKS {
        TEXT id_book PK "ID_КНИГИ"
        TEXT title "НАЗВА"
        TEXT id_author FK "ID_АВТОРА"
        TEXT genre "ЖАНР"
        INT  year "РІК_ВИДАННЯ"
        INT  copies "КІЛЬКІСТЬ_ПРИМІРНИКІВ"
    }
    LOANS {
        INT  id_record PK "ID_ЗАПИС"
        TEXT id_author FK "ID_АВТОРА"
        TEXT id_book FK "ID_КНИГИ"
        TEXT reader "ІМЯ_ЧИТАЧА"
        DATE issued "ДАТА_ВИДАЧІ"
        DATE returned "ДАТА_ПОВЕРНЕННЯ"
    }
```

</details>

<details>
<summary><b>🎧 Обробка звуку — що зроблено</b></summary>
<br>

- [x] Святковий ремікс: обрізка до 30 с, копіювання фрагмента в кінець
- [x] 5 ефектів: Fade In · Amplify · Reverse · Delay · Fade Out

> [!NOTE]
> Аудіофайли не публікуються — це чужі записи. У папці лише скріни й опис.

</details>

<details>
<summary><b>🌐 HTML — що зроблено</b></summary>
<br>

- [x] Поняття про мову розмітки: відтворення слайда 23 — [`slide-23.html`](grade-10/03-html/2026-12-01-shchedryk-article/slide-23.html)
- [x] Власний проєкт: стаття [«Щедрик»](grade-10/03-html/2026-12-01-shchedryk-article/index.html) — семантичні теги HTML5, CSS Grid, адаптив під телефон, плеєр `<audio>`, підсвітка змісту на JavaScript

</details>

## 🗂️ Як влаштовано

```
grade-10/
└── 01-databases/
    └── 2026-11-23-select-queries/
        ├── README.md      ← завдання · інструменти · що зроблено · чого навчився
        ├── query41.sql
        └── screenshots/
```

Папки завдань починаються з дати — так вони йдуть по порядку й легко зіставляються з Classroom.

<!-- ===================== ENGLISH ===================== -->

<br>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f766e,100:7c3aed&height=3&section=header" width="100%" />
</div>

## 🇬🇧 About

School informatics coursework (grades 10–11, Ukrainian curriculum): databases, audio editing, web basics and more.
Each assignment lives in its own folder with a short write-up, source files and screenshots.
The commit history shows the work step by step — everything here is done by me.

**Stack:** SQL / SQLite (dat.A) · Audacity · HTML & CSS · VS Code · Git

**Conventions**

- `grade-XX/NN-topic/YYYY-MM-DD-task-name/` — one folder per assignment
- every task has its own `README.md`: task · tools · what was done · what I learned
- audio files are not published (third-party recordings) — screenshots and descriptions only

<!-- ===================== ПІДВАЛ ===================== -->
<div align="center">

<br>

Made by [**Daniil Vakar**](https://github.com/dvstudent2020-cell) · 🦈 Blacktip Games

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,50:2563eb,100:0f766e&height=120&section=footer" width="100%" alt="" />

</div>
