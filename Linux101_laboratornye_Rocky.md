# Linux101. Лабораторные работы для Rocky Linux 8-10

Основа: программа курса Linux101 для Rocky Linux 8-10.

Формат: лабораторные работы без расчасовки. Работы идут в том же порядке, что и основные модули руководства преподавателя: Linux-сессия, Bash, справка, файловое дерево, файлы, текстовые потоки, vim, пользователи, права, файловые системы, процессы, пакеты и сборная диагностика. GNOME вынесен в дополнительную лабораторную работу. Основная рабочая зона: `/tmp/linux101-labs`.

**Общие условия**

- **Стенд:** Rocky Linux 8, 9 или 10.
- **Пользователь:** обычный пользователь с доступом к `sudo`, обычно через группу `wheel`.
- **Рискованные действия:** только в `/tmp`, `/srv/linux101-*`, `/mnt/linux101-*` и на loop-образах.
- **Проверка результата:** после каждого изменения выполняется команда чтения состояния.

```bash
# Создать общую рабочую зону для лабораторных
mkdir -p /tmp/linux101-labs

# Перейти в рабочую зону
cd /tmp/linux101-labs

# Вывести систему и пользователя
cat /etc/rocky-release        # Релиз Rocky Linux
id                            # UID, GID и группы текущего пользователя
getenforce                    # Режим SELinux
```

**Ключи команд**

Пояснения ключей даются один раз; дальше тот же ключ читается так же, если команда не указана отдельно.

- `mkdir -p` - создать родительские каталоги и не считать ошибкой, если каталог уже есть.
- `ls -l`, `-a`, `-A`, `-d`, `-h`, `-i`, `-Z` - подробный вывод, все имена, почти все имена без `.` и `..`, сам каталог вместо содержимого, человекочитаемые размеры, inode, SELinux-контекст.
- `man -w`, `-k`, `-f`, `-a` - путь к странице, поиск по базе whatis, точное краткое описание, все совпадения.
- `find -type`, `-name`, `-maxdepth`, `-empty`, `-mtime`, `-mmin`, `-exec` - тип объекта, имя, глубина обхода, пустые файлы, время изменения в днях или минутах, действие над найденными объектами.
- `grep -n`, `-E`, `-v`, `-A` - номера строк, extended regexp, инвертировать совпадение, вывести строки после совпадения.
- `sed -i.bak`, `-n`; `diff -u`; `vim -R` - изменить файл на месте с backup, не печатать строки автоматически, unified diff, открыть read-only.
- `tar -c`, `-x`, `-t`, `-z`, `-f`, `-C` - создать, извлечь, показать список, gzip, имя архива, перейти в каталог перед операцией.
- `useradd -m`, `-s`, `-c`, `-G`; `usermod -aG`; `userdel -r` - создать home, задать shell, комментарий, дополнительные группы; добавить группу без удаления старых; удалить пользователя вместе с home.
- `sudo -u`; `passwd -S`; `chage -l` - выполнить команду от имени пользователя, вывести status пароля, вывести параметры срока действия учетной записи.
- `mkfs.ext4 -F`, `mount -o loop`, `mount -a`; `df -hT`, `df -ih`; `du -sh` - принудительно создать ФС на файле-образе, смонтировать через loop, проверить все записи `/etc/fstab`; человекочитаемый вывод с типом ФС, inode, суммарный размер.
- `ps -p`, `-o`; `kill -l`; `nice -n`; `renice -p` - выбрать PID, задать колонки, список сигналов, nice value, PID процесса.
- `rpm -q`, `-qi`, `-ql`, `-qd`, `-qc`, `-qf`, `-V`; `dnf -y` - запрос, информация, файлы, документация, конфиги, владелец файла, проверка пакета; автоматическое yes.
- `test -e`, `-w`; `rm -rf` - проверить существование или доступ на запись; рекурсивно удалить без вопросов, только для cleanup учебных каталогов.

## Лабораторная работа 1. Первое знакомство с Linux-сессией

**Теория:** Linux-сессия всегда выполняется в контексте конкретного пользователя, группы, shell и текущего каталога. Команды возвращают код завершения: `0` означает успешное выполнение, ненулевое значение указывает на ошибку, а `sudo` запускает отдельную команду с повышенными правами без смены всей пользовательской сессии.

**Цель:** вывести контекст текущей Linux-сессии.

**Задания**

1. Определить пользователя, группы, shell и текущий каталог.
2. Проверить запуск команды от обычного пользователя и через `sudo`.
3. Получить код возврата успешной и ошибочной команды.
4. Посмотреть базовую информацию о системе и активной сессии.
5. Проверить, что смена каталога действует только в текущей shell.

```bash
# Перейти в рабочую зону
cd /tmp/linux101-labs

# Вывести текущий каталог
pwd

# Вывести текущего пользователя и группы
whoami
id

# Вывести текущую shell и PATH
echo "$SHELL"
echo "$PATH"

# Вывести имя хоста, ядро и текущее время
hostnamectl
uname -r
date

# Проверить терминал и активных пользователей
tty
who

# Вывести группы текущего пользователя двумя способами
groups
id -nG

# Посмотреть несколько переменных окружения
printenv USER HOME LANG

# Перейти в корень дерева и вернуться назад
cd /
pwd
cd -
pwd

# Проверить выполнение одной команды с правами root
sudo whoami                   # Ожидается root
sudo id                       # UID 0 и группы root

# Успешная команда возвращает 0
ls /tmp
echo "$?"                     # Ожидается 0

# Ошибочная команда возвращает ненулевой код
ls /no-such-directory
echo "$?"                     # Ожидается не 0

# Команды true и false удобны для проверки кодов возврата
true
echo "$?"                     # Ожидается 0
false
echo "$?"                     # Ожидается 1
```

