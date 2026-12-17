# labs
# Практическое задание 9. Git
**Студент:** LosteN-dev  
**Группа:** ИКС-634

## Начальная настройка
- Создан репозиторий `labs` на GitHub
- Репозиторий клонирован на локальный компьютер
- Создана папка `lab9_git` для выполнения задания

## Оценка 3: Базовые операции
1. `git status` показал ветку main, чистое дерево.
2. `git log` — история коммитов.
3. Создан sort.c с bubble sort, добавлен в stage, закоммичен.
4. Добавлены комментарии в sort.c, сделаны 2 коммита, запушено.

### Ветки
1. Создана ветка mybranch (git branch mybranch).
2. В mybranch создан file1.txt с именем LosteN-dev, закоммичен.
3. В main создан file2.txt — ветки разошлись (видно развилку в git log --graph).
4. При переключении в mybranch file2.txt исчез (он только в main).
5. git diff mybranch main показал разницу файлов между ветками.
   
<img width="1440" height="812" alt="screen-1" src="https://github.com/user-attachments/assets/abc74a22-4b79-4110-95a1-d585a6a3b9a0" />

<img width="728" height="183" alt="screen-2" src="https://github.com/user-attachments/assets/de0ca3c3-6356-4b91-8cef-8adb5ed6a8fe" />

<img width="437" height="175" alt="screen-3" src="https://github.com/user-attachments/assets/990027c2-cc3c-43f2-8b09-2a618299b3c6" />

<img width="562" height="98" alt="screen-4" src="https://github.com/user-attachments/assets/1f997fde-cf5e-4295-b8b7-2eec4f2d85ca" />

<img width="526" height="167" alt="screen-5" src="https://github.com/user-attachments/assets/ee3eccad-7e5e-4575-b3a6-2a10011ec1b6" />

<img width="393" height="189" alt="screen-6" src="https://github.com/user-attachments/assets/0a7d2e65-0d2c-4c35-9198-ded1ebb24921" />

<img width="573" height="262" alt="screen-7" src="https://github.com/user-attachments/assets/38d3225e-ec8a-4c20-841e-198427d1011a" />

<img width="502" height="308" alt="screen-8" src="https://github.com/user-attachments/assets/e8733358-29fe-4921-b431-99ff98b6b28c" />

<img width="441" height="83" alt="screen-9" src="https://github.com/user-attachments/assets/7d4b992e-0ec0-43b7-89ae-55cb18624ff9" />

<img width="410" height="84" alt="screen-10" src="https://github.com/user-attachments/assets/8ade107b-b220-4212-a200-df07fa4adbb5" />

<img width="538" height="236" alt="screen-11" src="https://github.com/user-attachments/assets/9b028f59-2cc0-4102-8ce7-80a80c107ced" />

<img width="621" height="277" alt="screen-12" src="https://github.com/user-attachments/assets/59ac8be4-bbb0-4881-8113-53aa6ad3e2f5" />

<img width="632" height="533" alt="screen-13" src="https://github.com/user-attachments/assets/91307e19-1d9f-406c-a065-34f053ca3066" />

<img width="354" height="492" alt="screen-14" src="https://github.com/user-attachments/assets/d0c731c4-e7d8-47e0-8c0a-05978c3c4c7a" />



## Оценка 4: Staging area и Fast-Forward merge

### Часть 1: Работа с областью индексации (Staging Area)

В этой части мы разбирались, как Git хранит изменения в "корзинке" (staging area) до момента коммита.

**1. Модификация sort.c** — добавил функцию `main()` с массивом `{4, 2, 0}` и вызовом bubble_sort.

**2. Команда `git diff`** (до `git add`):
> Показывает разницу между файлом на диске и staging area. Видно добавление `#include <stdio.h>`, функции `main()` и массива.
<img width="442" height="412" alt="Снимок экрана — 2026-12-17 в 17 54 50" src="https://github.com/user-attachments/assets/5bc504e4-552f-48d7-be38-c5c7229824b3" />

**3. Команда `git diff --staged`** (до `git add`):
> **Пустой вывод!** Потому что в staging area ещё ничего нет — мы не делали `git add`.
<img width="416" height="56" alt="Снимок экрана — 2026-12-17 в 17 55 14" src="https://github.com/user-attachments/assets/97eb4441-c881-471e-bd49-781dc67f12e5" />


