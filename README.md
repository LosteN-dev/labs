# 📚 Лабораторные работы

<div align="center">

**Практическое задание 9 · Git**

| | |
|:---|:---|
| **Студент** | [LosteN-dev](https://github.com/LosteN-dev) |
| **Группа** | ИКС-634 |
| **Задание** | Практическая работа №9 — Система контроля версий Git |

</div>

---

## 📋 Оглавление

- [Начальная настройка](#-начальная-настройка)
- [Оценка 3: Базовые операции](#-оценка-3-базовые-операции)
- [Оценка 4: Staging Area и Fast-Forward Merge](#-оценка-4-staging-area-и-fast-forward-merge)
- [Оценка 5: Разрешение Merge Conflicts](#-оценка-5-разрешение-merge-conflicts)
- [Итоги](#-итоги)

---

## ⚙️ Начальная настройка

- ✅ Создан репозиторий `labs` на GitHub
- ✅ Репозиторий клонирован на локальный компьютер
- ✅ Создана папка `lab9_git` для выполнения задания

---

## 🟢 Оценка 3: Базовые операции

### Последовательность действий

| № | Действие | Результат |
|---|----------|-----------|
| 1 | `git status` | Ветка `main`, чистое дерево |
| 2 | `git log` | Просмотр истории коммитов |
| 3 | Создание `sort.c` | Bubble sort → `git add` → `git commit` |
| 4 | Комментарии в `sort.c` | 2 коммита → `git push` |

### Работа с ветками

1. Создана ветка `mybranch` (`git branch mybranch`)
2. В `mybranch` создан `file1.txt` с именем **LosteN-dev**, закоммичен
3. В `main` создан `file2.txt` → ветки **разошлись** (видно развилку в `git log --graph`)
4. При переключении в `mybranch` файл `file2.txt` исчез (он существует только в `main`)
5. `git diff mybranch main` показал разницу файлов между ветками

<details>
<summary>📸 Скриншоты — Базовые операции и ветки (кликните, чтобы развернуть)</summary>

<table>
<tr>
<td><img src="https://github.com/user-attachments/assets/abc74a22-4b79-4110-95a1-d585a6a3b9a0" alt="screen-1" width="100%"></td>
<td><img src="https://github.com/user-attachments/assets/de0ca3c3-6356-4b91-8cef-8adb5ed6a8fe" alt="screen-2" width="100%"></td>
</tr>
<tr>
<td><img src="https://github.com/user-attachments/assets/990027c2-cc3c-43f2-8b09-2a618299b3c6" alt="screen-3" width="100%"></td>
<td><img src="https://github.com/user-attachments/assets/1f997fde-cf5e-4295-b8b7-2eec4f2d85ca" alt="screen-4" width="100%"></td>
</tr>
<tr>
<td><img src="https://github.com/user-attachments/assets/ee3eccad-7e5e-4575-b3a6-2a10011ec1b6" alt="screen-5" width="100%"></td>
<td><img src="https://github.com/user-attachments/assets/0a7d2e65-0d2c-4c35-9198-ded1ebb24921" alt="screen-6" width="100%"></td>
</tr>
<tr>
<td><img src="https://github.com/user-attachments/assets/38d3225e-ec8a-4c20-841e-198427d1011a" alt="screen-7" width="100%"></td>
<td><img src="https://github.com/user-attachments/assets/e8733358-29fe-4921-b431-99ff98b6b28c" alt="screen-8" width="100%"></td>
</tr>
<tr>
<td><img src="https://github.com/user-attachments/assets/7d4b992e-0ec0-43b7-89ae-55cb18624ff9" alt="screen-9" width="100%"></td>
<td><img src="https://github.com/user-attachments/assets/8ade107b-b220-4212-a200-df07fa4adbb5" alt="screen-10" width="100%"></td>
</tr>
<tr>
<td><img src="https://github.com/user-attachments/assets/9b028f59-2cc0-4102-8ce7-80a80c107ced" alt="screen-11" width="100%"></td>
<td><img src="https://github.com/user-attachments/assets/59ac8be4-bbb0-4881-8113-53aa6ad3e2f5" alt="screen-12" width="100%"></td>
</tr>
<tr>
<td><img src="https://github.com/user-attachments/assets/91307e19-1d9f-406c-a065-34f053ca3066" alt="screen-13" width="100%"></td>
<td><img src="https://github.com/user-attachments/assets/d0c731c4-e7d8-47e0-8c0a-05978c3c4c7a" alt="screen-14" width="100%"></td>
</tr>
</table>

</details>

---

## 🔵 Оценка 4: Staging Area и Fast-Forward Merge

### Часть 1: Область индексации (Staging Area)

> [!NOTE]
> Разбираем, как Git хранит изменения в «корзинке» (staging area) до момента коммита.

**1.** Модификация `sort.c` — добавлена функция `main()` с массивом `{4, 2, 0}` и вызовом `bubble_sort`.

**2.** `git diff` (до `git add`):
> Показывает разницу между файлом на диске и staging area. Видно добавление `#include <stdio.h>`, функции `main()` и массива.

<img src="https://github.com/user-attachments/assets/5bc504e4-552f-48d7-be38-c5c7229824b3" alt="git diff до add" width="600">

**3.** `git diff --staged` (до `git add`):
> **Пустой вывод!** Потому что в staging area ещё ничего нет — мы не делали `git add`.

<img src="https://github.com/user-attachments/assets/97eb4441-c881-471e-bd49-781dc67f12e5" alt="git diff --staged пустой" width="600">

**4.** После `git add sort.c`:

| Команда | Вывод |
|---------|-------|
| `git diff` | **пустой** (файл на диске = staging area) |
| `git diff --staged` | показывает все изменения (staging vs последний коммит) |

<img src="https://github.com/user-attachments/assets/468f0e09-609e-43f8-aa88-973d0f719f59" alt="после add diff" width="600">
<img src="https://github.com/user-attachments/assets/707e5570-71d1-4516-830d-f929eac845d0" alt="после add staged" width="600">

**5.** Изменение файла без индексации — удалено число `2` из массива (стало `{4, 0}`), но `git add` **не** выполнен.

**6.** Почему `sort.c` в `git status` **дважды?**

> [!IMPORTANT]
> Git показал файл в двух разделах:
> - 🟢 `Changes to be committed` — версия с `{4, 2, 0}` (из staging area)
> - 🔴 `Changes not staged for commit` — версия с `{4, 0}` (с диска)
>
> Это доказывает, что Git хранит staging area и рабочий файл **раздельно**!

<img src="https://github.com/user-attachments/assets/80a7b9ad-d297-41b7-8413-bcf9001cddc3" alt="git status дважды" width="600">

**7.** Отмена индексации (`git restore --staged sort.c`):
> Убрал файл из staging area. Теперь в `git status` он только один раз — 🔴 красный, в `Changes not staged`.

<img src="https://github.com/user-attachments/assets/4c77deb2-1462-47a1-8c73-0845ec39f224" alt="restore staged" width="600">

**8.** Коммит изменений (`git add` + `git commit -m "Add main function to sort.c"`):

<img src="https://github.com/user-attachments/assets/aa771aba-6c29-4e42-a3e3-ddc80bbb9c4f" alt="commit" width="600">

**9.** Магия `git restore`:

> [!TIP]
> Добавил `printf("hello git\n");` в `main()`, проверил через `cat`, затем выполнил `git restore sort.c`:
> - **До** restore: `cat` показывает `printf`
> - **После** restore: `printf` **исчез**, файл вернулся к состоянию последнего коммита
>
> `git restore` отменяет изменения в рабочем каталоге, возвращая файл к последнему коммиту.

<img src="https://github.com/user-attachments/assets/23ba2251-53e6-4f4a-9d17-33a3670baff5" alt="restore cat" width="600">
<img src="https://github.com/user-attachments/assets/8459d63b-7b4a-4346-a73d-0694812a5ec3" alt="restore result" width="600">

---

### Часть 2: Ветки и Fast-Forward Merge

| Шаг | Действие | Результат |
|-----|----------|-----------|
| 1–2 | В `main` создан `greeting.txt` со словом `hello` | 2 коммита |
| 3–5 | Создана ветка `feature/uppercase`, переключение | `On branch feature/uppercase` |
| 6–7 | Изменён `greeting.txt` → `HELLO`, коммит | — |
| 8 | `git branch` | `main` и `* feature/uppercase` |
| 9 | `git log --oneline --graph --all` | Развилка между ветками |
| 10–12 | Переключение в `main`, `cat`, `git diff` | `hello` vs `HELLO` |
| 13–14 | `git merge feature/uppercase` | ⚡ **Fast-Forward** — указатель сдвинут, merge-commit нет |
| 15 | `git branch -d feature/uppercase` | Ветка удалена |
| 16 | `git merge mybranch` | 🔀 Merge-commit (ветки давно разошлись) |
| 17 | `git log --oneline --graph --all` | Полная история: все ветки слились в `main` |
| 18–19 | `git push` | Изменения отправлены |

<details>
<summary>📸 Скриншоты — Staging Area и Merge (кликните, чтобы развернуть)</summary>

<table>
<tr>
<td><img src="https://github.com/user-attachments/assets/f62f1b2f-1922-4db5-b3ed-e11f4eaea565" alt="greeting" width="100%"></td>
<td><img src="https://github.com/user-attachments/assets/98e78ddf-1c63-4fec-afe2-97e39aaa4f58" alt="log graph" width="100%"></td>
</tr>
<tr>
<td><img src="https://github.com/user-attachments/assets/385e330f-fb60-4b69-b3f3-a0274e621cba" alt="diff" width="100%"></td>
<td><img src="https://github.com/user-attachments/assets/2cb740ec-eac0-4836-ae06-60f2a668e6b9" alt="diff2" width="100%"></td>
</tr>
<tr>
<td><img src="https://github.com/user-attachments/assets/45879ad9-c2cc-45f4-b244-8af282ad1f12" alt="ff merge" width="100%"></td>
<td><img src="https://github.com/user-attachments/assets/681c2df7-62d1-41bd-9c21-735288f6fc8b" alt="final log" width="100%"></td>
</tr>
</table>

</details>

---

## 🔴 Оценка 5: Разрешение Merge Conflicts

### Конфликт 1: `file.txt`

| Ветка | Содержимое |
|-------|-----------|
| `branch1` | `This is a relevant fact` |
| `main` | `This is an indispensable truth!` |

При `git merge branch1` возник конфликт — обе ветки изменили один файл.

> [!WARNING]
> Конфликт разрешён вручную: удалены маркеры `<<<<<<< ======= >>>>>>>`, тексты объединены в одну строку.

<details>
<summary>📸 Скриншоты — Конфликт 1 (кликните, чтобы развернуть)</summary>

<table>
<tr>
<td><img src="https://github.com/user-attachments/assets/8565aeaa-6ac6-4ffd-8013-8885daa7e5a1" alt="conflict1 files" width="100%"></td>
<td><img src="https://github.com/user-attachments/assets/4e6d907d-a689-4e6d-aef5-eb2c75c84778" alt="conflict1 error" width="100%"></td>
</tr>
<tr>
<td><img src="https://github.com/user-attachments/assets/15390bb2-5443-4a9a-8d7a-2079ec16ed5d" alt="conflict1 markers" width="100%"></td>
<td><img src="https://github.com/user-attachments/assets/bab6ac82-82bb-4c70-a891-ebd821576c3c" alt="conflict1 status" width="100%"></td>
</tr>
<tr>
<td><img src="https://github.com/user-attachments/assets/eb3f06aa-8c41-4097-b4f3-a943242383ef" alt="conflict1 resolve" width="100%"></td>
<td><img src="https://github.com/user-attachments/assets/d568e690-2caf-4531-8a12-7186392c4232" alt="conflict1 final" width="100%"></td>
</tr>
<tr>
<td colspan="2"><img src="https://github.com/user-attachments/assets/d4240306-7fb9-4861-babd-fa285949f9d7" alt="conflict1 commit" width="100%"></td>
</tr>
</table>

</details>

### Конфликт 2: `mergesort.py`

| Ветка | Версия |
|-------|--------|
| `main` (base) | заготовка из `base.py` |
| `Mergesort-Impl` | реализация из `righty.py` (переменная `fourth`) |
| `main` (final) | реализация из `lefty.py` (переменная `last`) |

При слиянии возник конфликт в функции `merge_sort4`.

> [!IMPORTANT]
> **Решение:** оставлена реализация с переменной `last` как более читаемая.
> После разрешения конфликта код проверен — сортировка работает корректно. ✅

<details>
<summary>📸 Скриншоты — Конфликт 2 (кликните, чтобы развернуть)</summary>

<table>
<tr>
<td><img src="https://github.com/user-attachments/assets/8a015afc-f9ca-4f64-80ed-cff8e4a09723" alt="conflict2" width="100%"></td>
<td><img src="https://github.com/user-attachments/assets/2c61fe3f-2105-46cf-913c-6824b5ef87e4" alt="conflict2 resolve" width="100%"></td>
</tr>
<tr>
<td colspan="2"><img src="https://github.com/user-attachments/assets/3a4afbf9-2dfa-441a-9448-eda02c31b7f2" alt="conflict2 test" width="100%"></td>
</tr>
</table>

</details>

---

## 🏁 Итоги

| Критерий | Статус |
|----------|:------:|
| Базовые операции (status, log, add, commit, push) | ✅ |
| Работа с ветками (create, switch, diff) | ✅ |
| Staging Area (diff, --staged, restore) | ✅ |
| Fast-Forward Merge | ✅ |
| Merge Conflict (file.txt) | ✅ |
| Merge Conflict (mergesort.py) | ✅ |
| Push на GitHub | ✅ |

---

<div align="center">

*Задание выполнено · Декабрь 2026*

</div>
