**Три варианта:** `a/an` (неопределённый), `the` (определённый) и нулевой артикль (ничего). Артикль ставится только перед существительным, иногда через прилагательное: *a critical bug*, *the new service*.

**1. a / an** — «какой-то один», только перед исчисляемым существительным в единственном числе.
- Предмет упоминается впервые или это один из многих: *I found **a** memory leak.* *We need **a** new service.*
- Профессия: *I'm **a** backend engineer.*
- Частота: *three days **a** week*, *twice **a** day*.
- `an` ставится по **звуку**, а не по букве: *an hour*, *an API*, *an MBA*, но *a university*, *a user*, *a one-way ticket*, *a URL*.

**2. the** — «вот этот, конкретный, известный».
- Уже упоминали или из контекста понятно, о чём речь: *I found a bug. **The** bug was in the auth service.* *Restart **the** container.* *Check **the** logs.* *Come to **the** standup / **the** retro.*
- Единственный в ситуации: *the manager*, *the office*, *the database*, *the internet*, *the sun*.
- Превосходная степень и порядковые: *the best approach*, *the first commit*, *the last release*.
- `the + существительное + of`: *the end of the year*, *the shape of the interview*.
- Системы и инфраструктура: *the Kubernetes cluster*, *the production database*. Сами названия технологий без артикля.

**3. Нулевой артикль**
- Множественное число и неисчисляемые в общем смысле: *I write tests.* *We need information.* *Code should be readable.* *Bugs happen.* Не *a new requirements*, а *new requirements* или *a new requirement*.
- Названия технологий, языков, компаний: *NestJS*, *Docker*, *PostgreSQL*, *Kubernetes*, *English*. Не *the Docker*.
- Имена собственные, города, большинство стран: *Minsk*, *Belarus*. Исключения: *the USA*, *the UK*, *the Netherlands*.
- Привычные места в значении деятельности: *go to work*, *go home*, *go to school*, *go to bed*. Но конкретное здание: *go to **the** office*, *the school in our street*.
- Приёмы пищи, виды спорта: *have lunch*, *play football*.
- Средство связи и транспорт с `by`: *by email*, *by car*, *by default*.
- Время: *at night*, *at noon*, *at midnight*, *next week*, *last week*, *yesterday*, *tomorrow*. Но *in **the** morning / afternoon / evening*. Перед next/last week предлог `on` тоже не нужен.
- После притяжательных и указательных артикля нет: *my team*, *this bug*, *our release*. Два определителя подряд не ставят.

**Типичные ловушки**
- *the next meeting* / *the last deploy*, но *next week* / *last Monday* без the.
- *in bed* (лежать), но *on **the** bed* / *make **the** bed*.
- *watch TV*, но *on **the** radio*; *on TV* тоже без the.
- *a few* / *a little* = «немного, достаточно»; *few* / *little* без a = «мало, почти нет».
- Неисчисляемые нельзя посчитать через a: не *an advice* / *an information*, а *a piece of advice*, *some information*. *Work* неисчисляемое: *I have a lot of work*, не *a work*.
- Ветки и среды часто без артикля: *push to main*, *in production*, *on staging*. Но *the main branch*, *the production environment*.

**Как быстро выбрать**
1. Это конкретная, известная вещь или единственная в ситуации? → **the**.
2. Это один какой-то, впервые, исчисляемое в единственном числе? → **a/an**.
3. Множественное или неисчисляемое в общем смысле, название, next/last week, go to work/home? → **ничего**.