**4. После `git add sort.c`:**
- `git diff` — **пустой** (файл на диске = staging area)
- `git diff --staged` — показывает все изменения (разница между staging и последним коммитом)
<img width="411" height="429" alt="Снимок экрана — 2026-12-17 в 17 56 08" src="https://github.com/user-attachments/assets/468f0e09-609e-43f8-aa88-973d0f719f59" />

<img width="522" height="840" alt="Снимок экрана — 2026-12-17 в 17 57 41" src="https://github.com/user-attachments/assets/707e5570-71d1-4516-830d-f929eac845d0" />



**5. Изменение файла без индексации** — удалил число `2` из массива (стало `{4, 0}`), но НЕ сделал `git add`.

**6. Почему `sort.c` в `git status` ДВАЖДЫ?**
> Git показал файл в двух разделах:
> - зеленый `Changes to be committed` — версия с `{4, 2, 0}` (из staging area)
> - красный `Changes not staged for commit` — версия с `{4, 0}` (с диска)
> 
> Это доказывает, что Git хранит staging area и рабочий файл **раздельно**!
<img width="522" height="214" alt="Снимок экрана — 2026-12-17 в 17 58 15" src="https://github.com/user-attachments/assets/80a7b9ad-d297-41b7-8413-bcf9001cddc3" />


**7. Отмена индексации** (`git restore --staged sort.c`):
> Убрал файл из staging area. Теперь в `git status` он только один раз — красный, в `Changes not staged`.
<img width="411" height="250" alt="Снимок экрана — 2026-12-17 в 17 58 35" src="https://github.com/user-attachments/assets/4c77deb2-1462-47a1-8c73-0845ec39f224" />


**8. Коммит изменений** (`git add` + `git commit -m "Add main function to sort.c"`):
<img width="552" height="900" alt="Снимок экрана — 2026-12-17 в 18 00 24" src="https://github.com/user-attachments/assets/aa771aba-6c29-4e42-a3e3-ddc80bbb9c4f" />


**9. Магия `git restore`** — добавил `printf("hello git\n");` в main(), проверил через `cat`, затем выполнил `git restore sort.c`:
- До restore: `cat` показывает `printf`
- После restore: `printf` **исчез**, файл вернулся к состоянию последнего коммита
> `git restore` отменяет изменения в рабочем каталоге, возвращая файл к последнему коммиту.
<img width="360" height="48" alt="Снимок экрана — 2026-12-17 в 18 03 46" src="https://github.com/user-attachments/assets/23ba2251-53e6-4f4a-9d17-33a3670baff5" />

<img width="531" height="399" alt="Снимок экрана — 2026-12-17 в 18 04 55" src="https://github.com/user-attachments/assets/8459d63b-7b4a-4346-a73d-0694812a5ec3" />




---

### Часть 2: Ветки и Fast-Forward merge

**Шаг 1-2.** В main создал `greeting.txt`, добавил слово `hello` (два коммита).

<img width="477" height="163" alt="Снимок экрана — 2026-12-17 в 18 06 06" src="https://github.com/user-attachments/assets/f62f1b2f-1922-4db5-b3ed-e11f4eaea565" />


**Шаг 3-5.** Создал ветку `feature/uppercase`, переключился на неё. `git status` показал `On branch feature/uppercase`.


**Шаг 6-7.** Изменил `greeting.txt` на `HELLO`, закоммитил.

**Шаг 8.** `git branch` показал две ветки: `main` и `* feature/uppercase`.


**Шаг 9.** `git log --oneline --graph --all` показал развилку между main и feature/uppercase.
<img width="360" height="48" alt="Снимок экрана — 2026-12-17 в 18 03 46" src="https://github.com/user-attachments/assets/98e78ddf-1c63-4fec-afe2-97e39aaa4f58" />



**Шаг 10-12.** Переключился в main. `cat greeting.txt` показал `hello`. `git diff feature/uppercase` показал разницу между `hello` и `HELLO`.
<img width="531" height="399" alt="Снимок экрана — 2026-12-17 в 18 04 55" src="https://github.com/user-attachments/assets/385e330f-fb60-4b69-b3f3-a0274e621cba" />

