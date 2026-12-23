### 1. Перемещение между директориями
```bash
cd ~
echo $PWD
```
**Результат:**
![Результат задачи 1](images/img.png)
---

### 2. Вывод списка файлов в директории
```bash
ls
```
**Результат:**
![Результат задачи 2](images/img_1.png)
---

### 3. Вывод списка всех файлов, включая скрытые
```bash
ls -la
```
**Результат:**
![Результат задачи 3](images/img_2.png)
### 4–5. Создание каталогов с подпапками и файла с текстом
```bash
mkdir -p test_dir/level1/level2
cd test_dir/level1/level2
printf "line 3\nline 1\nline 2\n" > file1.txt
cat file1.txt
ls -laR ~/test_dir
```
**Результат:**
![Результат задачи 4-5](images/img_3.png)

### 6–8. Копирование, перемещение и переименование файла
```bash
cp file1.txt ../file2.txt
mkdir ../archive
mv ../file2.txt ../archive/
mv ../archive/file2.txt ../archive/file2_renamed.txt
ls -laR ~/test_dir
```
**Результат:**
![Результат задач 6–8](images/img_4.png)
### 9. Сравнение содержимого двух файлов
```bash
echo "new line" >> ../archive/file2_renamed.txt
diff file1.txt ../archive/file2_renamed.txt
```
**Результат:**
![Результат задачи 9](images/img_5.png)

### 10. Сортировка содержимого файла по возрастанию и убыванию
```bash
sort file1.txt
sort -r file1.txt
```
**Результат:**

![Результат задачи 10](images/img_6.png)

### 11. Поиск созданного файла по имени
```bash
cd ~/test_dir
find . -name "file2_renamed.txt"
```
**Результат:**
![Результат задачи 11](images/img_7.png)

### 12. Удаление созданных файлов и каталогов
```bash
cd ~
rm -rf test_dir
ls
```
**Результат:**
![Результат задачи 12](images/img_8.png)

### Разница между абсолютным и относительным путём
* **Абсолютный путь** — полный маршрут к файлу или каталогу от самого корня файловой системы (`/`), работает одинаково из любой текущей папки (пример: `/c/Users/vitya/test_dir/file1.txt`).
* **Относительный путь** — маршрут относительно той директории, в которой пользователь находится прямо сейчас, с использованием `.` и `..` (пример: `../archive/file2_renamed.txt`).
