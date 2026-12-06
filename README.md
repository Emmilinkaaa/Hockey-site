
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="RINKHER — хоккейная экипировка, созданная для девушек и женщин.">
    <title>RINKHER — Hockey Made for Her</title>

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <style>
        :root {
            --pink: #e5006a;
            --purple: #532583;
            --turquoise: #83cde2;
            --dark: #17131d;
            --light: #f8f6fa;
            --white: #ffffff;
            --muted: #77717e;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: "DM Sans", sans-serif;
            background: var(--light);
            color: var(--dark);
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        button {
            font: inherit;
            cursor: pointer;
        }

        img {
            display: block;
            width: 100%;
        }

        .container {
            width: min(1180px, 90%);
            margin: 0 auto;
        }

        /* HEADER */

        header {
            background: var(--white);
            position: sticky;
            top: 0;
            z-index: 100;
            border-bottom: 1px solid #eeeaf1;
        }

        .navbar {
            min-height: 78px;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .logo {
            font-family: "Manrope", sans-serif;
            font-size: 27px;
            font-weight: 800;
            letter-spacing: -1.5px;
        }

        .logo span {
            color: var(--pink);
        }

        .nav-links {
            display: flex;
            align-items: center;
            gap: 34px;
            list-style: none;
        }

        .nav-links a {
            font-size: 13px;
            font-weight: 700;
            transition: color .25s;
        }

        .nav-links a:hover {
            color: var(--pink);
        }

        .header-right {
            display: flex;
            align-items: center;
            gap: 18px;
        }

        .cart {
            background: var(--dark);
            color: white;
            border: none;
            border-radius: 30px;
            padding: 11px 17px;
            font-size: 12px;
            font-weight: 700;
        }

        .menu-toggle {
            display: none;
            background: none;
            border: none;
            font-size: 27px;
        }

        /* HERO */

        .hero {
            min-height: 610px;
            background:
                linear-gradient(90deg, rgba(18, 12, 25, .88), rgba(18, 12, 25, .15)),
                url("https://images.unsplash.com/photo-1580748141549-71748dbe0fbb?auto=format&fit=crop&w=2000&q=90") center/cover;
            color: white;
            display: flex;
            align-items: center;
        }

        .hero-content {
            max-width: 650px;
            padding: 100px 0;
        }

        .eyebrow {
            color: var(--turquoise);
            text-transform: uppercase;
            font-size: 12px;
            font-weight: 800;
            letter-spacing: 3px;
            margin-bottom: 22px;
        }

        .hero h1 {
            font-family: "Manrope", sans-serif;
            font-size: clamp(46px, 7vw, 82px);
            line-height: .98;
            letter-spacing: -4px;
            margin-bottom: 25px;
        }

        .hero h1 span {
            color: var(--turquoise);
        }

        .hero p {
            max-width: 460px;
            color: #e7e2eb;
            font-size: 16px;
            line-height: 1.8;
            margin-bottom: 35px;
        }

        .button {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            background: var(--pink);
            color: white;
            border: none;
            padding: 16px 27px;
            border-radius: 4px;
            font-size: 12px;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: .25s;
        }

        .button:hover {
            background: var(--purple);
            transform: translateY(-3px);
        }

        .hero-note {
            margin-top: 55px;
            font-size: 11px;
            letter-spacing: 2px;
            color: #d4cfda;
        }

        /* SECTION HEADINGS */

        .section {
            padding: 100px 0;
        }

        .section-heading {
            display: flex;
            justify-content: space-between;
            align-items: end;
            gap: 25px;
            margin-bottom: 42px;
        }

        .section-label {
            color: var(--pink);
            text-transform: uppercase;
            font-size: 11px;
            font-weight: 800;
            letter-spacing: 2px;
            margin-bottom: 12px;
        }

        .section-heading h2 {
            font-family: "Manrope", sans-serif;
            font-size: clamp(30px, 4vw, 45px);
            line-height: 1.1;
            letter-spacing: -1.8px;
        }

        .section-heading p {
            max-width: 350px;
            color: var(--muted);
            font-size: 14px;
            line-height: 1.7;
        }

        /* CATEGORIES */

        .categories {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 18px;
        }

        .category-card {
            position: relative;
            min-height: 310px;
            overflow: hidden;
            background: var(--purple);
            color: white;
        }

        .category-card img {
            height: 310px;
            object-fit: cover;
            transition: transform .5s;
        }

        .category-card:hover img {
            transform: scale(1.06);
        }

        .category-card::after {
            content: "";
            position: absolute;
            inset: 0;
            background: linear-gradient(transparent 35%, rgba(15, 10, 20, .85));
        }

        .category-info {
            position: absolute;
            z-index: 2;
            left: 20px;
            bottom: 22px;
        }

        .category-info h3 {
            font-size: 19px;
            margin-bottom: 5px;
        }

        .category-info span {
            font-size: 11px;
            color: var(--turquoise);
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        /* PRODUCTS */

        .products-section {
            background: #f0edf4;
        }

        .products {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 25px;
        }

        .product-card {
            background: white;
            padding-bottom: 23px;
            transition: transform .3s, box-shadow .3s;
        }

        .product-card:hover {
            transform: translateY(-6px);
            box-shadow: 0 15px 35px rgba(40, 20, 55, .09);
        }

        .product-image {
            height: 270px;
            background: #eae5ef;
            overflow: hidden;
        }

        .product-image img {
            height: 100%;
            object-fit: cover;
            transition: transform .4s;
        }

        .product-card:hover .product-image img {
            transform: scale(1.05);
        }

        .product-info {
            padding: 20px 20px 0;
        }

        .product-tag {
            color: var(--pink);
            font-size: 10px;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 1.5px;
        }

        .product-info h3 {
            font-size: 17px;
            margin: 9px 0;
        }

        .product-description {
            color: var(--muted);
            font-size: 12px;
            margin-bottom: 18px;
        }

        .product-bottom {
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .price {
            font-size: 18px;
            font-weight: 800;
        }

        .add-button {
            background: var(--purple);
            color: white;
            border: none;
            padding: 11px 14px;
            font-size: 11px;
            font-weight: 700;
            transition: .2s;
        }

        .add-button:hover {
            background: var(--pink);
        }

        /* BRAND STORY */

        .story {
            display: grid;
            grid-template-columns: 1fr 1fr;
            align-items: center;
            gap: 70px;
        }

        .story-image {
            position: relative;
        }

        .story-image img {
            height: 490px;
            object-fit: cover;
        }

        .story-stamp {
            position: absolute;
            right: -20px;
            bottom: 25px;
            background: var(--pink);
            color: white;
            padding: 24px;
            font-family: "Manrope", sans-serif;
            font-size: 18px;
            font-weight: 800;
            line-height: 1.2;
        }

        .story-text h2 {
            font-family: "Manrope", sans-serif;
            font-size: clamp(34px, 4vw, 48px);
            line-height: 1.1;
            letter-spacing: -2px;
            margin-bottom: 24px;
        }

        .story-text h2 span {
            color: var(--pink);
        }

        .story-text p {
            color: var(--muted);
            line-height: 1.9;
            font-size: 14px;
            margin-bottom: 18px;
        }

        .story-signature {
            margin-top: 28px;
            color: var(--purple);
            font-weight: 800;
            letter-spacing: 2px;
            font-size: 12px;
        }

        /* BENEFITS */

        .benefits-section {
            background: var(--dark);
            color: white;
        }

        .benefits-section .section-heading p {
            color: #b8b0c1;
        }

        .benefits {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 35px;
        }

        .benefit {
            border-top: 2px solid var(--pink);
            padding-top: 25px;
        }

        .benefit-number {
            color: var(--turquoise);
            font-size: 12px;
            font-weight: 800;
            letter-spacing: 2px;
        }

        .benefit h3 {
            font-family: "Manrope", sans-serif;
            font-size: 21px;
            margin: 18px 0 12px;
        }

        .benefit p {
            color: #b8b0c1;
            font-size: 13px;
            line-height: 1.8;
        }

        /* FINAL CTA */

        .cta {
            padding: 95px 20px;
            text-align: center;
            background: var(--turquoise);
        }

        .cta h2 {
            font-family: "Manrope", sans-serif;
            font-size: clamp(35px, 5vw, 57px);
            letter-spacing: -2px;
            margin-bottom: 18px;
        }

        .cta p {
            color: #33464e;
            margin-bottom: 30px;
            font-size: 15px;
        }

        .cta .button {
            background: var(--dark);
        }

        .cta .button:hover {
            background: var(--pink);
        }

        /* FOOTER */

        footer {
            background: #110e15;
            color: white;
            padding: 55px 0 25px;
        }

        .footer-content {
            display: flex;
            justify-content: space-between;
            gap: 40px;
            padding-bottom: 40px;
        }

        .footer-brand p {
            color: #a9a1b0;
            font-size: 13px;
            line-height: 1.8;
            max-width: 280px;
            margin-top: 15px;
        }

        .footer-links h4 {
            margin-bottom: 17px;
            font-size: 13px;
        }

        .footer-links a {
            display: block;
            color: #a9a1b0;
            font-size: 12px;
            margin-bottom: 12px;
        }

        .footer-links a:hover {
            color: var(--turquoise);
        }

        .copyright {
            border-top: 1px solid #352d3b;
            padding-top: 22px;
            color: #817888;
            font-size: 11px;
            display: flex;
            justify-content: space-between;
            gap: 15px;
        }

        .toast {
            position: fixed;
            right: 25px;
            bottom: 25px;
            background: var(--dark);
            color: white;
            padding: 15px 22px;
            font-size: 13px;
            z-index: 200;
            opacity: 0;
            transform: translateY(15px);
            transition: .3s;
            pointer-events: none;
        }

        .toast.show {
            opacity: 1;
            transform: translateY(0);
        }

        /* TABLET */

        @media (max-width: 900px) {
            .nav-links {
                gap: 17px;
            }

            .categories {
                grid-template-columns: repeat(2, 1fr);
            }

            .story {
                gap: 35px;
            }

            .products {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        /* MOBILE */

        @media (max-width: 650px) {
            .navbar {
                min-height: 68px;
            }

            .menu-toggle {
                display: block;
            }

            .nav-links {
                display: none;
                position: absolute;
                top: 68px;
                left: 0;
                width: 100%;
                padding: 25px 5%;
                background: white;
                flex-direction: column;
                align-items: flex-start;
                gap: 22px;
                box-shadow: 0 10px 15px rgba(0,0,0,.08);
            }

            .nav-links.active {
                display: flex;
            }

            .header-right {
                gap: 12px;
            }

            .hero {
                min-height: 570px;
                background-position: 58% center;
            }

            .hero-content {
                padding: 75px 0;
            }

            .hero h1 {
                letter-spacing: -2px;
            }

            .section {
                padding: 70px 0;
            }

            .section-heading {
                display: block;
            }

            .section-heading p {
                margin-top: 15px;
            }

            .categories {
                gap: 12px;
            }

            .category-card,
            .category-card img {
                min-height: 230px;
                height: 230px;
            }

            .category-info {
                left: 13px;
                bottom: 15px;
            }

            .category-info h3 {
                font-size: 15px;
            }

            .products {
                grid-template-columns: 1fr;
            }

            .product-image {
                height: 290px;
            }

            .story {
                grid-template-columns: 1fr;
            }

            .story-image img {
                height: 350px;
            }

            .story-stamp {
                right: 0;
            }

            .benefits {
                grid-template-columns: 1fr;
                gap: 30px;
            }

            .footer-content {
                flex-direction: column;
                gap: 30px;
            }

            .copyright {
                flex-direction: column;
            }
        }

        @media (max-width: 380px) {
            .categories {
                grid-template-columns: 1fr;
            }

            .category-card,
            .category-card img {
                height: 280px;
            }

            .cart {
                padding: 9px 12px;
            }
        }
    </style>
</head>

<body>

    <!-- HEADER -->
    <header>
        <div class="container navbar">
            <a href="#home" class="logo">RINK<span>HER.</span></a>

            <nav>
                <ul class="nav-links" id="navLinks">
                    <li><a href="#home">Главная</a></li>
                    <li><a href="#categories">Каталог</a></li>
                    <li><a href="#products">Популярное</a></li>
                    <li><a href="#about">О бренде</a></li>
                </ul>
            </nav>

            <div class="header-right">
                <button class="cart" id="cartButton">
                    Корзина (<span id="cartCount">0</span>)
                </button>
                <button class="menu-toggle" id="menuToggle" aria-label="Открыть меню">
                    ☰
                </button>
            </div>
        </div>
    </header>

    <main>

        <!-- SCREEN 1: HERO -->
        <section class="hero" id="home">
            <div class="container">
                <div class="hero-content">
                    <div class="eyebrow">Hockey made for her</div>

                    <h1>OWN YOUR<br><span>GAME.</span></h1>

                    <p>
                        Хоккей — это не просто игра. Это характер, скорость
                        и уверенность. Открой экипировку, созданную с учётом
                        потребностей девушек и женщин на льду.
                    </p>

                    <a href="#categories" class="button">Исследовать коллекцию →</a>

                    <div class="hero-note">
                        PERFORMANCE · STYLE · CONFIDENCE
                    </div>
                </div>
            </div>
        </section>

        <!-- SCREEN 2: CATEGORIES -->
        <section class="section" id="categories">
            <div class="container">

                <div class="section-heading">
                    <div>
                        <div class="section-label">Find your equipment</div>
                        <h2>Твоя игра. Твой выбор.</h2>
                    </div>
                    <p>
                        Всё необходимое для уверенной игры —
                        от первой тренировки до большого матча.
                    </p>
                </div>

                <div class="categories">

                    <a href="#products" class="category-card">
                        <img src="https://images.unsplash.com/photo-1580748141549-71748dbe0fbb?auto=format&fit=crop&w=700&q=85" alt="Хоккейная экипировка">
                        <div class="category-info">
                            <h3>Экипировка</h3>
                            <span>01 — Explore →</span>
                        </div>
                    </a>

                    <a href="#products" class="category-card">
                        <img src="https://images.unsplash.com/photo-1515703407324-5f753afd8be8?auto=format&fit=crop&w=700&q=85" alt="Спортивная экипировка">
                        <div class="category-info">
                            <h3>Одежда</h3>
                            <span>02 — Explore →</span>
                        </div>
                    </a>

                    <a href="#products" class="category-card">
                        <img src="https://images.unsplash.com/photo-1517649763962-0c623066013b?auto=format&fit=crop&w=700&q=85" alt="Спортивные аксессуары">
                        <div class="category-info">
                            <h3>Аксессуары</h3>
                            <span>03 — Explore →</span>
                        </div>
                    </a>

                    <a href="#products" class="category-card">
                        <img src="https://images.unsplash.com/photo-1546519638-68e109498ffc?auto=format&fit=crop&w=700&q=85" alt="Спортивная тренировка">
                        <div class="category-info">
                            <h3>Тренировки</h3>
                            <span>04 — Explore →</span>
                        </div>
                    </a>

                </div>
            </div>
        </section>

        <!-- SCREEN 3: PRODUCTS -->
        <section class="section products-section" id="products">
            <div class="container">

                <div class="section-heading">
                    <div>
                        <div class="section-label">Selected for you</div>
                        <h2>Выбор игроков.</h2>
                    </div>
                    <p>
                        Подборка товаров для тех, кто хочет
                        чувствовать себя уверенно на каждом сантиметре льда.
                    </p>
                </div>

                <div class="products">

                    <article class="product-card">
                        <div class="product-image">
                            <img src="https://images.unsplash.com/photo-1580748141549-71748dbe0fbb?auto=format&fit=crop&w=800&q=85" alt="Хоккейная экипировка">
                        </div>
                        <div class="product-info">
                            <div class="product-tag">Performance</div>
                            <h3>Pro Hockey Set</h3>
                            <p class="product-description">Экипировка для интенсивных тренировок.</p>
                            <div class="product-bottom">
                                <div class="price">CA$ 189</div>
                                <button class="add-button">Добавить +</button>
                            </div>
                        </div>
                    </article>

                    <article class="product-card">
                        <div class="product-image">
                            <img src="https://images.unsplash.com/photo-1515703407324-5f753afd8be8?auto=format&fit=crop&w=800&q=85" alt="Спортивная одежда">
                        </div>
                        <div class="product-info">
                            <div class="product-tag">Everyday</div>
                            <h3>RINKHER Training Wear</h3>
                            <p class="product-description">Комфортная одежда для подготовки к игре.</p>
                            <div class="product-bottom">
                                <div class="price">CA$ 79</div>
                                <button class="add-button">Добавить +</button>
                            </div>
                        </div>
                    </article>

                    <article class="product-card">
                        <div class="product-image">
                            <img src="https://images.unsplash.com/photo-1517649763962-0c623066013b?auto=format&fit=crop&w=800&q=85" alt="Спортивные аксессуары">
                        </div>
                        <div class="product-info">
                            <div class="product-tag">Accessories</div>
                            <h3>Essential Sport Bag</h3>
                            <p class="product-description">Вместительная сумка для хоккейных аксессуаров.</p>
                            <div class="product-bottom">
                                <div class="price">CA$ 65</div>
                                <button class="add-button">Добавить +</button>
                            </div>
                        </div>
                    </article>

                </div>
            </div>
        </section>

        <!-- SCREEN 4: ABOUT -->
        <section class="section" id="about">
            <div class="container story">

                <div class="story-image">
                    <img src="https://images.unsplash.com/photo-1580748141549-71748dbe0fbb?auto=format&fit=crop&w=1000&q=85" alt="Женский хоккей">
                    <div class="story-stamp">STRONGER<br>TOGETHER.</div>
                </div>

                <div class="story-text">
                    <div class="section-label">More than equipment</div>

                    <h2>Создано для тех,<br>кто <span>играет по-своему.</span></h2>

                    <p>
                        RINKHER — концепция магазина, который ставит
                        женский хоккей в центр внимания. Мы верим,
                        что каждая спортсменка заслуживает экипировку,
                        которая отвечает её потребностям и помогает
                        раскрыть свой потенциал.
                    </p>

                    <p>
                        Наша философия проста: не нужно выбирать
                        между комфортом, функциональностью и стилем.
                        На льду важны твои навыки, характер и желание
                        становиться лучше каждый день.
                    </p>

                    <div class="story-signature">THIS IS YOUR GAME. THIS IS RINKHER.</div>
                </div>

            </div>
        </section>

        <!-- SCREEN 5: BENEFITS -->
        <section class="section benefits-section">
            <div class="container">

                <div class="section-heading">
                    <div>
                        <div class="section-label">Why RINKHER</div>
                        <h2>Больше, чем просто магазин.</h2>
                    </div>
                    <p>
                        Мы хотим, чтобы каждая хоккеистка
                        чувствовала поддержку на своём пути.
                    </p>
                </div>

                <div class="benefits">

                    <article class="benefit">
                        <div class="benefit-number">01 / COMFORT</div>
                        <h3>Комфорт в движении</h3>
                        <p>
                            Удобство и функциональность —
                            важная часть экипировки для активной игры
                            и ежедневных тренировок.
                        </p>
                    </article>

                    <article class="benefit">
                        <div class="benefit-number">02 / IDENTITY</div>
                        <h3>Женский хоккей</h3>
                        <p>
                            Бренд, который вдохновлён девушками,
                            их спортивными целями и любовью к хоккею.
                        </p>
                    </article>

                    <article class="benefit">
                        <div class="benefit-number">03 / COMMUNITY</div>
                        <h3>Сила сообщества</h3>
                        <p>
                            Хоккей объединяет. Мы поддерживаем
                            идею сообщества, в котором каждая
                            спортсменка может расти.
                        </p>
                    </article>

                </div>
            </div>
        </section>

        <!-- SCREEN 6: CALL TO ACTION -->
        <section class="cta">
            <div class="container">
                <div class="section-label">Your next chapter starts here</div>
                <h2>READY TO OWN YOUR GAME?</h2>
                <p>Твой лёд. Твои правила. Твоя история.</p>
                <a href="#products" class="button">Найти свою экипировку →</a>
            </div>
        </section>

    </main>

    <!-- FOOTER -->
    <footer>
        <div class="container">

            <div class="footer-content">

                <div class="footer-brand">
                    <a href="#home" class="logo">RINK<span>HER.</span></a>
                    <p>
                        Hockey made for her.
                        Создано для девушек, которые живут хоккеем
                        и стремятся к большему.
                    </p>
                </div>

                <div class="footer-links">
                    <h4>Навигация</h4>
                    <a href="#home">Главная</a>
                    <a href="#categories">Каталог</a>
                    <a href="#products">Популярное</a>
                    <a href="#about">О бренде</a>
                </div>

                <div class="footer-links">
                    <h4>Информация</h4>
                    <a href="#about">Наша философия</a>
                    <a href="#categories">Коллекции</a>
                    <a href="#home">Вернуться наверх ↑</a>
                </div>

            </div>

            <div class="copyright">
                <span>© 2026 RINKHER. учебный проект.</span>
                <span>Designed with passion for hockey.</span>
            </div>

        </div>
    </footer>

    <div class="toast" id="toast">Товар добавлен в корзину!</div>

    <script>
        // Mobile navigation
        const menuToggle = document.getElementById("menuToggle");
        const navLinks = document.getElementById("navLinks");

        menuToggle.addEventListener("click", function () {
            navLinks.classList.toggle("active");
        });

        // Close menu after clicking a link
        document.querySelectorAll(".nav-links a").forEach(function (link) {
            link.addEventListener("click", function () {
                navLinks.classList.remove("active");
            });
        });

        // Shopping cart counter
        let cartCount = 0;

        const cartCountElement = document.getElementById("cartCount");
        const toast = document.getElementById("toast");

        document.querySelectorAll(".add-button").forEach(function (button) {
            button.addEventListener("click", function () {
                cartCount++;

                cartCountElement.textContent = cartCount;

                toast.classList.add("show");

                setTimeout(function () {
                    toast.classList.remove("show");
                }, 1800);
            });
        });

        // Cart button
        document.getElementById("cartButton").addEventListener("click", function () {
            alert("В вашей корзине товаров: " + cartCount);
        });
    </script>

</body>
</html>