| # | Русский | Как правильно | Мой вариант | В чём ошибка |
|---|---|---|---|---|
| 1 | Я нашёл утечку памяти в auth-сервисе. | I found a memory leak in the auth service. | I found a memory leak in the auth-service | Артикли верные (a memory leak, the auth service). Дефис не нужен: обычно the auth service. |
| 2 | Перезапусти контейнер. | Restart the container. | Restart the container | Нет ошибки. |
| 3 | Сегодня мы чиним критический баг. | We're fixing a critical bug today. | We are fixing a critical bug today | Нет ошибки. |
| 4 | У нас новые требования. | We have new requirements. | We have new requirements | Нет ошибки. |
| 5 | Я хожу в офис три дня в неделю. | I go to the office three days a week. | I go to the office three days a week | Нет ошибки. |
| 6 | На следующей неделе у нас релиз. | We have a release next week. | We have a release  next week. | Нет ошибки в артиклях (a release, next week без артикля). Лишний пробел. |
| 7 | Мы используем Docker и Kubernetes. | We use Docker and Kubernetes. | We use Docker and Kubernetes | Нет ошибки. |
| 8 | Проверь логи перед деплоем. | Check the logs before the deploy. | Check the logs before the deploy | Нет ошибки. Также можно before deployment без артикля. |
| 9 | Менеджер прислал полезный совет. | The manager sent me useful advice. | The manager sent useful advice | Нет ошибки в артиклях. Сам поправил send на sent. me не обязательно. |
| 10 | Утром мы проводим стендап. | We have the standup in the morning. | We have stand-up in the morning | Нужен the: We have the standup in the morning. Это регулярная известная встреча команды. Сам убрал the, но здесь the как раз нужен. in the morning верно. |
| 11 | Мне нужна информация по этому багу. | I need information about this bug. | I need information about this bug | Нет ошибки. |
| 12 | Приходи на ретро. | Come to the retro. | Come to the retro | Нет ошибки. |
| 13 | Нам нужен новый сервис. | We need a new service. | We need a new service | Нет ошибки. |
| 14 | Это API. | This is an API. | This is an API | Нет ошибки. an, потому что A читается с гласного звука. |
| 15 | Я backend-инженер. | I'm a backend engineer. | I am a backend engineer | Нет ошибки. |
| 16 | Мы задеплоили это в production. | We deployed it to production. | We deployed it to production | Нет ошибки. Сам поправил product на production. to production без the. |
| 17 | У меня сегодня много работы. | I have a lot of work today. | I have a lot of work today | Нет ошибки. |
| 18 | Посмотри пул-реквест. | Check the pull request. | Check the pull-request | Артикль верный (the). Дефис обычно не ставят: pull request или the PR. |
| 19 | Мы пушим в main. | We push to main. | We push to main | Нет ошибки. |
| 20 | База данных не отвечает. | The database isn't responding. | The database doesn't respond | Артикль верный (the database). doesn't respond = вообще не отвечает; про сейчас лучше isn't responding. |
| 21 | Это уникальное решение. | This is a unique solution. | This is a unique solution | Нет ошибки. a, потому что unique начинается со звука yoo. |
| 22 | Последний релиз был в пятницу. | The last release was on Friday. | The last release was on Friday | Нет ошибки. |
| 23 | Команда согласна. | The team agrees. | The team agree | Артикль верный (the team). В американском английском team обычно единственное число: agrees. Agree чаще в британском. |
| 24 | Я работаю из дома. | I work from home. | I work from home | Нет ошибки. |
| 25 | Нам нужен архитектор. | We need an architect. | We need an architechtor | Артикль верный (an, гласный звук). Опечатка: architect. |
| 26 | У нас встреча через час. | We have a meeting in an hour. | We have the meeting in an hour | Встреча впервые и не уточнена, поэтому a meeting, не the. in an hour верно: h в hour не произносится. |
| 27 | Я прочитал статью про Kafka. | I read an article about Kafka. | I read the article about Kafka | the можно, если все знают, о какой статье речь. Если статья впервые — надёжнее an article. Kafka без артикля верно. |
| 28 | У нас был честный разговор. | We had an honest conversation. | We had an honest conversation | Нет ошибки. |
| 29 | Мне нужен час, чтобы закончить. | I need an hour to finish. | I need an hour to finish | Нет ошибки. |
| 30 | У нас европейский клиент. | We have a European client. | We have a European customer | Нет ошибки в артикле. a, не an: European начинается со звука yoo. Customer тоже можно; про клиента компании чаще говорят client. |
| 31 | Проверь endpoint. | Check the endpoint. | Check the endpoint | Нет ошибки. |
| 32 | Я взял выходной. | I took a day off. | I take a sick day, then I took a sick day | Артикль верный (a). Глагол сам поправил на took. Выходной — a day off; a sick day — это больничный. |
| 33 | Нам нужен стажёр. | We need a trainee. / We need an intern. | We need a trainee | Нет ошибки. Trainee подходит. С intern было бы an intern. |
| 34 | Он получил оффер. | He got an offer. | He got an offer | Нет ошибки. |
| 35 | Мы храним кэш в Redis. | We store the cache in Redis. | We store the cache in Redis | Нет ошибки. |
| 36 | Первый коммит был вчера. | The first commit was yesterday. | The first commit was yesterday | Нет ошибки. |
| 37 | У нас срочный баг. | We have an urgent bug. | a critical bug, then a an urgent bug, then an urgent bug | Сам поправил. Срочный — urgent, не critical. Два артикля подряд не ставят; urgent начинается с гласного звука, поэтому an. |
| 38 | Мы пушим на staging. | We push to staging. | We push to staging | Нет ошибки. |