**Контроль:** видно имя пользователя, группы, shell, текущий каталог и разные коды возврата.

## Лабораторная работа 2. Bash: переменные, кавычки, globbing и потоки

**Теория:** Bash обрабатывает строку до запуска программы: раскрывает переменные, применяет кавычки, разворачивает glob-шаблоны имен файлов и настраивает потоки ввода-вывода. Globbing выполняется самой shell, поэтому команда получает уже готовый список путей. Разделение stdout и stderr позволяет отдельно сохранять обычный результат команды и диагностические сообщения.

**Цель:** проверить базовую механику Bash без скриптов: переменные, кавычки, globbing, stdout/stderr и pipeline.

**Задания**

1. Проверить тип команды и историю shell.
2. Создать переменную и сравнить двойные, одинарные и отсутствующие кавычки.
3. Разобрать glob-шаблоны `*`, `?`, `[abc]` и скрытые файлы.
4. Проверить поведение шаблона без совпадений.
5. Сравнить globbing в выводе `echo`, `ls` и цикле `for`.
6. Разделить stdout и stderr.
7. Собрать простой pipeline и проверить ввод из файла.

```bash
# Перейти в рабочую зону
cd /tmp/linux101-labs

# Проверить, чем является команда: builtin, alias или внешний файл
type cd                       # cd является builtin shell
command -v ls                 # ls обычно находится в /usr/bin/ls

# Посмотреть последние команды текущей shell
history | tail -5

# Создать переменную shell
COURSE="Linux 101"

# Двойные кавычки раскрывают переменную
echo "Курс: $COURSE"

# Одинарные кавычки выводят текст буквально
echo 'Курс: $COURSE'

# Подготовить файл с пробелом в имени
FILE_NAME="report final.txt"
echo "demo" > "$FILE_NAME"

# Без кавычек значение переменной разбивается на два аргумента
cat $FILE_NAME

# В двойных кавычках значение остается одним аргументом
cat "$FILE_NAME"

# В одинарных кавычках переменная не раскрывается
cat '$FILE_NAME'

# Подготовить файлы для glob-шаблонов
mkdir -p glob-demo
touch glob-demo/a.txt glob-demo/b.txt glob-demo/c.log
touch glob-demo/data-01.csv glob-demo/data-02.csv glob-demo/data-aa.csv
touch glob-demo/.hidden

# * выбирает любую последовательность символов, но не скрытые имена
ls glob-demo/*.txt
ls glob-demo/*

# ? соответствует ровно одному символу
ls glob-demo/?.*
ls glob-demo/data-0?.csv

# [12] соответствует одному символу из списка
ls glob-demo/data-0[12].csv

# Добавить файлы для диапазонов и отрицания
touch glob-demo/data-10.csv glob-demo/data-A.csv

# Диапазон [0-9] выбирает одну цифру
ls glob-demo/data-[0-9][0-9].csv

# [!0-9] выбирает один символ, который не является цифрой
ls glob-demo/data-[!0-9].csv

# Скрытые файлы проверяются отдельно
ls -A glob-demo

# echo показывает, во что shell раскрыла шаблон
echo glob-demo/*.txt
echo glob-demo/data-0?.csv

# Цикл получает уже раскрытый shell список файлов
for file in glob-demo/*.csv; do
  echo "CSV file: $file"
done

# Globbing по вложенному каталогу
mkdir -p glob-demo/nested
touch glob-demo/nested/inside.txt
ls glob-demo/*/*.txt

# Если совпадений нет, шаблон может попасть в команду как обычный текст
ls glob-demo/*.conf

# nullglob меняет поведение только в этой subshell
( shopt -s nullglob; echo glob-demo/*.conf )

# Перед опасной командой сначала проверяется список совпадений
ls glob-demo/*.log
rm glob-demo/*.log

# Разделить stdout и stderr
ls /tmp /no-such-directory > stdout.txt 2> stderr.txt

# Прочитать оба файла
cat stdout.txt                 # Обычный вывод
cat stderr.txt                 # Ошибка

# Добавить вывод в существующий файл
ls glob-demo >> stdout.txt
cat stdout.txt

# Подготовить файл для stdin
cat > stdin-demo.txt <<'EOF'
alpha
beta
gamma
EOF

# Передать файл на stdin команды
wc -l < stdin-demo.txt

# Собрать простой pipeline
find /tmp/linux101-labs -type f | wc -l
```

**Контроль:** переменная раскрывается только в двойных кавычках, glob-шаблоны раскрываются shell до запуска команды, `stdout.txt` и `stderr.txt` содержат разные потоки.

## Лабораторная работа 3. Справочная система Linux

**Теория:** В Rocky Linux основная техническая справка хранится локально: `--help` дает краткий синтаксис, `help` описывает встроенные команды Bash, `man` описывает команды, системные вызовы и форматы файлов, `apropos` ищет страницы по краткому описанию, `whatis` показывает краткое описание точного имени, а каталог `/usr/share/doc` содержит документацию пакетов. Номер секции `man` важен, потому что одно имя может относиться и к команде, и к конфигурационному файлу.

**Цель:** найти синтаксис команды, разные секции man, связанные страницы и документацию пакета через локальную справку.

**Задания**

