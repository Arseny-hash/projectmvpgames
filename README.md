<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Project MVP Games | Neon Universe</title>
    <style>
        /* Базовые стили для ультра-неоновой темы */
        body {
            background-color: #030712; /* Глубокий, почти черный космический фон */
            color: #ffffff;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            margin: 0;
            padding: 0;
            -webkit-tap-highlight-color: transparent;
        }

        /* Светящаяся неоновая шапка */
        header {
            background-color: #0b1329;
            border-bottom: 3px solid #00d2ff;
            padding: 18px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 0 25px rgba(0, 210, 255, 0.35), inset 0 0 15px rgba(0, 210, 255, 0.1);
        }

        .logo {
            font-size: 24px;
            font-weight: 900;
            text-transform: uppercase;
            letter-spacing: 2px;
            color: #ffffff;
            text-shadow: 0 0 10px rgba(255, 255, 255, 0.3);
        }

        .logo span {
            color: #00d2ff; /* Электрический ярко-синий неоновый */
            text-shadow: 0 0 12px #00d2ff, 0 0 25px #00d2ff;
        }

        nav a {
            color: #94a3b8;
            text-decoration: none;
            font-size: 14px;
            font-weight: 700;
            text-transform: uppercase;
            margin-left: 20px;
            transition: all 0.3s ease;
        }

        nav a:hover {
            color: #00d2ff;
            text-shadow: 0 0 10px #00d2ff;
        }

        /* Главный контейнер */
        .container {
            max-width: 1200px;
            margin: 40px auto;
            padding: 0 15px;
        }

        h2 {
            font-size: 26px;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            margin-bottom: 35px;
            color: #ffffff;
            display: flex;
            align-items: center;
            gap: 12px;
            text-shadow: 0 0 10px rgba(0, 210, 255, 0.2);
        }

        h2::before {
            content: '';
            display: inline-block;
            width: 6px;
            height: 26px;
            background: #00d2ff;
            box-shadow: 0 0 15px #00d2ff, 0 0 30px #00d2ff;
            border-radius: 4px;
        }

        /* Сетка видео-карт */
        .games-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 30px;
        }

        @media (min-width: 640px) {
            .games-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (min-width: 1024px) {
            .games-grid {
                grid-template-columns: repeat(3, 1fr);
            }
        }

        /* Неоновая игровая карточка */
        .game-card {
            background-color: #0b1329;
            border-radius: 18px;
            overflow: hidden;
            border: 2px solid #1e293b;
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.5);
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        .game-card:hover {
            transform: translateY(-8px);
            border-color: #00d2ff;
            box-shadow: 0 0 20px rgba(0, 210, 255, 0.3), 0 10px 30px rgba(0, 0, 0, 0.6);
        }

        /* Бесшовный чистый видео-плеер без лишних кнопок YouTube */
        .video-container {
            position: relative;
            padding-bottom: 56.25%;
            height: 0;
            background: #000;
            border-bottom: 2px solid #1e293b;
            transition: border-color 0.4s;
        }

        .game-card:hover .video-container {
            border-color: #00d2ff;
        }

        .video-container iframe {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            border: none;
        }

        /* Панель с названием под плеером */
        .game-title-bar {
            padding: 18px 20px;
            background: linear-gradient(to top, #060b18, #0b1329);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .game-title {
            font-size: 18px;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            color: #ffffff;
        }

        .game-genre {
            font-size: 11px;
            background: rgba(0, 210, 255, 0.1);
            color: #00d2ff;
            padding: 5px 10px;
            border-radius: 8px;
            border: 1px solid rgba(0, 210, 255, 0.3);
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            box-shadow: inset 0 0 5px rgba(0, 210, 255, 0.2);
        }

        /* Подвал */
        footer {
            text-align: center;
            padding: 35px;
            margin-top: 80px;
            color: #475569;
            font-size: 13px;
            border-top: 1px solid #1e293b;
            background-color: #060b18;
            letter-spacing: 1px;
        }
    </style>
</head>
<body>

    <!-- Шапка сайта -->
    <header>
        <div class="logo">Project <span>MVP</span> Games</div>
        <nav>
            <a href="#">Главная</a>
            <a href="#">Шутеры</a>
        </nav>
    </header>

    <!-- Основной контент -->
    <div class="container">
        <h2>🔥 Лучшие Мировые Шутеры</h2>
        
        <div class="games-grid">

            <!-- Игра 1: Сталкер 2 -->
            <div class="game-card">
                <div class="video-container">
                    <iframe src="https://www.youtube.com/embed/SjSHeE44Nf4?modestbranding=1&rel=0&showinfo=0" allowfullscreen></iframe>
                </div>
                <div class="game-title-bar">
                    <div class="game-title">S.T.A.L.K.E.R. 2</div>
                    <span class="game-genre">Survival FPS</span>
                </div>
            </div>

            <!-- Игра 2: Battlefield -->
            <div class="game-card">
                <div class="video-container">
                    <iframe src="https://www.youtube.com/embed/WomvGvCH_L4?modestbranding=1&rel=0&showinfo=0" allowfullscreen></iframe>
                </div>
                <div class="game-title-bar">
                    <div class="game-title">Battlefield</div>
                    <span class="game-genre">Военный FPS</span>
                </div>
            </div>

            <!-- Игра 3: Cyberpunk 2077 -->
            <div class="game-card">
                <div class="video-container">
                    <iframe src="https://www.youtube.com/embed/X9itUHe719A?modestbranding=1&rel=0&showinfo=0" allowfullscreen></iframe>
                </div>
                <div class="game-title-bar">
                    <div class="game-title">Cyberpunk 2077</div>
                    <span class="game-genre">Action RPG</span>
                </div>
            </div>

            <!-- Игра 4: Call of Duty -->
            <div class="game-card">
                <div class="video-container">
                    <iframe src="https://www.youtube.com/embed/pS9v6wHclN4?modestbranding=1&rel=0&showinfo=0" allowfullscreen></iframe>
                </div>
                <div class="game-title-bar">
                    <div class="game-title">Call of Duty</div>
                    <span class="game-genre">Экшен Шутер</span>
                </div>
            </div>

            <!-- Игра 5: Doom Eternal -->
            <div class="game-card">
                <div class="video-container">
                    <iframe src="https://www.youtube.com/embed/2HOXL63SclM?modestbranding=1&rel=0&showinfo=0" allowfullscreen></iframe>
                </div>
                <div class="game-title-bar">
                    <div class="game-title">DOOM Eternal</div>
                    <span class="game-genre">Мясной FPS</span>
                </div>
            </div>

            <!-- Игра 6: Apex Legends -->
            <div class="game-card">
                <div class="video-container">
                    <iframe src="https://www.youtube.com/embed/57Aco_G8V3c?modestbranding=1&rel=0&showinfo=0" allowfullscreen></iframe>
                </div>
                <div class="game-title-bar">
                    <div class="game-title">Apex Legends</div>
                    <span class="game-genre">Battle Royale</span>
                </div>
            </div>

        </div>
    </div>

    <!-- Подвал -->
    <footer>
        &copy; 2026 PROJECT MVP GAMES • projectmvpgames.com
    </footer>

</body>
</html>
