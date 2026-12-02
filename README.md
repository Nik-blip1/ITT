* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: 'Manrope', sans-serif;
    background: #10131d;
    color: #f5f6fa;
    line-height: 1.6;
}

.container {
    width: 90%;
    max-width: 1150px;
    margin: auto;
}

.header {
    background: #151927;
    padding: 20px 0;
    position: sticky;
    top: 0;
    z-index: 10;
}

.nav {
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.logo {
    font-size: 30px;
    font-weight: 800;
    color: white;
    text-decoration: none;
}

.logo span, h1 span, h2 span {
    color: #b6f36b;
}

nav {
    display: flex;
    gap: 30px;
}

nav a {
    color: #c4c8d4;
    text-decoration: none;
    transition: 0.3s;
}

nav a:hover {
    color: #b6f36b;
}

.menu-btn {
    display: none;
    background: none;
    border: none;
    color: white;
    font-size: 28px;
    cursor: pointer;
}

.hero {
    padding: 100px 0;
    background: radial-gradient(circle at 80% 30%, #28335b, #10131d 60%);
}

.hero-content {
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center;
    gap: 50px;
}

.tag {
    color: #b6f36b;
    font-size: 12px;
    font-weight: 800;
    letter-spacing: 3px;
    margin-bottom: 20px;
}

h1 {
    font-size: clamp(45px, 7vw, 75px);
    line-height: 1.1;
    margin-bottom: 25px;
}

.hero-description {
    color: #b9bfce;
    font-size: 17px;
    margin-bottom: 35px;
    max-width: 500px;
}

.hero-image img {
    width: 100%;
    border-radius: 25px;
    box-shadow: 0 20px 60px #0008;
}

.button {
    display: inline-block;
    background: #b6f36b;
    color: #111827;
    padding: 14px 25px;
    border-radius: 10px;
    text-decoration: none;
    font-weight: 800;
    transition: 0.3s;
}

.button:hover {
    transform: translateY(-4px);
    background: #c8ff85;
}

.section {
    padding: 90px 0;
}

h2 {
    font-size: clamp(30px, 5vw, 45px);
    margin-bottom: 25px;
}

.section-text {
    max-width: 800px;
    color: #b9bfce;
    font-size: 17px;
}

.directions {
    background: #151927;
}

.cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    margin-top: 40px;
}

.card {
    background: #202638;
    border-radius: 18px;
    overflow: hidden;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-8px);
}

.card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
}

.card-content {
    padding: 23px;
}

.card h3 {
    font-size: 20px;
    margin-bottom: 10px;
}

.card p {
    color: #b9bfce;
    font-size: 14px;
}

.future-content {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 50px;
    align-items: center;
}

.future-content p:not(.tag) {
    color: #b9bfce;
}

.future-content img {
    width: 100%;
    border-radius: 20px;
}

.facts {
    background: #151927;
}

.fact-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    margin-top: 35px;
}

.fact {
    background: #202638;
    padding: 30px;
    border-radius: 15px;
}

.fact strong {
    color: #b6f36b;
    font-size: 35px;
}

.fact p {
    color: #c4c8d4;
    margin-top: 10px;
}

.start-box {
    text-align: center;
    background: linear-gradient(120deg, #26355b, #24203e);
    padding: 60px 25px;
    border-radius: 25px;
}

.start-box p:not(.tag) {
    color: #c4c8d4;
    margin-bottom: 25px;
}

footer {
    background: #0b0e16;
    padding: 30px 0;
}

.footer-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 20px;
}

.footer-content p {
    color: #9299aa;
    font-size: 13px;
}

@media (max-width: 800px) {
    .hero-content,
    .future-content {
        grid-template-columns: 1fr;
    }

    .cards {
        grid-template-columns: repeat(2, 1fr);
    }

    .fact-grid {
        grid-template-columns: 1fr;
    }

    .menu-btn {
        display: block;
    }

    nav {
        display: none;
        position: absolute;
        top: 75px;
10:39
left: 0;
        width: 100%;
        background: #151927;
        padding: 25px;
        flex-direction: column;
        gap: 20px;
    }

    nav.active {
        display: flex;
    }
}

@media (max-width: 550px) {
    .cards {
        grid-template-columns: 1fr;
    }

    .hero {
        padding: 65px 0;
    }

    .section {
        padding: 65px 0;
    }

    .footer-content {
        flex-direction: column;
        text-align: center;
    }
}
10:39


Сегодня

