# Разделы
## 1.Статистика
## 2.Администрирование
*  Личности
*  Сайты
*  Ключевые слова


***
## 1.Статистика
`/api/statistics?type=daily&start_date=21.03.16&finish_date=21.04.16&person_id=21&site_id=3`<br>

**Параметры:**<br>
 * **1.type**- тип статистики (ежедневная, общая).
*   common - общая
*   daily - ежедневная
*   common_for_site - общая по персоне за все время по конкретному сайту

* **2.start_date** - дата начала отображения статистики. Формат dd.mm.yy<br>
* **3.finish_date** - дата окончания отображения статистики. Формат dd.mm.yy<br>
* **4.person_id** - id персоны, по которой отображать статистику<br>
* **5.site_id** - id сайта, с которого нужна статистика<br>


***
### 1.2 Статистика краулера
/api/statistics/crawler?type=common

**Параметры:**<br>
 * **1.type**- тип статистики (для сайта, общая).
*   common - общая
*   for_site - для сайта
* **2.site_id** - идентификатор сайта<br>

Формат ответа<br>
`data: [
{
site_id: 19,
site_name: "berge.info",
not_scanned_pages_count: 4,
not_scanned_pages: [
{
id: 8,
url: "berge.info/rarcwCCa.com",
site_id: 19,
found_date_time: "2004-01-12",
last_scan_date: "1973-06-12"
},
{
id: 45,
url: "berge.info/nx96M0CX.org",
site_id: 19,
found_date_time: "2002-12-04",
last_scan_date: "1984-03-22"
},
{
id: 57,
url: "berge.info/atHgYhxC.net",
site_id: 19,
found_date_time: "1997-06-03",
last_scan_date: "1978-08-04"
},
{
id: 75,
url: "berge.info/rakDvE7I.biz",
site_id: 19,
found_date_time: "2000-07-12",
last_scan_date: "1994-01-15"
}
],
scanned_page_count: 4,
scanned_pages: [
{
id: 20,
url: "berge.info/rr2qdeit.com",
site_id: 19,
found_date_time: "1985-11-18",
last_scan_date: "2015-03-09"
},
{
id: 41,
url: "berge.info/oOjZGATf.com",
site_id: 19,
found_date_time: "1978-09-08",
last_scan_date: "1989-08-22"
},
{
id: 61,
url: "berge.info/QVVPXsBt.com",
site_id: 19,
found_date_time: "2006-01-27",
last_scan_date: "2012-01-13"
},
{
id: 67,
url: "berge.info/T1Gnr0N2.com",
site_id: 19,
found_date_time: "1989-10-25",
last_scan_date: "2010-05-08"
}
],
all_pages_count: 8,
all_pages: [
{
id: 8,
url: "berge.info/rarcwCCa.com",
site_id: 19,
found_date_time: "2004-01-12",
last_scan_date: "1973-06-12"
},
{
id: 20,
url: "berge.info/rr2qdeit.com",
site_id: 19,
found_date_time: "1985-11-18",
last_scan_date: "2015-03-09"
},
{
id: 41,
url: "berge.info/oOjZGATf.com",
site_id: 19,
found_date_time: "1978-09-08",
last_scan_date: "1989-08-22"
},
{
id: 45,
url: "berge.info/nx96M0CX.org",
site_id: 19,
found_date_time: "2002-12-04",
last_scan_date: "1984-03-22"
},
{
id: 57,
url: "berge.info/atHgYhxC.net",
site_id: 19,
found_date_time: "1997-06-03",
last_scan_date: "1978-08-04"
},
{
id: 61,
url: "berge.info/QVVPXsBt.com",
site_id: 19,
found_date_time: "2006-01-27",
last_scan_date: "2012-01-13"
},
{
id: 67,
url: "berge.info/T1Gnr0N2.com",
site_id: 19,
found_date_time: "1989-10-25",
last_scan_date: "2010-05-08"
},
{
id: 75,
url: "berge.info/rakDvE7I.biz",
site_id: 19,
found_date_time: "2000-07-12",
last_scan_date: "1994-01-15"
}
]
},`

***
## 2.Администрирование

***

Формат ответа по операциям со справочниками шаблонный. Это JSON строка вида <br>

`{ data : [],
   response_info : { error : false|true, errorMessage : "no errors|текст ошибки" } 
}`

***

### 2.1 Личности
Основной url `/api/admin/persons` <br>

**1. Создание новой персоны**(тип запроса POST)<br>
  Параметры
*     1.1 operation_type - create
*     1.2 middleware_token - длинная строка (надо подумать, как передавать, как геннерить)
*     1.3. person_name

**2. Редактирование персоны**(тип запроса PUT)<br>
    Параметры
*      1.operation_type - update
*      2. middleware_token
*      3. person_id - целое число
*      4. name - новое имя персоны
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

### 2.2 Сайты
Основной url /api/admin/sites <br>
**Создание нового сайта**, метод POST
   Параметры
*       1. operation_type - create
*       2. middleware_token
*       3. site_name

**Редактирование сайта**, метод PUT <br>
   Параметры
*      1.operation_type - update
*      2. middleware_token
*      3. site_id - целое число
*      4. new_name - новое имя персоны
*      5. _method - PUT

**3. Удаление сайта**( тип запроса DELETE)<br>
   Параметры
*      1. operation_type - delete
*      2. middleware_token
*      3. site_id - целое число
*      4. _method - DELETE

**4. Информация о сайте** (тип запроса GET) <br>
`/api/admin/sites?operation_type=info&site_id=23` <br>
   Параметры
*       1. operation_type - info
*       2. site_id - целое число

### 2.3 Ключевые слова
Основной url /api/admin/keywords <br>
**Создание нового ключевого слова**, метод POST
   Параметры
*       1. operation_type - create
*       2. middleware_token
*       3. keyword_name
*       3. person_id - идентификатор личности, которой добавляется ключевое слово

**Редактирование ключевого слова**, метод PUT <br>
   Параметры
*      1. operation_type - update
*      2. middleware_token
*      3. keyword_id - целое число
*      4. new_name - новое имя персоны
*      5. _method - PUT

**3. Удаление ключевого слова**( тип запроса DELETE)<br>
   Параметры
*      1. operation_type - delete
*      2. middleware_token
*      3. keyword_id - целое число
*      4. _method - DELETE

**4. Информация о ключевом слове** (тип запроса GET) <br>
`/api/admin/keywords?operation_type=info&site_id=23` <br>
   Параметры
*       1. operation_type - info
*       2. keyword_id - целое число<br>

### 2.4 Управление пользователями
Основной url - /api/admin/user/ <br>

**Создание нового ключевого слова**, метод POST
роут /api/admin/user/create
   Параметры
*       1. username - обязательный
*       2. password - обязательно
*       3. email
*       3. is_admin - (1 - админ, 0 - просто пользователь, по умолчанию 0)
*       3. my_admin - идентификатор администратора, которому приписать юзера<br>
Ответ:
`{
    "data": {
        "user_id": 29,
        "username": "user_w",
        "email": "tex@example.com",
        "is_admin": true,
        "my_admin": {
            "admin_username": "bettie.doyle",
            "admin_id": 2
        }
    },
    "response_info": {
        "error": false,
        "errorMessage": "no errors"
    }
}`