<img width="424" height="281" alt="Снимок экрана — 2026-12-17 в 18 05 37" src="https://github.com/user-attachments/assets/2cb740ec-eac0-4836-ae06-60f2a668e6b9" />


**Шаг 13-14.** Выполнил `git merge feature/uppercase`. Произошёл **Fast-Forward merge** — Git просто передвинул указатель main вперёд, merge-commit не создавался. `cat greeting.txt` теперь показывает `HELLO`.
<img width="477" height="163" alt="Снимок экрана — 2026-12-17 в 18 06 06" src="https://github.com/user-attachments/assets/45879ad9-c2cc-45f4-b244-8af282ad1f12" />


**Шаг 15.** Удалил ветку: `git branch -d feature/uppercase`.

**Шаг 16.** Сливал mybranch в main: `git merge mybranch`. Создан merge-commit, так как ветки давно разошлись.

**Шаг 17.** `git log --oneline --graph --all` показывает полную историю: все ветки слились в main.
<img width="557" height="286" alt="Снимок экрана — 2026-12-17 в 18 15 36" src="https://github.com/user-attachments/assets/681c2df7-62d1-41bd-9c21-735288f6fc8b" />


**Шаг 18-19.** Запушил изменения: `git push`.


## Оценка 5: Разрешение Merge Conflicts

### Конфликт 1: file.txt
В ветке branch1 создан файл file.txt с текстом "This is a relevant fact".


В main создан тот же файл с текстом "This is an indispensable truth!".
<img width="410" height="104" alt="Снимок экрана — 2026-12-17 в 18 26 12" src="https://github.com/user-attachments/assets/8565aeaa-6ac6-4ffd-8013-8885daa7e5a1" />


При git merge branch1 возник конфликт, так как обе ветки изменили один файл.
<img width="574" height="287" alt="Снимок экрана — 2026-12-17 в 18 31 08" src="https://github.com/user-attachments/assets/4e6d907d-a689-4e6d-aef5-eb2c75c84778" />

<img width="500" height="408" alt="Снимок экрана — 2026-12-17 в 18 32 38" src="https://github.com/user-attachments/assets/15390bb2-5443-4a9a-8d7a-2079ec16ed5d" />

<img width="451" height="103" alt="Снимок экрана — 2026-12-17 в 19 19 25" src="https://github.com/user-attachments/assets/bab6ac82-82bb-4c70-a891-ebd821576c3c" />



<img width="610" height="189" alt="Снимок экрана — 2026-12-17 в 19 21 14" src="https://github.com/user-attachments/assets/eb3f06aa-8c41-4097-b4f3-a943242383ef" />




Конфликт разрешён вручную: удалены маркеры <<<<<<< ======= >>>>>>>,
тексты объединены в одну строку.
<img width="525" height="229" alt="Снимок экрана — 2026-12-17 в 19 21 49" src="https://github.com/user-attachments/assets/d568e690-2caf-4531-8a12-7186392c4232" />


<img width="405" height="463" alt="Снимок экрана — 2026-12-17 в 19 22 32" src="https://github.com/user-attachments/assets/d4240306-7fb9-4861-babd-fa285949f9d7" />


### Конфликт 2: mergesort.py
В main создан mergesort.py с кодом base.py (заготовка).
В ветке Mergesort-Impl файл заменён на реализацию из righty.py
(переменная fourth).
В main файл заменён на реализацию из lefty.py (переменная last).
При слиянии возник конфликт в функции merge_sort4.
<img width="559" height="445" alt="Снимок экрана — 2026-12-17 в 19 25 47" src="https://github.com/user-attachments/assets/8a015afc-f9ca-4f64-80ed-cff8e4a09723" />

Решение: оставлена реализация с переменной last как более читаемая.


После разрешения конфликта код проверен — сортировка работает корректно.
<img width="538" height="293" alt="Снимок экрана — 2026-12-17 в 19 26 11" src="https://github.com/user-attachments/assets/2c61fe3f-2105-46cf-913c-6824b5ef87e4" />


<img width="854" height="71" alt="Снимок экрана — 2026-12-17 в 19 26 34" src="https://github.com/user-attachments/assets/3a4afbf9-2dfa-441a-9448-eda02c31b7f2" />