1. Отличить builtin Bash от внешней команды.
2. Получить краткую справку через `help` и `--help`.
3. Открыть `man` и проверить путь к man-странице.
4. Проверить разные секции man.
5. Найти страницы через `apropos` и `man -k`.
6. Различить совпадающие имена через `whatis` и `man -f`.
7. Найти разделы `SYNOPSIS`, `FILES`, `SEE ALSO`.
8. Посмотреть, где физически лежат man-страницы.
9. Проверить `info`, `/usr/share/doc` и документацию пакета, если они доступны.

```bash
# Перейти в рабочую зону
cd /tmp/linux101-labs

# Определить тип команды: builtin или внешний файл
type cd
type ls

# Справка по builtin-команде Bash
help cd

# Краткая справка внешней команды
ls --help | head -30

# Найти путь к man-странице ls
man -w ls

# Найти путь к man-странице самой команды man
man -w man

# Открыть man-страницу пользовательской команды
man ls

# Открыть документацию по самой справочной системе
man man

# На свежем стенде сначала обновить индекс, чтобы работали apropos и whatis
sudo mandb

# Найти страницы по слову в кратком описании
apropos passwd | head
man -k password | head

# Найти пользовательские команды, связанные с каталогами
apropos -s 1 directory | head

# Найти справку по glob-шаблонам
apropos glob | head
man 7 glob

# Показать краткое описание точного имени
whatis passwd
man -f passwd

# Показать все найденные man-страницы с именем passwd без открытия
man -wa passwd

# Открыть разные секции passwd
man 1 passwd                  # Команда passwd
man 5 passwd                  # Формат файла passwd

# Открыть страницу формата fstab
man 5 fstab

# Вытащить SYNOPSIS из man-страницы
man find | col -b | grep -A8 '^SYNOPSIS'

# Найти блок OPTIONS в man-странице ls
man ls | col -b | grep -A12 '^OPTIONS'

# Найти FILES и SEE ALSO в passwd(5)
man 5 passwd | col -b | grep -A12 '^FILES'
man 5 passwd | col -b | grep -A8 '^SEE ALSO'

# Посмотреть каталоги с установленными man-страницами
ls /usr/share/man
ls /usr/share/man/man1 | head
ls /usr/share/man/man5 | head

# Открыть info-документацию, если info установлен
if command -v info >/dev/null; then info coreutils; fi

# Найти документацию bash, если пакет документации установлен
ls /usr/share/doc/bash* 2>/dev/null

# Узнать, какому пакету принадлежит команда man
rpm -qf "$(command -v man)"

# Посмотреть документацию пакета через RPM-базу
rpm -qd bash | head
```

**Контроль:** понятно, чем отличаются `help`, `--help`, `man`, `apropos`, `whatis`, `info` и `/usr/share/doc`; видно различие между `passwd(1)` и `passwd(5)`.

## Лабораторная работа 4. Дерево каталогов и логическая структура файловой системы

**Теория:** Linux представляет файлы, каталоги, устройства и псевдофайловые системы в виде единого дерева, начинающегося с `/`. Реальные разделы, сетевые ресурсы и специальные файловые системы подключаются к этому дереву через точки монтирования, поэтому путь к файлу не всегда показывает, на каком устройстве он физически расположен.

**Цель:** определить назначение основных каталогов и точки монтирования.

**Задания**

1. Посмотреть каталоги первого уровня.
2. Проверить монтирования.
3. Сравнить устройства и файловые системы.
4. Проверить назначение нескольких стандартных каталогов.
5. Найти файлы через `find` по имени, типу и времени изменения.

```bash
# Вывести каталоги первого уровня
ls -l /

# Посмотреть права и владельцев стандартных каталогов
ls -ld / /etc /home /tmp /usr /var

# Проверить, какие каталоги являются symbolic link
ls -ld /bin /sbin /lib /lib64 2>/dev/null

# Вывести текущие монтирования
findmnt | head

# Посмотреть монтирование корня и временного каталога
findmnt /
findmnt -T /tmp

# Вывести блочные устройства и файловые системы
lsblk -f

# Вывести использование файловых систем
df -hT

# Посмотреть типы обычной и виртуальных файловых систем
stat -f /
stat -f /proc
stat -f /sys

# Создать файлы для поиска
mkdir -p /tmp/linux101-labs/find-demo
touch /tmp/linux101-labs/find-demo/app.log
touch /tmp/linux101-labs/find-demo/readme.txt
touch /tmp/linux101-labs/find-demo/empty.conf
mkdir -p /tmp/linux101-labs/find-demo/archive

# Найти log-файлы в рабочей зоне
find /tmp/linux101-labs -type f -name '*.log'

# Найти только каталоги первого уровня внутри рабочей зоны
find /tmp/linux101-labs -maxdepth 1 -type d

# Найти пустые файлы
find /tmp/linux101-labs/find-demo -type f -empty

# Найти файлы, измененные за последние сутки
find /tmp/linux101-labs/find-demo -type f -mtime -1

# Для найденных файлов вывести подробный список через безопасный -exec
find /tmp/linux101-labs/find-demo -type f -exec ls -l {} \;
```

**Контроль:** видно, что `/` является единым деревом, а mount points подключают разные файловые системы.

## Лабораторная работа 5. Файлы, каталоги, ссылки и архивы

**Теория:** Файл в Linux описывается inode, а имя файла является ссылкой на этот inode внутри каталога. Hard link добавляет еще одно имя к тому же inode, symbolic link хранит путь к другому объекту, а tar-архив сохраняет набор файлов и метаданных в одном переносимом файле.

