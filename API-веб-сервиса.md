# Разделы
## 1.Статистика
## 2.Администрирование
*  Личности
*  Сайты
*  Ключевые слова


***
## 1.Статистика
`/api/statistics?type=daily&start_date=21.03.16&finish_date=21.04.16&person_id=21`<br>

**Параметры:**<br>
 * **1.type**- тип статистики (ежедневная, общая).
*   common - общая
*   daily - ежедневная

* **2.start_date** - дата начала отображения статистики. Формат dd.mm.yy<br>
* **3.finish_date** - дата окончания отображения статистики. Формат dd.mm.yy<br>
* **4.person_id** - id персоны, по которой отображать статистику<br>

***
## 2.Администрирование
### 2.1 Личности
Основной url `/api/admin/persons` <br>

 **1. Создание новой персоны**(тип запроса POST)<br>
  Параметры
*     1.1 operation_type - create
*     1.2 middleware_token - длинная строка (надо подумать, как передавать, как геннерить)
*     1.3. person_name

**2. Редактирование персоны**(тип запроса PUT)<br>
    Параметры
*      1.operation_typ - update
*      2. middleware_token
*      3. person_id - целое число
*      4. new_name - новое имя персоны
*      5. _method - PUT

**3. Удаление персоны**( тип запроса DELETE)<br>
   Параметры
*      1. operation_type - delete
*      2. middleware_token
*      3. person_id - целое число
*      4. _method - DELETE

**4. Информация о персоне** (тип запроса GET) <br>
`/api/admin/persons?operation_type=info&person_id=23` <br>
   Параметры
*       1. operation_type - info
*       2. person_id - целое число

//TODO
добавить аналогичную спецификацию по разделам sites и keywords