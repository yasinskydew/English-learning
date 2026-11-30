# Тренировка: small talk и собеседование (29.11.2026)

Ответы с голосового звонка. В «Мой ответ» убраны только *uh* / *um*, ошибки оставлены как были. В «Правильный вариант» исправлена форма, смысл твоего ответа не менялся.

## Tell me about yourself

Последний полный проход:

| Мой ответ | Правильный вариант | В чём ошибка |
|---|---|---|
| I'm backend engineer with about 5 years of experience. Mostly, I have worked with distributed systems and high-load services. Lately, I have been focused on performance and reliability. What I enjoy the most is solving tricky problems under tight deadlines. | I'm a backend engineer with about five years of experience. I've mostly worked with distributed systems and high-load services. Lately I've been focused on performance and reliability. What I enjoy most is solving tricky problems under tight deadlines. | Перед *backend engineer* нужен артикль **a**: *I'm a backend engineer*. Это самая частая ошибка за звонок. *I've mostly worked* звучит естественнее, чем *Mostly, I have worked*. *What I enjoy the most* тоже правильно; в файле фраза без *the*. |

Что ещё всплывало в других попытках:

| Мой вариант | Как правильно |
|---|---|
| I'm backend engineer / I am backend engineer | I'm **a** backend engineer |
| over than 5 years | **more than** five years / **over** five years |
| 5 years old of experience | five years **of** experience |
| about 5 plus years / about 5 or more | **about** five years **или** **more than** five years, не оба сразу |
| I worked with … I worked with | не повторять; второе можно заменить на *I've dealt with* |
| spreaded system | **distributed systems** |
| Lately, I'm focused / I focused | Lately, **I've been** focused on… |
| high latency (если имелось в виду «снижать») | **reducing** latency |
| under high deadlines / on the tight deadlines / under the tight deadlines | **under tight deadlines** |
| solving tricky problem | solving tricky **problems** |
| I have a large experience | I have **a lot of** experience |
| with microservices also | with microservices **as well** |

Целиком, как в `synonyms-and-connectors.md`:

I'm a backend engineer with about five years of experience. I've mostly worked with distributed systems and high-load services. Lately I've been focused on performance and reliability. What I enjoy most is solving tricky problems under tight deadlines.

## Small talk: How's your day going so far?

| Мой ответ | Правильный вариант | В чём ошибка |
|---|---|---|
| Oh, thanks. Pretty good, just as usual. | Pretty good, thanks. Just the usual. | *Thanks* обычно сразу после оценки. *Just as usual* понятно, но чаще говорят *just the usual*. |
| I can't say that I have any interesting today. Just a regular day maybe? | I can't say anything interesting happened today. Just a regular day. | *Any interesting* так не говорят. *Anything interesting happened*. *Maybe* в конце делает фразу неуверенной, для small talk лучше без него. |
| How about you? How's your day going? | How about you? How's your day going? | Ошибок нет. |
| Sounds beautiful. | Sounds great. | *Beautiful* здесь слишком поэтично. |

## Собеседование, fintech

### What kind of systems have you been working on?

| Мой ответ | Правильный вариант | В чём ошибка |
|---|---|---|
| I've been working with distributed systems and high-load services. | I've been working with distributed systems and high-load services. | Ошибок нет. К вопросу *working on* тоже нормально ответить *working with*. |

### Have you handled any incidents where latency spiked under load?

| Мой ответ | Правильный вариант | В чём ошибка |
|---|---|---|
| Yes, I can say that I handled the problems with latency and with fault tolerance also, because I have a large experience with microservices. | Yes. I've handled problems with latency, and with fault tolerance as well, because I have a lot of experience with microservices. | *Large experience* нельзя: *experience* неисчисляемое, нужно **a lot of** experience. *Also* лучше в конце или **as well**. *I've handled* лучше подходит к вопросу *Have you handled*. *I can say that* можно убрать. |

Дальше была история. Начало *Our application can handle…* по смыслу не сходилось с *legacy code* и инцидентом, поэтому в исправлении *couldn't handle*. Если ты имел в виду другое, поправь.