**Цель:** проверить базовые операции с объектами файловой системы.

**Задания**

1. Создать файл и каталог.
2. Скопировать, переименовать и удалить файл.
3. Создать hard link и symbolic link.
4. Сравнить inode, размер, тип файла и цель symbolic link.
5. Создать, проверить и распаковать tar-архив.

```bash
# Подготовить каталог
mkdir -p /tmp/linux101-labs/files
cd /tmp/linux101-labs/files

# Создать файл
echo "Linux101" > original.txt
echo "second line" >> original.txt

# Прочитать файл и посмотреть его тип
cat original.txt
file original.txt

# Скопировать файл
cp original.txt copy.txt

# Переименовать копию
mv copy.txt renamed.txt

# Создать вложенный каталог и скопировать туда файл
mkdir -p nested
cp original.txt nested/from-original.txt
ls -l nested

# Создать hard link
ln original.txt hardlink.txt

# Создать symbolic link
ln -s original.txt symlink.txt

# Сравнить inode и ссылки
ls -li
stat original.txt hardlink.txt symlink.txt

# Посмотреть, куда указывает symbolic link
readlink symlink.txt

# Проверить, что hard link читает то же содержимое
cat hardlink.txt

# Создать архив
tar -czf files.tar.gz original.txt hardlink.txt symlink.txt nested

# Посмотреть содержимое архива без распаковки
tar -tzf files.tar.gz

# Распаковать архив в отдельный каталог
mkdir -p restored
tar -xzf files.tar.gz -C restored
find restored -maxdepth 2 -type f -exec ls -li {} \;

# Удалить временный файл
rm renamed.txt

# Проверить, что остальные объекты остались
ls -la
```

**Контроль:** у `original.txt` и `hardlink.txt` одинаковый inode, а `symlink.txt` содержит путь.

## Лабораторная работа 6. Текстовые файлы и потоковая обработка

**Теория:** Большая часть администрирования Linux сводится к обработке текстовых файлов и потоков: журналы, конфигурации и вывод команд можно фильтровать, сортировать, считать и изменять стандартными утилитами. Pipeline передает stdout одной команды на stdin следующей, позволяя собирать сложную обработку из простых программ.

**Цель:** отфильтровать и посчитать строки в простом логе.

**Задания**

1. Создать временный лог.
2. Найти ошибки через `grep`.
3. Посчитать уровни сообщений.
4. Посмотреть начало, конец и нумерацию строк.
5. Выполнить простую замену через `sed`.
6. Сохранить результат pipeline через `tee`.

```bash
# Создать временный лог
cat > /tmp/linux101-labs/app.log <<'EOF'
INFO service started
WARN disk almost full
ERROR failed login user=student
INFO service stopped
ERROR failed login user=root
EOF

# Найти строки ERROR
grep 'ERROR' /tmp/linux101-labs/app.log

# Найти строки ERROR с номерами
grep -n 'ERROR' /tmp/linux101-labs/app.log

# Найти WARN или ERROR
grep -E 'WARN|ERROR' /tmp/linux101-labs/app.log

# Вывести все строки, кроме INFO
grep -v '^INFO' /tmp/linux101-labs/app.log

# Посмотреть начало, конец и число строк
head -2 /tmp/linux101-labs/app.log
tail -2 /tmp/linux101-labs/app.log
wc -l /tmp/linux101-labs/app.log

# Пронумеровать строки
nl -ba /tmp/linux101-labs/app.log

# Посчитать уровни сообщений
awk '{print $1}' /tmp/linux101-labs/app.log | sort | uniq -c

# Вывести только строки ERROR через awk
awk '$1 == "ERROR" {print}' /tmp/linux101-labs/app.log

# Сохранить уровни сообщений в отдельный файл и одновременно вывести на экран
awk '{print $1}' /tmp/linux101-labs/app.log | sort | uniq -c | tee /tmp/linux101-labs/levels.txt

# Создать копию для безопасного изменения
cp /tmp/linux101-labs/app.log /tmp/linux101-labs/app-copy.log

# Заменить failed на FAILED в копии
sed -i.bak 's/failed/FAILED/g' /tmp/linux101-labs/app-copy.log

# Вывести только первые три строки через sed
sed -n '1,3p' /tmp/linux101-labs/app-copy.log

# Сравнить измененный файл с backup
diff -u /tmp/linux101-labs/app-copy.log.bak /tmp/linux101-labs/app-copy.log
```

**Контроль:** `grep`, `awk`, `sort`, `uniq`, `sed` работают как отдельные шаги pipeline.

## Лабораторная работа 7. Редактирование конфигураций в vim

**Теория:** `vim` работает в режимах: normal mode используется для команд навигации и сохранения, insert mode нужен для ввода текста, command-line mode запускает команды после `:`. Такой режимный подход позволяет быстро редактировать конфигурационные файлы даже в минимальной серверной системе без графического интерфейса.

**Цель:** выполнить безопасное чтение и простую правку файла в vim.

**Задания**

1. Открыть системный файл только для чтения.
2. Найти строку.
3. Создать временный файл и сохранить изменение.
4. Выполнить простую замену и добавить строку.
5. Проверить результат вне vim и сравнить с копией.

