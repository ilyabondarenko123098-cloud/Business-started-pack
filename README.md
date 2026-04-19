<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Business Starter Pack — 30 шаблонов для бизнеса</title>
<style>
    :root {
        --bg: #f5f5f7;
        --card: #ffffff;
        --text: #111111;
        --muted: #6e6e73;
        --accent: #0071e3;
        --accent-dark: #005bb5;
        --border: #e5e5ea;
        --radius: 18px;
        --shadow-soft: 0 18px 45px rgba(0,0,0,0.06);
    }

    * {
        box-sizing: border-box;
        margin: 0;
        padding: 0;
    }

    body {
        font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text", system-ui, sans-serif;
        background: radial-gradient(circle at top, #ffffff 0, #f5f5f7 45%, #eaeaef 100%);
        color: var(--text);
        line-height: 1.6;
    }

    header {
        padding: 60px 20px 40px;
        text-align: center;
    }

    .badge {
        display: inline-flex;
        align-items: center;
        gap: 8px;
        padding: 6px 14px;
        border-radius: 999px;
        background: rgba(0,0,0,0.04);
        color: var(--muted);
        font-size: 13px;
        margin-bottom: 18px;
    }

    .badge span.dot {
        width: 7px;
        height: 7px;
        border-radius: 50%;
        background: #34c759;
    }

    header h1 {
        font-size: 40px;
        font-weight: 700;
        letter-spacing: -0.03em;
        margin-bottom: 10px;
    }

    header p {
        font-size: 18px;
        color: var(--muted);
        max-width: 520px;
        margin: 0 auto 26px;
    }

    .hero-card {
        max-width: 720px;
        margin: 0 auto;
        background: rgba(255,255,255,0.9);
        border-radius: var(--radius);
        box-shadow: var(--shadow-soft);
        padding: 24px 24px 22px;
        display: flex;
        flex-wrap: wrap;
        align-items: center;
        justify-content: space-between;
        gap: 18px;
        backdrop-filter: blur(18px);
        animation: fadeUp 0.7s ease-out;
    }

    .hero-left {
        flex: 1 1 260px;
        text-align: left;
    }

    .hero-left h2 {
        font-size: 22px;
        margin-bottom: 6px;
    }

    .hero-left p {
        font-size: 15px;
        color: var(--muted);
    }

    .hero-right {
        display: flex;
        flex-direction: column;
        align-items: flex-end;
        gap: 6px;
        flex: 0 0 auto;
    }

    .price-main {
        font-size: 26px;
        font-weight: 600;
    }

    .price-note {
        font-size: 13px;
        color: var(--muted);
    }

    .btn-primary {
        background: var(--accent);
        color: #fff;
        border: none;
        border-radius: 999px;
        padding: 10px 22px;
        font-size: 15px;
        font-weight: 500;
        cursor: pointer;
        display: inline-flex;
        align-items: center;
        gap: 6px;
        box-shadow: 0 10px 25px rgba(0,113,227,0.35);
        transition: background 0.2s ease, transform 0.15s ease, box-shadow 0.2s ease;
    }

    .btn-primary:hover {
        background: var(--accent-dark);
        transform: translateY(-1px);
        box-shadow: 0 14px 30px rgba(0,113,227,0.45);
    }

    .btn-primary:active {
        transform: translateY(0);
        box-shadow: 0 8px 18px rgba(0,113,227,0.3);
    }

    .btn-primary span.arrow {
        font-size: 16px;
    }

    .container {
        max-width: 1100px;
        margin: 0 auto;
        padding: 10px 20px 60px;
    }

    .section {
        margin-top: 50px;
        animation: fadeUp 0.7s ease-out;
    }

    .section h2 {
        font-size: 26px;
        margin-bottom: 10px;
        letter-spacing: -0.02em;
    }

    .section p.lead {
        font-size: 15px;
        color: var(--muted);
        max-width: 620px;
        margin-bottom: 20px;
    }

    .grid-2 {
        display: grid;
        grid-template-columns: 1.2fr 1fr;
        gap: 26px;
        align-items: flex-start;
    }

    .card {
        background: var(--card);
        border-radius: var(--radius);
        padding: 20px 22px;
        box-shadow: var(--shadow-soft);
        border: 1px solid rgba(255,255,255,0.7);
    }

    h3 {
        font-size: 20px;
        margin-bottom: 10px;
    }

    ul {
        list-style: none;
        padding-left: 0;
        font-size: 15px;
        color: var(--muted);
    }

    ul li {
        position: relative;
        padding-left: 18px;
        margin-bottom: 6px;
    }

    ul li::before {
        content: "•";
        position: absolute;
        left: 4px;
        top: 0;
        color: var(--accent);
        font-size: 16px;
    }

    .pill-list {
        display: flex;
        flex-wrap: wrap;
        gap: 8px;
        margin-top: 10px;
    }

    .pill {
        padding: 6px 12px;
        border-radius: 999px;
        background: rgba(0,0,0,0.04);
        font-size: 13px;
        color: var(--muted);
    }

    .features-row {
        display: grid;
        grid-template-columns: repeat(3, minmax(0,1fr));
        gap: 18px;
        margin-top: 18px;
    }

    .feature {
        background: rgba(255,255,255,0.9);
        border-radius: 14px;
        padding: 14px 14px 13px;
        border: 1px solid var(--border);
        font-size: 14px;
    }

    .feature-title {
        font-weight: 600;
        margin-bottom: 4px;
        font-size: 14px;
    }

    .feature-text {
        color: var(--muted);
        font-size: 13px;
    }

    .section-subtitle {
        font-size: 13px;
        text-transform: uppercase;
        letter-spacing: 0.12em;
        color: var(--muted);
        margin-bottom: 6px;
    }

    .testimonials {
        display: grid;
        grid-template-columns: repeat(3, minmax(0,1fr));
        gap: 18px;
        margin-top: 18px;
    }

    .testimonial {
        background: var(--card);
        border-radius: 16px;
        padding: 16px 16px 14px;
        box-shadow: var(--shadow-soft);
        border: 1px solid rgba(255,255,255,0.7);
        font-size: 14px;
    }

    .testimonial-text {
        color: var(--muted);
        margin-bottom: 10px;
    }

    .testimonial-name {
        font-weight: 600;
        font-size: 14px;
    }

    .testimonial-role {
        font-size: 12px;
        color: var(--muted);
    }

    .faq {
        margin-top: 18px;
    }

    .faq-item {
        border-bottom: 1px solid var(--border);
        padding: 10px 0;
    }

    .faq-q {
        font-size: 15px;
        font-weight: 500;
        cursor: pointer;
        display: flex;
        justify-content: space-between;
        align-items: center;
    }

    .faq-a {
        font-size: 14px;
        color: var(--muted);
        margin-top: 6px;
        display: none;
    }

    .faq-item.open .faq-a {
        display: block;
    }

    .faq-toggle {
        font-size: 18px;
        color: var(--muted);
        margin-left: 8px;
    }

    .cta-final {
        text-align: center;
        margin-top: 50px;
    }

    .cta-final p {
        color: var(--muted);
        font-size: 14px;
        margin-top: 8px;
    }

    footer {
        padding: 26px 20px 30px;
        text-align: center;
        font-size: 12px;
        color: var(--muted);
    }

    @keyframes fadeUp {
        from {
            opacity: 0;
            transform: translateY(12px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    @media (max-width: 900px) {
        .grid-2 {
            grid-template-columns: 1fr;
        }
        .features-row {
            grid-template-columns: 1fr 1fr;
        }
        .testimonials {
            grid-template-columns: 1fr 1fr;
        }
    }

    @media (max-width: 640px) {
        header {
            padding-top: 40px;
        }
        header h1 {
            font-size: 30px;
        }
        .hero-card {
            padding: 18px 18px 16px;
        }
        .hero-right {
            align-items: flex-start;
        }
        .features-row {
            grid-template-columns: 1fr;
        }
        .testimonials {
            grid-template-columns: 1fr;
        }
    }
</style>
</head>
<body>

<header>
    <div class="badge">
        <span class="dot"></span>
        <span>Цифровой продукт • можно использовать сразу</span>
    </div>
    <h1>Business Starter Pack</h1>
    <p>30 готовых шаблонов для продаж, маркетинга и управления, которые экономят десятки часов работы.</p>

    <div class="hero-card">
        <div class="hero-left">
            <h2>Все ключевые документы — в одном наборе</h2>
            <p>Коммерческие предложения, скрипты, контент‑планы, инструкции, регламенты и HR‑документы. Просто подставьте свои данные и используйте.</p>
        </div>
        <div class="hero-right">
            <div class="price-main">19&nbsp;$</div>
            <div class="price-note">единовременный платеж • PDF + DOCX</div>
            <button class="btn-primary" onclick="document.getElementById('cta').scrollIntoView({behavior:'smooth'})">
                Получить набор <span class="arrow">→</span>
            </button>
        </div>
    </div>
</header>

<div class="container">

    <section class="section">
        <div class="section-subtitle">Для кого</div>
        <h2>Кому подойдёт этот набор</h2>
        <p class="lead">Если вы работаете с клиентами, сотрудниками или документами — этот набор снимет с вас рутину и поможет выглядеть профессионально.</p>

        <div class="pill-list">
            <div class="pill">Предприниматели</div>
            <div class="pill">Фрилансеры</div>
            <div class="pill">Маркетологи</div>
            <div class="pill">Менеджеры по продажам</div>
            <div class="pill">HR‑специалисты</div>
            <div class="pill">Владельцы малого бизнеса</div>
        </div>
    </section>

    <section class="section">
        <div class="section-subtitle">Состав</div>
        <h2>Что внутри набора</h2>
        <p class="lead">30 шаблонов, разделённых на три блока: продажи, маркетинг и управление/HR. Каждый документ можно адаптировать под любой бизнес.</p>

        <div class="grid-2">
            <div class="card">
                <h3>1. Продажи (10 шаблонов)</h3>
                <ul>
                    <li>Универсальное коммерческое предложение</li>
                    <li>КП для услуг</li>
                    <li>КП для товаров</li>
                    <li>Скрипт холодного звонка</li>
                    <li>Скрипт входящего звонка</li>
                    <li>Скрипт обработки возражений</li>
                    <li>Письмо после встречи</li>
                    <li>Письмо‑напоминание</li>
                    <li>Презентация продукта (структура)</li>
                    <li>Базовый договор‑оферта</li>
                </ul>
            </div>

            <div class="card">
                <h3>2. Маркетинг (10 шаблонов)</h3>
                <ul>
                    <li>Контент‑план на месяц</li>
                    <li>10 шаблонов постов</li>
                    <li>Шаблон лендинга</li>
                    <li>Описание товара</li>
                    <li>Описание услуги</li>
                    <li>Рекламное объявление</li>
                    <li>Бриф на рекламу</li>
                    <li>Анализ конкурентов</li>
                    <li>УТП</li>
                    <li>Customer Journey Map</li>
                </ul>
            </div>
        </div>

        <div class="grid-2" style="margin-top:22px;">
            <div class="card">
                <h3>3. HR и управление (10 шаблонов)</h3>
                <ul>
                    <li>Описание вакансии</li>
                    <li>Welcome‑письмо</li>
                    <li>Инструкция сотруднику</li>
                    <li>KPI‑матрица</li>
                    <li>Отчёт сотрудника</li>
                    <li>План адаптации</li>
                    <li>Служебная записка</li>
                    <li>Внутренний регламент</li>
                    <li>Оценка сотрудника</li>
                    <li>Увольнительное письмо</li>
                </ul>
            </div>

            <div class="card">
                <h3>Как выглядит шаблон</h3>
                <p style="font-size:14px;color:var(--muted);">
                    Каждый документ оформлен в виде:
                </p>
                <ul>
                    <li>готового текста с местами для заполнения</li>
                    <li>структуры документа</li>
                    <li>примеров формулировок</li>
                    <li>рекомендаций по использованию</li>
                </ul>
            </div>
        </div>
    </section>

    <section class="section">
        <div class="section-subtitle">Преимущества</div>
        <h2>Почему это работает</h2>
        <p class="lead">Вы не покупаете «теорию». Вы получаете готовые документы, которые можно использовать в реальной работе уже сегодня.</p>

        <div class="features-row">
            <div class="feature">
                <div class="feature-title">Экономия времени</div>
                <div class="feature-text">Не нужно писать с нуля. Просто подставьте свои данные и отправляйте клиентам или сотрудникам.</div>
            </div>
            <div class="feature">
                <div class="feature-title">Профессиональный вид</div>
                <div class="feature-text">Документы выглядят так, будто их готовило агентство или внутренний юрист/маркетолог.</div>
            </div>
            <div class="feature">
                <div class="feature-title">Гибкость</div>
                <div class="feature-text">Шаблоны подходят под разные ниши: услуги, товары, онлайн‑проекты, локальный бизнес.</div>
            </div>
        </div>
    </section>

    <section class="section">
        <div class="section-subtitle">Отзывы</div>
        <h2>Что говорят пользователи</h2>

        <div class="testimonials">
            <div class="testimonial">
                <div class="testimonial-text">
                    «Я просто взял КП из набора, подставил свои данные и отправил клиенту. Впервые не пришлось сидеть над текстом полдня.»
                </div>
                <div class="testimonial-name">Алексей</div>
                <div class="testimonial-role">владелец небольшого агентства</div>
            </div>
            <div class="testimonial">
                <div class="testimonial-text">
                    «Особенно зашли шаблоны для HR и инструкции. Наконец‑то сотрудники понимают, что и как делать, без бесконечных объяснений.»
                </div>
                <div class="testimonial-name">Марина</div>
                <div class="testimonial-role">HR‑менеджер</div>
            </div>
            <div class="testimonial">
                <div class="testimonial-text">
                    «Для фрилансера это находка: КП, договор, письма — всё в одном месте. Выглядит солидно, клиенты реагируют лучше.»
                </div>
                <div class="testimonial-name">Игорь</div>
                <div class="testimonial-role">фриланс‑маркетолог</div>
            </div>
        </div>
    </section>

    <section class="section">
        <div class="section-subtitle">FAQ</div>
        <h2>Частые вопросы</h2>

        <div class="faq">
            <div class="faq-item">
                <div class="faq-q" onclick="toggleFaq(this)">
                    <span>В каком формате я получу шаблоны?</span>
                    <span class="faq-toggle">+</span>
                </div>
                <div class="faq-a">
                    Вы получаете набор в формате PDF для просмотра и DOCX, чтобы можно было редактировать и адаптировать под свой бизнес.
                </div>
            </div>

            <div class="faq-item">
                <div class="faq-q" onclick="toggleFaq(this)">
                    <span>Подойдёт ли это под мою нишу?</span>
                    <span class="faq-toggle">+</span>
                </div>
                <div class="faq-a">
                    Да. Шаблоны сделаны универсальными: вы подставляете свои услуги, товары, условия и получаете готовый документ.
                </div>
            </div>

            <div class="faq-item">
                <div class="faq-q" onclick="toggleFaq(this)">
                    <span>Нужны ли специальные знания, чтобы пользоваться набором?</span>
                    <span class="faq-toggle">+</span>
                </div>
                <div class="faq-a">
                    Нет. Достаточно базовых навыков работы с текстовыми документами. Внутри есть подсказки и примеры формулировок.
                </div>
            </div>

            <div class="faq-item">
                <div class="faq-q" onclick="toggleFaq(this)">
                    <span>Могу ли я использовать шаблоны для нескольких проектов?</span>
                    <span class="faq-toggle">+</span>
                </div>
                <div class="faq-a">
                    Да, вы можете использовать их для своих проектов и бизнеса столько, сколько нужно.
                </div>
            </div>
        </div>
    </section>

    <section class="section" id="cta">
        <div class="cta-final">
            <h2>Получите все 30 шаблонов одним кликом</h2>
            <p>После оплаты вы сразу получите ссылку на скачивание набора (PDF + DOCX).</p>
            <div style="margin-top:16px;">
                <button class="btn-primary">
                    Оплатить и получить доступ <span class="arrow">→</span>
                </button>
            </div>
            <p style="margin-top:10px;">Цена: 19&nbsp;$ • разовый платеж</p>
        </div>
    </section>

</div>

<footer>
    © 2026 Business Starter Pack. Все права защищены. Контакты: [ваш email / мессенджер]
</footer>

<script>
function toggleFaq(el) {
    const item = el.parentElement;
    const open = item.classList.contains('open');
    document.querySelectorAll('.faq-item').forEach(i => i.classList.remove('open'));
    if (!open) item.classList.add('open');
}
</script>

</body>
</html>
