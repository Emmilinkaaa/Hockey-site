
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Моё хобби — хоккей</title>

    <style>
        /* ОСНОВНЫЕ СТИЛИ */

        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            padding: 40px 20px;
            font-family: Arial, Helvetica, sans-serif;
            background-color: #f3f1f7;
            color: #292533;
            line-height: 1.7;
        }

        /* ОСНОВНОЙ КОНТЕЙНЕР */

        .article {
            width: 100%;
            max-width: 850px;
            margin: 0 auto;
            padding: 36px;
            background-color: #ffffff;
            border-radius: 14px;
            box-shadow: 0 6px 24px rgba(45, 28, 65, 0.08);
        }

        /* ЗАГОЛОВКИ */

        h1 {
            margin: 0 0 18px;
            color: #532583;
            font-size: 36px;
            line-height: 1.2;
        }

        h2 {
            margin: 30px 0 8px;
            color: #e5006a;
            font-size: 23px;
            font-weight: bold;
        }

        /* ТЕКСТ */

        p {
            margin: 10px 0 18px;
            font-size: 16px;
        }

        .lead {
            color: #62566d;
            font-size: 18px;
        }

        /* ИЗОБРАЖЕНИЕ */

        .article-image {
            display: block;
            width: 100%;
            height: auto;
            max-height: 390px;
            object-fit: cover;
            margin: 24px 0;
            border-radius: 10px;
        }

        /* СПИСОК */

        ul {
            padding-left: 24px;
        }

        li {
            margin: 8px 0;
        }

        /* ССЫЛКА */

        a {
            color: #a90055;
            font-weight: bold;
        }

        /* ЦИТАТА */

        blockquote {
            margin: 25px 0;
            padding: 14px 20px;
            border-left: 4px solid #e5006a;
            background-color: #f8f1fa;
            color: #51445d;
            font-style: italic;
        }

        hr {
            margin: 30px 0;
            border: 0;
            border-top: 1px solid #ded6e5;
        }

        /* ПОДВАЛ */

        footer {
            margin-top: 35px;
            padding: 18px;
            background-color: #532583;
            color: #ffffff;
            text-align: center;
            border-radius: 8px;
        }

        footer p {
            margin: 4px 0;
            font-size: 14px;
        }

        /* АДАПТАЦИЯ ДЛЯ ПЛАНШЕТОВ */

        @media screen and (max-width: 768px) {

            body {
                padding: 28px 16px;
            }

            .article {
                max-width: 680px;
                padding: 28px;
            }

            h1 {
                font-size: 32px;
            }

            h2 {
                font-size: 21px;
            }
        }

        /* АДАПТАЦИЯ ДЛЯ ТЕЛЕФОНОВ */

        @media screen and (max-width: 600px) {

            body {
                padding: 14px 10px;
                line-height: 1.6;
            }

            .article {
                padding: 21px 17px;
                border-radius: 10px;
            }

            h1 {
                font-size: 28px;
            }

            h2 {
                margin-top: 24px;
                font-size: 20px;
            }

            p {
                font-size: 16px;
            }

            .lead {
                font-size: 17px;
            }

            .article-image {
                margin: 18px 0;
                border-radius: 8px;
            }

            blockquote {
                margin: 20px 0;
                padding: 12px 15px;
            }

            footer {
                margin-top: 26px;
                padding: 15px 10px;
            }
        }

        /* АДАПТАЦИЯ ДЛЯ ОЧЕНЬ МАЛЕНЬКИХ ЭКРАНОВ */

        @media screen and (max-width: 360px) {

            body {
                padding: 8px;
            }

            .article {
                padding: 17px 13px;
            }

            h1 {
                font-size: 25px;
            }

            h2 {
                font-size: 18px;
            }
        }

    </style>
</head>

<body>

    <main class="article">

        <h1>Моё хобби — хоккей</h1>

        <p class="lead">
            Хоккей — это не просто спорт, а большая часть моей жизни.
            Он объединяет скорость, командную работу, дисциплину и сильные эмоции.
        </p>

        <img
            class="article-image"
            src="https://images.unsplash.com/photo-1580748141549-71748dbe0fbb?auto=format&fit=crop&w=1400&q=85"
            alt="Спортивная ледовая площадка"
        >

        <h2>Почему мне нравится хоккей</h2>

        <p>
            Мне нравится хоккей, потому что каждая игра отличается от предыдущей.
            На льду нужно быстро принимать решения и постоянно следить за ситуацией.
            <strong>Этот спорт учит меня не сдаваться</strong>, даже когда становится трудно.
            Кроме того, тренировки помогают мне становиться сильнее и увереннее.
        </p>

        <h2>Чему учит этот спорт</h2>

        <p>
            Хоккей развивает не только физическую форму, но и характер.
            Игрок учится доверять партнёрам, поддерживать команду и отвечать за свои действия.
            <em>Дисциплина и регулярная работа</em> помогают постепенно улучшать навыки.
            Для меня особенно важно видеть собственный прогресс и ставить новые цели.
        </p>

        <h2>Что делает хоккей особенным</h2>

        <p>
            В хоккее важен вклад каждого игрока, независимо от его позиции.
            За красивым игровым моментом обычно стоят часы тренировок и совместной работы.
            Мне нравится атмосфера команды, энергия соревнований и возможность постоянно развиваться.
            Именно поэтому хоккей остаётся моим любимым занятием.
        </p>

        <h2>Главные качества хоккеиста</h2>

        <ul>
            <li>Дисциплина и ответственность</li>
            <li>Командная работа и взаимопомощь</li>
            <li>Выносливость и физическая подготовка</li>
            <li>Быстрое мышление и концентрация</li>
        </ul>

        <blockquote>
            «Успех — это результат ежедневной работы,
            терпения и желания становиться лучше».
        </blockquote>

        <hr>

        <p>
            Узнать больше об истории и правилах хоккея можно в статье
            <a href="https://ru.wikipedia.org/wiki/Хоккей_с_шайбой"
               target="_blank"
               rel="noopener noreferrer">
                «Хоккей с шайбой» в Википедии
            </a>.
        </p>

        <footer>
            <p><strong>Автор: Emmilina Pungina</strong></p>
            <p>Дата публикации: 4 декабря 2026 года</p>
        </footer>

    </main>

</body>
</html>