```bash
# Открыть passwd только для чтения
vim -R /etc/passwd

# Внутри vim выполнить:
# /root        # Найти строку root
# :set number  # Включить номера строк
# :q           # Выйти без изменения

# Создать временный файл
echo "option=old" > /tmp/linux101-labs/vim.conf
echo "enabled=yes" >> /tmp/linux101-labs/vim.conf
echo "SELINUX=enforcing" >> /tmp/linux101-labs/vim.conf

# Сделать копию перед правкой
cp /tmp/linux101-labs/vim.conf /tmp/linux101-labs/vim.conf.before

# Открыть файл для редактирования
vim /tmp/linux101-labs/vim.conf

# Внутри vim выполнить:
# gg            # Перейти к первой строке
# /option       # Найти строку option
# cw            # Заменить слово под курсором
# setting       # Ввести новое имя параметра
# Esc           # Вернуться в normal mode
# G             # Перейти в конец файла
# o             # Открыть новую строку ниже
# timeout=30    # Добавить строку
# Esc           # Вернуться в normal mode
# :%s/SELINUX=enforcing/SELINUX=disabled/g  # Заменить значение во всем файле
# :set number   # Включить номера строк
# :wq           # Сохранить и выйти

# Проверить результат
cat /tmp/linux101-labs/vim.conf
diff -u /tmp/linux101-labs/vim.conf.before /tmp/linux101-labs/vim.conf
```

**Контроль:** файл `vim.conf` изменен только в рабочей зоне, а `diff` показывает внесенные строки.

## Лабораторная работа 8. Пользователи и группы

**Теория:** Учетные записи в Linux связывают имя пользователя с UID, основной группой, дополнительными группами, домашним каталогом и shell. Команды `useradd`, `groupadd`, `usermod` изменяют локальную базу учетных записей, а `getent` показывает результат через NSS, то есть так, как его видят системные службы.

**Цель:** создать временного пользователя и проверить учетные данные через NSS.

**Задания**

1. Создать временную группу и пользователя.
2. Проверить записи через `getent` и `id`.
3. Добавить пользователя в дополнительную группу.
4. Проверить состояние пароля и параметры срока действия.
5. Выполнить простую команду от имени временного пользователя.
6. Удалить временного пользователя.

```bash
# Создать временную группу
sudo groupadd linux101lab

# Проверить запись группы
getent group linux101lab

# Создать временного пользователя с home directory и bash
sudo useradd -m -s /bin/bash -c "Linux101 lab user" -G linux101lab labuser

# Задать пароль интерактивно, если нужна проверка входа
sudo passwd labuser

# Проверить запись пользователя через NSS
getent passwd labuser
sudo getent shadow labuser | cut -d: -f1,2

# Проверить группы пользователя
id labuser
groups labuser

# Проверить домашний каталог
sudo ls -ld /home/labuser

# Добавить пользователя в административную группу wheel
sudo usermod -aG wheel labuser

# Проверить итоговые группы
id labuser
getent group wheel

# Проверить состояние пароля и срок действия
sudo passwd -S labuser
sudo chage -l labuser

# Выполнить простую команду от имени пользователя
sudo -u labuser whoami
sudo -u labuser bash -c 'echo "hello from labuser" > /home/labuser/lab-file.txt'
sudo ls -l /home/labuser

# Удалить временного пользователя вместе с home directory
sudo userdel -r labuser

# Удалить временную группу
sudo groupdel linux101lab
```

**Контроль:** `getent passwd labuser` после удаления не возвращает запись.

## Лабораторная работа 9. Права доступа и SELinux-контексты

**Теория:** Доступ к файлу определяется не только правами самого файла, но и правами всех каталогов в пути к нему. В Rocky Linux обычно дополнительно работает SELinux: для успешного доступа операцию должны разрешить и Unix-права, и политика SELinux, поэтому при диагностике `Permission denied` отдельно проверяются режим SELinux, контексты объектов и AVC-события.

**Цель:** проверить Unix-права, владельца, группу и SELinux-контекст.

**Задания**

1. Создать файл и каталог.
2. Изменить права через `chmod`.
3. Проверить владельца, группу и `umask`.
4. Посмотреть special bits.
5. Проверить права каждого каталога в пути.
6. Посмотреть SELinux-контекст.

```bash
# Подготовить каталог
mkdir -p /tmp/linux101-labs/perm
echo "secret" > /tmp/linux101-labs/perm/secret.txt

# Вывести права и владельца
ls -l /tmp/linux101-labs/perm/secret.txt
stat /tmp/linux101-labs/perm/secret.txt

# Ограничить доступ к файлу
chmod 600 /tmp/linux101-labs/perm/secret.txt

# Проверить права
ls -l /tmp/linux101-labs/perm/secret.txt

# Поменять права символическим способом
chmod u=rw,g=r,o= /tmp/linux101-labs/perm/secret.txt
ls -l /tmp/linux101-labs/perm/secret.txt

# Вернуть строгий режим числом
chmod 600 /tmp/linux101-labs/perm/secret.txt
ls -l /tmp/linux101-labs/perm/secret.txt

# Изменить владельца и группу на текущего пользователя и его primary group
sudo chown "$USER:$(id -gn)" /tmp/linux101-labs/perm/secret.txt
ls -l /tmp/linux101-labs/perm/secret.txt

# Проверить текущую umask
umask

# Создать файл и каталог со строгой временной umask
( umask 027; touch /tmp/linux101-labs/perm/umask-file; mkdir /tmp/linux101-labs/perm/umask-dir )
ls -ld /tmp/linux101-labs/perm/umask-file /tmp/linux101-labs/perm/umask-dir

# Создать каталог со sticky bit
mkdir -p /tmp/linux101-labs/perm/sticky
chmod 1777 /tmp/linux101-labs/perm/sticky
ls -ld /tmp/linux101-labs/perm/sticky

# Создать каталог с наследованием группы
mkdir -p /tmp/linux101-labs/perm/setgid
chgrp "$(id -gn)" /tmp/linux101-labs/perm/setgid
chmod 2775 /tmp/linux101-labs/perm/setgid
touch /tmp/linux101-labs/perm/setgid/group-file.txt
ls -ld /tmp/linux101-labs/perm/setgid
ls -l /tmp/linux101-labs/perm/setgid/group-file.txt

# Проверить влияние execute bit на каталог
mkdir -p /tmp/linux101-labs/perm/path-test
echo "path check" > /tmp/linux101-labs/perm/path-test/file.txt
chmod 700 /tmp/linux101-labs/perm/path-test
namei -l /tmp/linux101-labs/perm/path-test/file.txt
chmod 755 /tmp/linux101-labs/perm/path-test

# Проверить права каждого компонента пути
namei -l /tmp/linux101-labs/perm/secret.txt

# Вывести режим SELinux
getenforce

# Вывести SELinux-контекст
ls -Z /tmp/linux101-labs/perm/secret.txt
```

