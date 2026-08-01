<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>INOPES SERVICES - Prova Nuovo Tema</title>

    <!-- Font Google (per i titoli) -->
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@500;700&family=Cormorant+Garamond:ital@0;1&display=swap" rel="stylesheet">

    <style>
        /* ----- RESET E IMPOSTAZIONI GENERALI ----- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Cormorant Garamond', 'Times New Roman', serif;
            background: #f4efe7;
            color: #2c3e2f;
            padding: 20px;
            display: flex;
            justify-content: center;
        }

        /* Contenitore principale LARGATO! */
        .blog-container {
            max-width: 1400px; /* Prima era 1100px. Ora più largo */
            width: 100%;
            background: #fffef7;
            box-shadow: 0 8px 30px rgba(0,0,0,0.03);
            border-radius: 16px;
            padding: 30px;
        }

        /* ----- HEADER (Titolo e descrizione) ----- */
        .blog-header {
            text-align: center;
            border-bottom: 1px solid #d4c3a8;
            padding-bottom: 20px;
            margin-bottom: 30px;
        }

        .blog-title {
            font-family: 'Cinzel', serif;
            font-size: 2.8rem;
            background: linear-gradient(135deg, #8b5a2b, #c49a6c);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            text-shadow: 2px 2px 8px rgba(0,0,0,0.05);
        }

        .blog-description {
            font-style: italic;
            color: #6b3e1c;
            margin-top: -10px;
            border-top: 1px solid #d4c3a8;
            border-bottom: 1px solid #d4c3a8;
            padding: 10px 0;
        }

        /* ----- MENU DI NAVIGAZIONE (simulato) ----- */
        .blog-menu {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin: 20px 0 30px 0;
            flex-wrap: wrap;
        }

        .blog-menu a {
            font-family: 'Cinzel', serif;
            color: #8b5a2b;
            text-decoration: none;
            font-weight: 500;
            padding: 8px 12px;
            border-radius: 30px;
            transition: background 0.2s;
        }

        .blog-menu a:hover {
            background: #f4efe7;
        }

        /* ----- LAYOUT: POST + SIDEBAR (con nuovo bilanciamento) ----- */
        .blog-main {
            display: flex;
            gap: 40px; /* Prima era 30px. Ora più spazio tra colonne */
            flex-wrap: wrap;
        }

        .blog-posts {
            flex: 3; /* Prima era 2. Ora i post occupano più spazio */
            min-width: 300px;
        }

        .blog-sidebar {
            flex: 1;
            min-width: 200px;
            max-width: 280px; /* Prima era 320px. Ora la sidebar è più stretta */
            background: #f9f3e8;
            padding: 20px;
            border-radius: 16px;
            border: 1px solid #e2d6c6;
            height: fit-content;
        }

        /* ----- POST (esattamente come nel tuo blog) ----- */
        .post {
            background: #fffef7;
            border-radius: 12px;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.02);
            padding: 25px 30px;
            margin-bottom: 30px;
            border-left: 6px solid #c49a6c;
        }

        .post-title {
            font-family: 'Cinzel', serif;
            font-size: 1.5rem;
            color: #6b3e1c;
            text-align: center;
            margin-bottom: 15px;
        }

        .post-title a {
            color: #6b3e1c;
            text-decoration: none;
        }

        .post-title a:hover {
            text-decoration: underline;
        }

        .post-body {
            font-size: 1.1rem;
            line-height: 1.6;
        }

        .post-body blockquote {
            font-size: 1.2rem;
            background: #f9f3e8;
            border-left: 5px solid #b8860b;
            padding: 12px 24px;
            margin: 20px 0;
            font-style: italic;
        }

        .post-footer {
            margin-top: 20px;
            border-top: 1px solid #e2d6c6;
            padding-top: 15px;
            text-align: center;
        }

        .post-footer a {
            color: #8b5a2b;
            text-decoration: none;
            font-weight: bold;
        }

        .post-footer a:hover {
            text-decoration: underline;
        }

        /* ----- IMMAGINI PIÙ GRANDI NEI POST ----- */
        .post-body img {
            max-width: 100%;
            height: auto;
            border-radius: 12px;
            display: block;
            margin: 20px auto;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
        }

        /* ----- CORNICE VIDEO (come nel tuo blog) ----- */
        .video-frame {
            width: 8cm;
            height: 5cm;
            margin: 20px auto;
            border: 1px solid #c49a6c;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 2px 6px rgba(0,0,0,0.1);
            background: #d4c3a8;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #6b3e1c;
            font-size: 0.9rem;
        }

        /* ----- SIDEBAR (widget) ----- */
        .sidebar-widget {
            margin-bottom: 25px;
        }

        .sidebar-widget-title {
            font-family: 'Cinzel', serif;
            color: #8b5a2b;
            font-size: 1.1rem;
            border-bottom: 1px solid #d4c3a8;
            padding-bottom: 8px;
            margin-bottom: 12px;
        }

        .sidebar-widget a {
            color: #6b3e1c;
            text-decoration: none;
            display: block;
            padding: 5px 0;
            transition: color 0.2s;
        }

        .sidebar-widget a:hover {
            color: #8b5a2b;
            text-decoration: underline;
        }

        .sidebar-widget .separator {
            border-top: 1px dashed #d4c3a8;
            margin: 15px 0;
        }

        /* ----- PREGHIERA SAN MICHELE (come nel tuo blog) ----- */
        .preghiera-box {
            background: #fefaf5;
            border: 1px solid #c49a6c;
            border-radius: 20px;
            padding: 15px;
            text-align: center;
            margin-top: 20px;
        }

        .preghiera-box h3 {
            font-family: 'Cinzel', serif;
            color: #8b5a2b;
        }

        .preghiera-box p {
            font-size: 0.95rem;
            line-height: 1.5;
            color: #2c3e2f;
        }

        /* ----- FOOTER ----- */
        .blog-footer {
            margin-top: 30px;
            padding-top: 15px;
            border-top: 1px solid #d4c3a8;
            text-align: center;
            font-size: 0.8rem;
            color: #777;
        }

        /* ----- RESPONSIVE (per telefono) ----- */
        @media (max-width: 700px) {
            .blog-main {
                flex-direction: column;
            }
            .blog-sidebar {
                max-width: 100%;
            }
            .blog-title {
                font-size: 2rem;
            }
            .post {
                padding: 15px;
            }
        }
    </style>