| Мой ответ | Правильный вариант | В чём ошибка |
|---|---|---|
| Once upon a time, our application can handle a lot of requests because of it has lot of legacy code. So we make decision to rewrite some part of the program on microservices. So we separate some parts like notification and file uploading in separate services and connect it to load balancer. So it get to us a lot of profit because we just made the system more easily, more lightweight. So it helps us to fix this incident. | At one point, our application couldn't handle a lot of requests because it had a lot of legacy code. So we decided to rewrite some parts of the system as microservices. We split out parts like notifications and file uploads into separate services and put them behind a load balancer. That made the system easier to work with and more lightweight, and it helped us resolve the incident. | *Once upon a time* — это из сказок; лучше *At one point* / *Once*. Всё в прошлом: *couldn't*, *had*, *decided*, *split*, *helped*. *Because of* + глагол нельзя, нужно *because it had*. *A lot of*. *Rewrite … as microservices*, не *on*. *Notifications*, *file uploads*. *A load balancer*. *Profit* — это деньги, тут *benefit* или просто *made the system easier*. *More easily* — наречие, нужно *easier*. |

### How do you usually approach debugging a production issue?

| Мой ответ | Правильный вариант | В чём ошибка |
|---|---|---|
| It's a good question. At first, we are trying to check the logs because we should understand what the problem is. Maybe it's some problem with services or with database or with wrong pattern for our requests to database, maybe some SQL problem or in our code. Maybe the user just has dropped some wrong information in our DTO file. So after that, when we were gathering all the information, we will start to plan some fix. If we understand what the problem, we just create an issue in our track system. After that we will start to code the fix, and when we were finished, we should deploy it on staging server for our QA team. Because of QA team should be clear that the fix has already fixed. So after that, if the QA give me spot that it really fixed, I can make a preparation for deploying to production. | That's a good question. First, we check the logs, because we need to understand what the problem is. It might be a problem with a service, with the database, or with the way we query the database — maybe a SQL issue, or something in our code. Or the user might have sent invalid data in the DTO. Once we've gathered all the information, we start planning a fix. If we understand the problem, we create a ticket in our issue tracker. Then we implement the fix, and once we've finished, we deploy it to a staging server for our QA team, so they can confirm that the fix works. If QA confirms it's fixed, I prepare the production deploy. | Привычный процесс — Present Simple: *we check*, *we start*, *we create*. *At first* больше про порядок в прошлом, тут *First*. *Because of* + предложение нельзя, нужно *because*. *The database*, *a SQL issue*. *Dropped some wrong information in our DTO file* → *sent invalid data in the DTO*. *When we were gathering / when we were finished* не вяжутся с *will*; лучше *once we've gathered* / *once we've finished*. *Track system* → *issue tracker*. *Deploy to a staging server*, не *on*. *The fix has already fixed* → *the fix works* / *the fix has been applied*. *If QA give me spot* → *if QA confirms*. *Make a preparation* → *prepare*. *If we understand what the problem* — не хватает *is* или *the problem*. |

### What would you do if a service you own started failing at three in the morning?

На записи было *had dropped this file in the morning*. Скорее всего, это сбой распознавания вместо *at three in the morning*.

| Мой ответ | Правильный вариант | В чём ошибка |
|---|---|---|
| If the service had dropped this file in the morning, I think I should get a notification about it, and if it's really important, I understand it is my job and I should to fix it urgently. And after that I just start my regular work, fixing the bug. So, in general, of course we should automatize lot of processes because of it's really bad if we have some cases when we should interrupt urgently some bugs. Because we should design the system with fault tolerance. | If a service I own started failing at three in the morning, I should get an alert about it. If it's really important, I understand it's my job, and I should fix it urgently. After that, I'd go back to my regular work. In general, of course, we should automate a lot of processes, because it's a real problem if we keep having to jump in and fix bugs urgently. That's why we should design the system to be fault-tolerant. | *Should to fix* → *should fix*, без *to*. *Automatize* → **automate**. *Lot of* → *a lot of*. *Because of it's* → *because it's*. *Interrupt urgently some bugs* так не говорят; лучше *jump in and fix bugs urgently* / *deal with bugs on an urgent basis*. *Design the system with fault tolerance* понятно; естественнее *design the system to be fault-tolerant*. Вопрос гипотетический (*would*), поэтому *I'd go back* звучит ровнее, чем *I just start*. |