**Контроль:** видно отличие прав файла, прав каталогов пути и SELinux-контекста.

## Лабораторная работа 10. Администрирование файловых систем

**Теория:** Файловая система создается поверх блочного устройства или файла-образа, после чего подключается к дереву каталогов командой `mount`. Loop-монтирование позволяет безопасно отработать создание, подключение и проверку файловой системы без изменения реальных дисковых разделов стенда.

**Цель:** создать файловую систему в loop-образе и безопасно смонтировать ее.

**Задания**

1. Создать файл-образ.
2. Создать ext4 внутри образа.
3. Смонтировать образ через loop.
4. Записать файл и размонтировать.
5. Проверить, что данные сохраняются после повторного монтирования.
6. Посмотреть `/etc/fstab` и проверить текущие правила монтирования.

```bash
# Создать файл-образ 64 MiB
dd if=/dev/zero of=/tmp/linux101-labs/fs.img bs=1M count=64
ls -lh /tmp/linux101-labs/fs.img
file /tmp/linux101-labs/fs.img

# Создать файловую систему ext4 в образе
mkfs.ext4 -F /tmp/linux101-labs/fs.img

# Посмотреть метку и UUID файловой системы, если blkid доступен
sudo blkid /tmp/linux101-labs/fs.img

# Создать точку монтирования
sudo mkdir -p /mnt/linux101-lab

# Смонтировать образ через loop
sudo mount -o loop /tmp/linux101-labs/fs.img /mnt/linux101-lab

# Проверить монтирование
findmnt /mnt/linux101-lab
df -hT /mnt/linux101-lab
mount | grep /mnt/linux101-lab

# Записать файл внутрь смонтированной файловой системы
echo "mounted ok" | sudo tee /mnt/linux101-lab/check.txt
sudo mkdir -p /mnt/linux101-lab/data
echo "inside loop fs" | sudo tee /mnt/linux101-lab/data/info.txt
sudo ls -la /mnt/linux101-lab
sudo find /mnt/linux101-lab -maxdepth 2 -type f -exec ls -l {} \;

# Размонтировать файловую систему
sudo umount /mnt/linux101-lab

# Проверить, что точка размонтирована
findmnt /mnt/linux101-lab

# Смонтировать повторно и убедиться, что файл сохранился
sudo mount -o loop /tmp/linux101-labs/fs.img /mnt/linux101-lab
cat /mnt/linux101-lab/check.txt
cat /mnt/linux101-lab/data/info.txt
sudo umount /mnt/linux101-lab

# Посмотреть постоянные правила монтирования
findmnt --fstab

# Сделать копию fstab перед любыми изменениями
sudo cp /etc/fstab /tmp/linux101-labs/fstab.backup

# Проверить текущий fstab без перезагрузки
sudo mount -a

# Сравнить размер рабочей зоны как каталога
du -sh /tmp/linux101-labs
```

**Контроль:** `findmnt` показывает монтирование до `umount` и не показывает после; `findmnt --fstab` и `mount -a` читают постоянные правила монтирования без перезагрузки.

## Лабораторная работа 11. Процессы и сигналы

**Теория:** Каждый запущенный процесс имеет PID, родительский процесс, владельца, состояние и командную строку запуска. Каталог `/proc` предоставляет текущее состояние процессов как набор файлов, а сигналы используются для управления процессами, включая корректное завершение через `TERM`.

**Цель:** найти процесс, посмотреть его состояние и завершить сигналом.

**Задания**

1. Запустить временный процесс.
2. Найти PID и состояние.
3. Посмотреть `/proc/<PID>`.
4. Проверить PID 1 и nice value.
5. Проверить наличие процесса через `kill -0` и `jobs`.
6. Завершить процесс сигналом TERM.