</head>
<body>

<div class="blog-container">

    <!-- HEADER -->
    <header class="blog-header">
        <h1 class="blog-title">🏠 INOPESSERVICES - Casa Madre</h1>
        <p class="blog-description">Viaggiatore di Significato - Trasformo Pietre Scartate in Testate d'Angolo. Esploro Etica, Bellezza e Rinascita attraverso i miei Progetti Digitali.</p>
    </header>

    <!-- MENU (simulato) -->
    <nav class="blog-menu">
        <a href="#">Home</a>
        <a href="#">Chi Sono</a>
        <a href="#">Contatti</a>
        <a href="#">Privacy Policy</a>
        <a href="#">Progetti 2025</a>
    </nav>

    <!-- CORPO PRINCIPALE: POST + SIDEBAR -->
    <div class="blog-main">

        <!-- COLONNA POST (ora più larga) -->
        <main class="blog-posts">

            <!-- POST 1 -->
            <article class="post">
                <h2 class="post-title">
                    <a href="#">"Un profeta non è disprezzato in patria" – 31 Luglio 2026 – S. Ignazio – Vangelo del giorno</a>
                </h2>
                <div class="post-body">
                    <p><strong>🕯️ Dal Vangelo secondo Matteo 13,54-58</strong></p>
                    <!-- Immagine di prova più grande -->
                    <img src="https://via.placeholder.com/800x400/f4efe7/6b3e1c?text=Immagine+del+Santo" alt="Immagine di prova">
                    <p>In quel tempo, Gesù, venuto nella sua patria, insegnava nella loro sinagoga e la gente rimaneva stupita...</p>
                    <blockquote>«Un profeta non è disprezzato se non nella sua patria e in casa sua».</blockquote>
                    <p>Questa è una riflessione di prova per vedere come appaiono i nuovi colori, i font e le immagini più grandi nel tuo blog.</p>
                </div>
                <!-- CORNICE VIDEO (simulata) -->
                <div class="video-frame">
                    🎥 Video del giorno (cornice 8cm x 5cm)
                </div>
                <div class="post-footer">
                    <a href="#">📺 Ascolta questa riflessione anche sul mio canale YouTube</a>
                </div>
            </article>

            <!-- POST 2 (breve) -->
            <article class="post">
                <h2 class="post-title">
                    <a href="#">"Il Regno dei cieli è simile a un tesoro nascosto" – 2 Agosto 2026 – XVIII Domenica – Vangelo del giorno</a>
                </h2>
                <div class="post-body">
                    <p><strong>🕯️ Dal Vangelo secondo Matteo 13,44-52</strong></p>
                    <p>«Il regno dei cieli è simile a un tesoro nascosto nel campo; un uomo lo trova e lo nasconde; poi va, pieno di gioia, vende tutti i suoi averi e compra quel campo».</p>
                    <p>Questo è il secondo post di prova, per vedere come appare una lista di post consecutivi.</p>
                </div>
                <div class="post-footer">
                    <a href="#">📺 Ascolta questa riflessione anche sul mio canale YouTube</a>
                </div>
            </article>

        </main>

        <!-- SIDEBAR (ora più stretta) -->
        <aside class="blog-sidebar">

            <div class="sidebar-widget">
                <h3 class="sidebar-widget-title">📖 Chi Sono</h3>
                <p style="font-size:0.95rem; color:#2c3e2f;">Antonino – INOPES Services<br>
                <span style="font-size:0.85rem; color:#6b3e1c;">Pietra scartata, testata d'angolo.</span></p>
                <div class="separator"></div>
                <a href="#">Leggi tutto</a>
            </div>

            <div class="sidebar-widget">
                <h3 class="sidebar-widget-title">📌 Progetti 2025</h3>
                <a href="#">👉 La pietra scartata diventa testata d'angolo</a>
            </div>

            <div class="sidebar-widget">
                <h3 class="sidebar-widget-title">📿 O.S.B. 12 Anni</h3>
                <a href="#">Le 7 Orazioni di Santa Brigida (PDF)</a>
            </div>

            <div class="sidebar-widget">
                <h3 class="sidebar-widget-title">🔗 Collegamenti</h3>
                <a href="#">Canale YouTube INOPES SERVICES</a>
                <a href="#">Blog principale</a>
            </div>

            <!-- PREGHIERA SAN MICHELE -->
            <div class="preghiera-box">
                <h3>⚔️ San Michele Arcangelo</h3>
                <p><strong>San Michele Arcangelo, difendici nella lotta:<br>
                sii il nostro aiuto contro la malvagità e le insidie del demonio.</strong></p>
                <p>Supplichevoli preghiamo che Dio lo domini e Tu,<br>
                Principe della Milizia Celeste, con il potere che ti viene da Dio,<br>
                incatena nell'inferno satana e gli spiriti maligni,<br>
                che si aggirano per il mondo per far perdere le anime.</p>
                <p><strong>Amen.</strong></p>
            </div>

        </aside>

    </div>

    <!-- FOOTER -->
    <footer class="blog-footer">
        <p>📖 Vangelo del giorno tratto dal Messale Romano – Meditazione personale di Antonino – O.S.B. 12 anni</p>
        <p style="margin-top:5px;">✍️ INOPES Services – Tutti i diritti riservati</p>
    </footer>

</div>

</body>
</html>
