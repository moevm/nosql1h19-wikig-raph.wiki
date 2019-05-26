
# Wikipedia parser 

## Общая функциональность
### 1. Поиск пути от статьи А до статьи Б
**Входные данные**: Ссылка на статью А, ссылка на статью Б, глубина поиска (можно не указывать, тогда будет взята глубина по умолчанию). 
**Выходные данные**: Граф всех просканированных статей, на котором отмечен путь по ссылкам от статьи А до статьи Б.
    
### 2. Сканирование определенного сегмента википедии
**Входные данные**: Категория статей на Википедии.
**Выходные данные**: Граф всех статей указанной категории с отображением всех связей по ссылкам от статьи к статье.
    
### 3. Сканирование всех статей до определенной глубины вокруг выбранной пользователем статьи.
**Входные данные**: Ссылка на статью на Википедии.
**Выходные данные**: Граф всех статей, удаленных от указанной статьи не более чем на выбранную глубину.


# Модель данных

## NoSQL
![](https://i.imgur.com/0RQaNLJ.png)


### Вершина: Страница википедии/Article
**Метками** узла являются категории, к которым относиться статья
1. Название/title: **String**  
2. id станицы/article_id: **Integer**  
3. Размер статьи/article_size: **Integer**
4. Дата следующего обновления/update_time: **LocalDateTime**


### Отношение: Ссылка/Link
Данные отсутствуют


### Вычисление примерного объема данных
#### У узлов article:
* _id - Vid = 4b
* title - string => Vt = 2B * Nt, где Nt = 50 => Vt = 100B
* article_id - integer => Va_id = 8B
* article_size - integer => Va_sz = 8B
* update_time - DateTime => Vu_t = 15 * 4B = 60B  
Метки: Vlab = 2B * Nlab * Llab, где Nlab(ср. количество меток) = 40, Llab(ср. длинна меток) = 45 => Vlab = 3600B

Varticle = Vid + Vt + Va_id + Va_sz + Vu_t + Vlab = 3780B

---

#### У ребер link:
* _id - Vid = 4b

Vlda = 4b
 
---

В среднем с одной статьи ведет 200 ссылок, следовательно суммарный объем

V = Varticle + 200 * Vhlt = 4580B

---

Объем данных для хранения N статей равен

V(N) = (Varticle + 200 * Vhlt) * N = 4580B * N

> Item type	Size (in bytes)	Comments
> Node	15	Per node instance
> Relationship	34	Per relationship
> Property	41	Each property value, including strings
> String value	128	Strings take up whole blocks of 128b
> Indexed property	1/3 * AVG(X)	Each index > entry is approximately 1/3 of the average property value size
Т.о. 5.8 * 10^6*(15+34*200+41*4) = 38.7GB


На данный момент в англоязычной википедии около 5.8 миллионов страниц. Хранение графа о всех статьях будет занимать около 24.7GB

## Запросы
### Создание элементов
* Пример запроса на создание узла, хранящего в себе статью
    > MERGE ( JS :\`Joseph Stalin\` :\`1878 births\` :\`1953 deaths\` :\`People from Gori\` :\`Georgia\` :\`People from Tiflis Governorate\` :\`Russian Social Democratic Labour Party members\` {
    > title: "Joseph Stalin",
    > article_id: 15641,
    > article_size: 236261,
    > update_time: datetime()
    > })
* Пример запроса на создание ребра ссылки
    > MATCH (a1:article {title: "Joseph Stalin"}), (a2:article {title: "Soviet Union"})
    > MERGE (a1)-[:link]->(a2)
* Пример создания статьи
    > MERGE (JS:\`Joseph Stalin\`, \`1878 births\`, \`1953 deaths\`, \`People from Gori\`, \`Georgia\`, \`People from Tiflis Governorate\`, \`Russian Social Democratic Labour Party members\` {title: "Joseph Stalin", article_id: 15641, article_size: 236261, update_time: datetime()})
    > 
    > MERGE (CRCP:\`1921 conferences\`, \`1921 in Russia\`, \`All stub articles\`, \`Congresses of the Communist Party of the Soviet Union\`, \`Russian history stubs\`, \`Soviet Union stubs\` {title: "10th Congress of the Russian Communist Party (Bolsheviks)", article_id: 5658752, article_size: 4181, update_time: datetime()})
    > ...
    > MERGE (JS)-[:link]->(CRCP)
    > ...


### Use cases
* Поиск пути от статьи *article_first* до статьи *article_second*, глубиной не более *depth*
    > MATCH (a1:article {title: 'article_first'})-[:link*1..depth]->(middle:article)-[:TO|:CC|:BCC]->(a2:article {title: 'article_second'})
    > RETURN distinct a1, middle, a2
* Сканирование определенного сегмента *category* Википедии
    > MATCH (n:article) 
    > WHERE category IN n.categories 
    > RETURN n 

* Все статьи до определенной глубины *depth* вокруг выбранной пользователем статьи *article_title*.
    > MATCH (n1:article{title:"article_title"})-[:link *0..depth]->(n2:article)
    > RETURN n2
Таким образом для каждого юзкейса нужен один запрос

### Для оптимизации работы модель данных была изменена. 

Появился новый тип вершин - категория. Ребра с лейблом `CategoryLink` указывают на принадлежность статей к какой-либо категории. 

## SQL
![](https://i.imgur.com/I8XQ3wS.png)



### Вычисление примерного объема
1. Таблица "Articles"
    1. title - VARCHAR(255) -> 255B
    2. id - INT -> 4B
    3. size - INT -> 4B
    4. update_time -> 3B
2. Таблица "Categories"
    3. id - INT -> 4B
    4. title - VARCHAR(255) -> 255B
5. Links
    1. id_link_from - INT -> 4B
    2. id_link_to - INT -> 4B 


Возьмем те же средние показатели, что и при оценке объема данных в нереляционной модели (в среднем со статьи ведет 200 ссылок, каждая статья принадлежит к 40 категориям).

V(N) = (Vart + 40*Vc + 200 * Vl) * N = ((255B + 4B + 4B + 3B) + 40 * (4B + 255B) + 200*(4B + 4B)) * N = (12226 * N)B

Хранение данных будет занимать около 66GB

## Запросы
### Создание элементов
* Пример запроса на создание узла, хранящего в себе статью 
    > INSERT INTO Articles VALUES ("Joseph Stalin", 15641, 236261, DATE_ADD(CURDATE(), INTERVAL 7 DAY))
    > INSERT INTO Categories VALUES (15641, "Joseph Stalin"), (15641, "1878 births"), (15641, "1953 deaths"), (15641, "People from Gori"), (15641, "Georgia"), (15641, "People from Tiflis Governorate"), (15641, "Russian Social Democratic Labour Party members"))
* Пример запроса на создание ребра ссылки
    > SELECT Id FROM Articles WHERE Title IN("Joseph Stalin”, “Soviet Union")
    > python/c/c++ ... getting id_1, id_2 and create query:
    > INSERT INTO Links Values (id_1, id_2)

### Use cases

* Поиск пути от статьи *article_first* до статьи *article_second*, глубиной не более *depth*
    > **input**: start_el_title , finish_el_title, depth
    > // получаем id начальной и конечной статьи
    > sql: select id from articles where title in (start_el_title, finish_el_title);
    > checked_ids = set(start_el_id) // список вершин из которых идем
    > start_ids = [start_el_id]
    > depth // максимальная глубина поиска
    > while(depth and !finded)
	> depth -= 1
	> // get ids from_ and to_
	> sql: select * from links where start_id in start_ids;
	> check finish_el_id in to_
	> if True:
	> __ finded
	> else:
	> __ delete from to_ ids, which exists in checked_ids
	> __ checked_ids.update(from_)
	> __ start_ids = to_
    > endif
    > endwhile
    > if (finded) graph_seach_path using python/other progr lang

Количество запросов: depth + 1
    

* Сканирование определенного сегмента *category* Википедии
    > **input**: category_title
    > // getting *info*
	> sql: SELECT Articles.* FROM Articles LEFT JOIN Categories 
	> __ ON Articles.id = Categories.id 
	> __ WHERE Categories.title = ;
	> ids = [i.id for i in *info*]
	> sql: SELECT * FROM Links 
	> __ WHERE id_link_from in ids AND id_link_to in ids;

Количество запросов: 2

* Все статьи до определенной глубины *depth* вокруг выбранной пользователем статьи *article_title*.
    > sql: SELECT id FROM articles WHERE title = start_article;
    > start_ids = [start_el_id]
    > while(depth)
    > depth -= 1
	> // get ids from_ and to_
	> sql: SELECT * FROM links WHERE start_id IN start_ids
	> delete from to_ ids, which exists in checked_ids
	> checked_ids.update(from_)
	> start_ids = to_
	> checked_ids.update(to_)
    > endwhile
	> sql: SELECT * FROM Articles WHERE id in checked_ids;
	> sql: SELECT * FROM Links 
	> __ WHERE id_link_from in checked_ids AND id_link_to in checked_ids;

Количество запросов: depth + 3

## Сравнение SQL и NoSQL
* В SQL реализации модели данных пришлось бы создавать дополнительные таблицы для связей, что увеличивает суммарное количество создаваемых таблиц.
* В SQL версии данные занимают больше места(но это не точно).
* Количество запросов, необходимых для выполнения юзкейсов в SQL модели больше.