```bash
# Запустить временный процесс в фоне
sleep 300 &

# Сохранить PID последнего фонового процесса
LAB_PID=$!

# Вывести процесс
ps -p "$LAB_PID" -o pid,ppid,user,stat,comm,args
jobs -l

# Проверить, что процесс существует, без отправки завершающего сигнала
kill -0 "$LAB_PID"
echo "$?"

# Вывести текущий каталог процесса через /proc
readlink /proc/"$LAB_PID"/cwd

# Вывести командную строку процесса
tr '\0' ' ' < /proc/"$LAB_PID"/cmdline
echo

# Вывести часть статуса процесса из /proc
grep -E '^(Name|State|PPid|Uid|Gid):' /proc/"$LAB_PID"/status

# Посмотреть исполняемый файл процесса
readlink /proc/"$LAB_PID"/exe

# Посмотреть доступные имена сигналов
kill -l | head

# Отправить корректный сигнал завершения
kill -TERM "$LAB_PID"

# Проверить, остался ли процесс
ps -p "$LAB_PID"

# Проверить PID 1
ps -p 1 -o pid,comm,args

# Запустить процесс с пониженным приоритетом
nice -n 10 sleep 300 &
NICE_PID=$!

# Вывести и изменить nice value
ps -p "$NICE_PID" -o pid,ni,comm,args
renice 15 -p "$NICE_PID"
ps -p "$NICE_PID" -o pid,ni,comm,args
kill -0 "$NICE_PID"
echo "$?"

# Завершить временный процесс
kill -TERM "$NICE_PID"
ps -p "$NICE_PID"
```

**Контроль:** после `kill -TERM` процесс `sleep` исчезает из `ps`.

## Лабораторная работа 12. Пакеты и репозитории Rocky Linux

**Теория:** Rocky Linux использует RPM-пакеты и менеджер `dnf`, который работает с репозиториями, зависимостями и историей операций. `dnf` отвечает за установку и удаление пакетов, а `rpm` удобен для локальной проверки установленного пакета, списка его файлов и владельца конкретного файла.

**Цель:** установить, проверить и удалить маленький пакет через `dnf` и `rpm`.

**Задания**

1. Проверить репозитории.
2. Найти пакет `tree`.
3. Установить пакет.
4. Проверить файлы пакета через `rpm`.
5. Проверить целостность и документацию пакета.
6. Посмотреть историю операции в `dnf`.
7. Удалить пакет.

```bash
# Вывести репозитории
dnf repolist
dnf repolist --enabled

# Найти пакет tree
dnf search tree
dnf list tree

# Вывести информацию о пакете
dnf info tree

# Найти, какой пакет предоставляет файл с таким именем
dnf provides '*/tree'

# Установить пакет
sudo dnf install -y tree

# Проверить команду
command -v tree
tree --version

# Проверить установленный пакет
rpm -q tree
rpm -qi tree
dnf list installed tree

# Вывести часть списка установленных пакетов
rpm -qa | head

# Вывести файлы пакета
rpm -ql tree
rpm -q --whatprovides "$(command -v tree)"

# Вывести документацию пакета
rpm -qd tree

# Проверить, есть ли конфигурационные файлы в пакете
rpm -qc tree

# Найти владельца бинарника
rpm -qf "$(command -v tree)"

# Проверить файлы пакета по RPM-базе
rpm -V tree

# Посмотреть историю последней операции dnf
dnf history list | head
dnf history info last

# Удалить пакет
sudo dnf remove -y tree

# Проверить удаление
rpm -q tree
command -v tree
```

**Контроль:** после удаления `rpm -q tree` сообщает, что пакет не установлен.

## Дополнительная лабораторная работа. GNOME и пользовательская графическая сессия

**Теория:** Графическая среда GNOME остается обычной пользовательской сессией Linux: настройки хранятся в пользовательском профиле, процессы запускаются от имени пользователя, а файлы подчиняются тем же правилам именования и доступа. Скрытый файл в Linux определяется начальной точкой в имени, а не отдельным атрибутом файловой системы.

**Цель:** связать GUI с теми же файлами, процессами и настройками Linux.

**Задания**

1. Проверить тип графической сессии.
2. Прочитать настройки GNOME через `gsettings`.
3. Проверить параметры текущей пользовательской сессии через `loginctl`, если доступно.
4. Создать скрытый файл и увидеть его через `ls`.
5. Проверить скрытый файл обычными файловыми командами.

**Частые параметры `gsettings`**

Точный набор ключей зависит от версии GNOME. Допустимые значения проверяются командой `gsettings range СХЕМА КЛЮЧ`.

| Схема | Параметр | Что меняет | Типовые значения |
| --- | --- | --- | --- |
| `org.gnome.desktop.interface` | `clock-format` | Формат часов | `'24h'`, `'12h'` |
| `org.gnome.desktop.interface` | `color-scheme` | Предпочтение светлой или темной темы, если ключ есть в этой версии GNOME | `'default'`, `'prefer-dark'`, `'prefer-light'` |
| `org.gnome.desktop.interface` | `gtk-theme` | Тема GTK-приложений | строка, например `'Adwaita'` |
| `org.gnome.desktop.interface` | `icon-theme` | Тема значков | строка, например `'Adwaita'` |
| `org.gnome.desktop.interface` | `cursor-theme` | Тема курсора | строка, например `'Adwaita'` |
| `org.gnome.desktop.interface` | `cursor-size` | Размер курсора | число, часто `24`, `32`, `48` |
| `org.gnome.desktop.interface` | `text-scaling-factor` | Масштаб текста | число, например `1.0`, `1.25`, `1.5` |
| `org.gnome.desktop.interface` | `enable-animations` | Анимации интерфейса | `true`, `false` |
| `org.gnome.desktop.interface` | `clock-show-date` | Показывать дату в панели | `true`, `false` |
| `org.gnome.desktop.interface` | `clock-show-weekday` | Показывать день недели в панели | `true`, `false` |
| `org.gnome.desktop.interface` | `show-battery-percentage` | Показывать процент батареи | `true`, `false` |
| `org.gnome.desktop.wm.preferences` | `button-layout` | Кнопки окна и их сторона | строка, например `'appmenu:close'`, `':minimize,maximize,close'` |

```bash
# Проверить тип текущей сессии
echo "$XDG_SESSION_TYPE"

# Проверить имя desktop environment
echo "$XDG_CURRENT_DESKTOP"

# Проверить наличие gsettings
command -v gsettings

# Прочитать настройку GNOME, если gsettings доступен
if command -v gsettings >/dev/null; then
  gsettings get org.gnome.desktop.interface clock-format
  gsettings range org.gnome.desktop.interface clock-format
  if gsettings list-keys org.gnome.desktop.interface | grep -qx color-scheme; then
    gsettings get org.gnome.desktop.interface color-scheme
    gsettings range org.gnome.desktop.interface color-scheme
  fi
  gsettings list-keys org.gnome.desktop.interface | head
fi

# Посмотреть свойства текущей сессии, если loginctl доступен
if command -v loginctl >/dev/null && [ -n "$XDG_SESSION_ID" ]; then
  loginctl show-session "$XDG_SESSION_ID" -p Type -p Desktop -p Name -p State
fi

# Создать скрытый файл
cd /tmp/linux101-labs
touch .hidden-lab-file
echo "hidden data" > .hidden-lab-file

# Обычный ls не выводит скрытый файл
ls

# ls -a выводит скрытый файл
ls -la

# Скрытость не меняет права и владельца
stat .hidden-lab-file
cat .hidden-lab-file

# Создать скрытый каталог
mkdir -p .hidden-lab-dir
touch .hidden-lab-dir/note.txt
find .hidden-lab-dir -maxdepth 1 -type f -exec ls -l {} \;
```

**Контроль:** скрытый файл отличается только отображением, не правами доступа.

## Лабораторная работа 13. Сборная диагностика

**Теория:** Типовая диагностика доступа выполняется последовательно: сначала проверяется пользователь и его группы, затем права объекта, права каждого каталога в пути, наследование группы и SELinux-контекст. Такой порядок отделяет проблему Unix-прав от проблемы членства в группе, ошибки пути или ограничения политики SELinux.

**Цель:** разобрать простую проблему доступа последовательно: пользователь, путь, права, группа, SELinux.

**Задания**

1. Создать общий каталог.
2. Назначить группу и права.
3. Проверить путь через `namei`.
4. Проверить SELinux-контекст.
5. Проверить заполненность файловой системы.
6. Проверить процесс и код возврата.
7. Проверить запись и наследование группы через setgid.
8. Удалить временные объекты.

```bash
# Создать группу для лабораторной
sudo groupadd linux101case
getent group linux101case

# Создать общий каталог
sudo mkdir -p /srv/linux101-case

# Назначить группу каталогу
sudo chgrp linux101case /srv/linux101-case

# Разрешить группе запись и поставить setgid
sudo chmod 2770 /srv/linux101-case
ls -ld /srv/linux101-case

# Добавить текущего пользователя в группу
sudo usermod -aG linux101case "$USER"

# Проверить текущие группы процесса
id
groups

# Открыть новую shell с группой без полного перелогина
newgrp linux101case

# Проверить группы уже внутри shell newgrp
id

# Создать файл в общем каталоге
echo "case ok" > /srv/linux101-case/result.txt
echo "second file" > /srv/linux101-case/second.txt

# Проверить владельца, группу и права
ls -l /srv/linux101-case
stat /srv/linux101-case/result.txt

# Проверить, доступна ли запись в каталог
test -w /srv/linux101-case
echo "$?"

# Проверить путь по компонентам
namei -l /srv/linux101-case/result.txt

# Проверить SELinux-контекст
ls -Zd /srv/linux101-case
ls -Z /srv/linux101-case/result.txt

# Выйти из shell newgrp
exit

# Проверить файловую систему и размер рабочей зоны
df -hT /tmp
df -ih /tmp
findmnt -T /srv
du -sh /tmp/linux101-labs
du -sh /srv/linux101-case 2>/dev/null

# Проверить процесс и завершить его
sleep 120 &
DIAG_PID=$!
ps -p "$DIAG_PID" -o pid,ppid,user,stat,comm,args
kill -0 "$DIAG_PID"
echo "$?"
kill -TERM "$DIAG_PID"
ps -p "$DIAG_PID"

# Проверить код возврата на существующем и отсутствующем пути
test -e /tmp/linux101-labs
echo "$?"
test -e /no-such-linux101-path
echo "$?"

# Удалить временные объекты
sudo rm -rf /srv/linux101-case
sudo groupdel linux101case
```

**Контроль:** файл создается в каталоге, наследует группу `linux101case`, путь и контекст проверены отдельно; `df`, `du`, `ps` и `$?` дают проверку состояния системы после изменений.

## Финальная очистка стенда

**Цель:** убрать временные объекты после лабораторных.

```bash
# Размонтировать loop-образ, если он остался смонтирован
sudo umount /mnt/linux101-lab 2>/dev/null || true

# Удалить точку монтирования
sudo rmdir /mnt/linux101-lab 2>/dev/null || true

# Удалить рабочую зону лабораторных
rm -rf /tmp/linux101-labs

# Удалить временные каталоги в /srv, если они остались
sudo rm -rf /srv/linux101-case
sudo rm -rf /srv/linux101-share
sudo rm -rf /srv/linux101-tmp

# Удалить временного пользователя, если лабораторная была прервана
sudo userdel -r labuser 2>/dev/null || true

# Удалить временные группы, если они остались
sudo groupdel linux101lab 2>/dev/null || true
sudo groupdel linux101case 2>/dev/null || true
```
