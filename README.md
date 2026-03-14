<!DOCTYPE html>
<!-- saved from url=(0054)file:///C:/Users/danic/OneDrive/Desktop/prototype.html -->
<html lang="es"><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
    
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ConectaT - Proyecto Sociocultural de Interculturalidad</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #2E7D32;
            --secondary: #FF6F00;
            --accent: #1976D2;
            --text: #333;
            --bg: #F5F5F5;
            --white: #FFFFFF;
            --shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: var(--text);
            background: var(--bg);
        }

        .header {
            background: linear-gradient(135deg, var(--primary), var(--accent));
            color: var(--white);
            padding: 2rem 0;
            box-shadow: var(--shadow);
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        .logo-area {
            text-align: center;
            margin-bottom: 1rem;
        }

        .logo-area h1 {
            font-size: 3rem;
            margin-bottom: 0.5rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .tagline {
            font-size: 1.3rem;
            font-style: italic;
            color: #FFF9C4;
        }

        .nav {
            background: var(--white);
            box-shadow: var(--shadow);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .nav ul {
            list-style: none;
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            padding: 1rem 0;
        }

        .nav li {
            margin: 0 1rem;
        }

        .nav a {
            text-decoration: none;
            color: var(--text);
            font-weight: 600;
            padding: 0.5rem 1rem;
            border-radius: 5px;
            transition: all 0.3s;
        }

        .nav a:hover {
            background: var(--primary);
            color: var(--white);
        }

        .hero {
            background: linear-gradient(to right, rgba(46, 125, 50, 0.9), rgba(25, 118, 210, 0.9)), url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 600"><rect fill="%23E8F5E9" width="1200" height="600"/><circle fill="%234CAF50" cx="200" cy="150" r="100" opacity="0.3"/><circle fill="%232196F3" cx="800" cy="400" r="120" opacity="0.3"/><circle fill="%23FF9800" cx="1000" cy="200" r="80" opacity="0.3"/></svg>');
            background-size: cover;
            background-position: center;
            color: var(--white);
            padding: 4rem 2rem;
            text-align: center;
        }

        .hero h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        .hero p {
            font-size: 1.2rem;
            max-width: 800px;
            margin: 0 auto 2rem;
        }

        .cta-button {
            display: inline-block;
            padding: 1rem 2rem;
            background: var(--secondary);
            color: var(--white);
            text-decoration: none;
            border-radius: 50px;
            font-weight: bold;
            transition: all 0.3s;
            border: none;
            cursor: pointer;
            font-size: 1.1rem;
        }

        .cta-button:hover {
            background: #E65100;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
        }

        section {
            padding: 3rem 2rem;
        }

        .section-title {
            text-align: center;
            font-size: 2rem;
            color: var(--primary);
            margin-bottom: 2rem;
            position: relative;
            padding-bottom: 1rem;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 100px;
            height: 3px;
            background: var(--secondary);
        }

        .cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .card {
            background: var(--white);
            padding: 2rem;
            border-radius: 10px;
            box-shadow: var(--shadow);
            transition: all 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 5px 20px rgba(0,0,0,0.2);
        }

        .card-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .card h3 {
            color: var(--primary);
            margin-bottom: 1rem;
        }

        .actividades-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .actividad {
            background: var(--white);
            border-left: 4px solid var(--primary);
            padding: 1.5rem;
            border-radius: 5px;
            box-shadow: var(--shadow);
        }

        .actividad-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1rem;
        }

        .actividad h4 {
            color: var(--primary);
            font-size: 1.2rem;
        }

        .badge {
            background: var(--accent);
            color: var(--white);
            padding: 0.3rem 0.8rem;
            border-radius: 20px;
            font-size: 0.8rem;
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 2rem;
            text-align: center;
        }

        .stat {
            background: var(--white);
            padding: 2rem;
            border-radius: 10px;
            box-shadow: var(--shadow);
        }

        .stat-number {
            font-size: 3rem;
            font-weight: bold;
            color: var(--primary);
        }

        .stat-label {
            color: var(--text);
            margin-top: 0.5rem;
        }

        .timeline {
            position: relative;
            max-width: 800px;
            margin: 2rem auto;
        }

        .timeline-item {
            padding: 1rem 2rem;
            background: var(--white);
            border-radius: 10px;
            margin-bottom: 1rem;
            box-shadow: var(--shadow);
            position: relative;
            margin-left: 3rem;
        }

        .timeline-item::before {
            content: '';
            position: absolute;
            left: -3rem;
            top: 50%;
            transform: translateY(-50%);
            width: 20px;
            height: 20px;
            background: var(--secondary);
            border-radius: 50%;
            border: 3px solid var(--white);
            box-shadow: 0 0 0 3px var(--secondary);
        }

        .form-section {
            background: var(--white);
            padding: 2rem;
            border-radius: 10px;
            box-shadow: var(--shadow);
            max-width: 600px;
            margin: 2rem auto;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 600;
            color: var(--primary);
        }

        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 0.8rem;
            border: 2px solid #E0E0E0;
            border-radius: 5px;
            font-size: 1rem;
            transition: all 0.3s;
        }

        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--primary);
        }

        .checkbox-group {
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .checkbox-group input {
            width: auto;
        }

        footer {
            background: #263238;
            color: var(--white);
            padding: 2rem 0;
            text-align: center;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }

        .footer-section h3 {
            color: var(--secondary);
            margin-bottom: 1rem;
        }

        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.7);
            z-index: 1000;
            align-items: center;
            justify-content: center;
        }

        .modal.active {
            display: flex;
        }

        .modal-content {
            background: var(--white);
            padding: 2rem;
            border-radius: 10px;
            max-width: 500px;
            max-height: 80vh;
            overflow-y: auto;
            position: relative;
        }

        .modal-close {
            position: absolute;
            top: 1rem;
            right: 1rem;
            font-size: 2rem;
            background: none;
            border: none;
            cursor: pointer;
            color: var(--text);
        }

        .success-message {
            background: #4CAF50;
            color: var(--white);
            padding: 1rem;
            border-radius: 5px;
            margin-bottom: 1rem;
            display: none;
        }

        .success-message.active {
            display: block;
        }

        @media (max-width: 768px) {
            .logo-area h1 {
                font-size: 2rem;
            }

            .hero h2 {
                font-size: 1.8rem;
            }

            .nav ul {
                flex-direction: column;
                align-items: center;
            }

            .nav li {
                margin: 0.5rem 0;
            }

            .timeline-item {
                margin-left: 2rem;
            }
        }

        .bloque-info {
            background: linear-gradient(135deg, #E8F5E9, #B2DFDB);
            padding: 1.5rem;
            border-radius: 10px;
            margin-bottom: 1rem;
        }

        .bloque-info h4 {
            color: var(--primary);
            margin-bottom: 0.5rem;
        }

        .phone-free-zone {
            background: var(--secondary);
            color: var(--white);
            padding: 0.5rem 1rem;
            border-radius: 20px;
            display: inline-block;
            margin: 0.5rem 0;
            font-weight: bold;
        }
    </style>
</head>
<body>
    <header class="header">
        <div class="container logo-area">
            <h1>🌍 ConectaT</h1>
            <p class="tagline">Desconéctate del móvil, conéctate al mundo</p>
            <p style="margin-top: 1rem; font-size: 0.9rem;">Área de Juventud · Ayuntamiento de Málaga</p>
        </div>
    </header>

    <nav class="nav">
        <ul>
            <li><a href="file:///C:/Users/danic/OneDrive/Desktop/prototype.html#inicio">Inicio</a></li>
            <li><a href="file:///C:/Users/danic/OneDrive/Desktop/prototype.html#proyecto">El Proyecto</a></li>
            <li><a href="file:///C:/Users/danic/OneDrive/Desktop/prototype.html#bloques">Bloques de Actividades</a></li>
            <li><a href="file:///C:/Users/danic/OneDrive/Desktop/prototype.html#actividades">Actividades</a></li>
            <li><a href="file:///C:/Users/danic/OneDrive/Desktop/prototype.html#cronograma">Cronograma</a></li>
            <li><a href="file:///C:/Users/danic/OneDrive/Desktop/prototype.html#participar">Participar</a></li>
            <li><a href="file:///C:/Users/danic/OneDrive/Desktop/prototype.html#contacto">Contacto</a></li>
        </ul>
    </nav>

    <section id="inicio" class="hero">
        <div class="container">
            <h2>Proyecto Sociocultural de Interculturalidad, Inclusión y Diversidad</h2>
            <p>Un espacio para jóvenes de 14 a 30 años donde la diversidad cultural se convierte en riqueza compartida. Promovemos el encuentro real, la convivencia y el desarrollo personal mediante actividades presenciales.</p>
            <button class="cta-button" onclick="scrollToSection(&#39;participar&#39;)">¡Quiero Participar!</button>
        </div>
    </section>

    <section id="proyecto">
        <div class="container">
            <h2 class="section-title">¿Qué es ConectaT?</h2>
            <div class="cards">
                <div class="card" style="opacity: 1; transform: translateY(0px); transition: 0.6s ease-out;">
                    <div class="card-icon">🤝</div>
                    <h3>Interculturalidad</h3>
                    <p>Facilitamos espacios de encuentro entre jóvenes de distintas procedencias culturales, promoviendo el diálogo y el enriquecimiento mutuo.</p>
                </div>
                <div class="card" style="opacity: 1; transform: translateY(0px); transition: 0.6s ease-out;">
                    <div class="card-icon">📵</div>
                    <h3>Desconexión Digital</h3>
                    <p>Reducimos voluntariamente el uso del móvil en contextos sociales para fortalecer las relaciones interpersonales presenciales.</p>
                </div>
                <div class="card" style="opacity: 1; transform: translateY(0px); transition: 0.6s ease-out;">
                    <div class="card-icon">♿</div>
                    <h3>Inclusión Total</h3>
                    <p>Garantizamos la participación plena de jóvenes con diversidad funcional, de género, LGTBIQ+ y en situación de vulnerabilidad.</p>
                </div>
                <div class="card" style="opacity: 0; transform: translateY(20px); transition: 0.6s ease-out;">
                    <div class="card-icon">🎨</div>
                    <h3>Creación Colectiva</h3>
                    <p>Impulsamos la creación artística y cultural colectiva como herramienta de cohesión social en los barrios de Málaga.</p>
                </div>
            </div>
        </div>
    </section>

    <section style="background: var(--white);">
        <div class="container">
            <h2 class="section-title">Estadísticas del Proyecto</h2>
            <div class="stats">
                <div class="stat">
                    <div class="stat-number">200</div>
                    <div class="stat-label">Jóvenes Participantes</div>
                </div>
                <div class="stat">
                    <div class="stat-number">20</div>
                    <div class="stat-label">Actividades Sociocomunitarias</div>
                </div>
                <div class="stat">
                    <div class="stat-number">12</div>
                    <div class="stat-label">Meses de Duración</div>
                </div>
                <div class="stat">
                    <div class="stat-number">130+</div>
                    <div class="stat-label">Países Representados en Málaga</div>
                </div>
            </div>
        </div>
    </section>

    <section id="bloques">
        <div class="container">
            <h2 class="section-title">Bloques de Actividades</h2>
            <div class="actividades-grid">
                <div class="bloque-info">
                    <h4>📚 Bloque I: Interculturalidad y Encuentro</h4>
                    <p>Creamos mapas colectivos, compartimos cocina intercultural, narramos historias orales y exploramos la diversidad cultural de Málaga.</p>
                    <span class="phone-free-zone">📵 Zona libre de móviles</span>
                </div>
                <div class="bloque-info">
                    <h4>🌿 Bloque II: Desconexión Digital y Presencia</h4>
                    <p>Retiros urbanos sin pantallas, fotografía analógica, cartas escritas a mano, juegos de mesa tradicionales y mindfulness intercultural.</p>
                    <span class="phone-free-zone">📵 Zona libre de móviles</span>
                </div>
                <div class="bloque-info">
                    <h4>♿ Bloque III: Inclusión y Diversidad Funcional</h4>
                    <p>Teatro del oprimido, deporte adaptado, lengua de signos y foro joven de diversidad para dar voz a todas las identidades.</p>
                    <span class="phone-free-zone">📵 Zona libre de móviles</span>
                </div>
                <div class="bloque-info">
                    <h4>🎨 Bloque IV: Creación Colectiva y Expresión</h4>
                    <p>Murales participativos, música del mundo, cine fórum, huerto intercultural y fanzine colectivo. Celebramos la diversidad creando juntos.</p>
                    <span class="phone-free-zone">📵 Zona libre de móviles</span>
                </div>
            </div>
        </div>
    </section>

    <section id="actividades" style="background: var(--white);">
        <div class="container">
            <h2 class="section-title">Actividades Destacadas</h2>
            <div class="actividades-grid">
                <div class="actividad" style="opacity: 0; transform: translateY(20px); transition: 0.6s ease-out;">
                    <div class="actividad-header">
                        <h4>🗺️ Mapas del Mundo en Mi Barrio</h4>
                        <span class="badge">Bloque I</span>
                    </div>
                    <p><strong>Duración:</strong> 3 horas</p>
                    <p><strong>Edad:</strong> 14-25 años</p>
                    <p>Creación de un mapa colectivo donde señalamos orígenes familiares y espacios significativos del barrio.</p>
                </div>
                <div class="actividad" style="opacity: 0; transform: translateY(20px); transition: 0.6s ease-out;">
                    <div class="actividad-header">
                        <h4>🍲 La Mesa de Todos</h4>
                        <span class="badge">Bloque I</span>
                    </div>
                    <p><strong>Duración:</strong> 4 horas</p>
                    <p><strong>Edad:</strong> 16-30 años</p>
                    <p>Cocina intercultural colaborativa en huertos urbanos. La gastronomía como puente cultural.</p>
                </div>
                <div class="actividad" style="opacity: 0; transform: translateY(20px); transition: 0.6s ease-out;">
                    <div class="actividad-header">
                        <h4>🏞️ Retiro Urbano sin Pantallas</h4>
                        <span class="badge">Bloque II</span>
                    </div>
                    <p><strong>Duración:</strong> 8 horas</p>
                    <p><strong>Edad:</strong> 16-30 años</p>
                    <p>Jornada de inmersión en naturaleza sin teléfono. Senderismo, dinámicas de grupo y meditación.</p>
                </div>
                <div class="actividad" style="opacity: 0; transform: translateY(20px); transition: 0.6s ease-out;">
                    <div class="actividad-header">
                        <h4>📸 Fotografía Analógica</h4>
                        <span class="badge">Bloque II</span>
                    </div>
                    <p><strong>Duración:</strong> 4 horas (2 sesiones)</p>
                    <p><strong>Edad:</strong> 14-25 años</p>
                    <p>Aprender a mirar sin el filtro del móvil. Revelado artesanal y exposición colectiva.</p>
                </div>
                <div class="actividad" style="opacity: 0; transform: translateY(20px); transition: 0.6s ease-out;">
                    <div class="actividad-header">
                        <h4>🎭 Teatro del Oprimido</h4>
                        <span class="badge">Bloque III</span>
                    </div>
                    <p><strong>Duración:</strong> 3 horas</p>
                    <p><strong>Edad:</strong> 16-30 años</p>
                    <p>Técnica de Augusto Boal para trabajar exclusión y discriminación. Los jóvenes improvisan soluciones.</p>
                </div>
                <div class="actividad" style="opacity: 0; transform: translateY(20px); transition: 0.6s ease-out;">
                    <div class="actividad-header">
                        <h4>🎨 Murales Participativos</h4>
                        <span class="badge">Bloque IV</span>
                    </div>
                    <p><strong>Duración:</strong> 10 horas (3 sesiones)</p>
                    <p><strong>Edad:</strong> 14-30 años</p>
                    <p>Diseño y pintura de murales que reflejan la diversidad cultural del barrio.</p>
                </div>
            </div>
            <div style="text-align: center; margin-top: 2rem;">
                <button class="cta-button" onclick="openModal()">Ver Todas las Actividades</button>
            </div>
        </div>
    </section>

    <section id="cronograma">
        <div class="container">
            <h2 class="section-title">Cronograma de Ejecución</h2>
            <div class="timeline">
                <div class="timeline-item" style="opacity: 0; transform: translateY(20px); transition: 0.6s ease-out;">
                    <h4>Fase 0 - Mes 1</h4>
                    <p>Diseño detallado, captación y difusión del proyecto</p>
                </div>
                <div class="timeline-item" style="opacity: 0; transform: translateY(20px); transition: 0.6s ease-out;">
                    <h4>Fase 1 - Meses 2-4</h4>
                    <p>Bloque I: Interculturalidad y Encuentro</p>
                </div>
                <div class="timeline-item" style="opacity: 0; transform: translateY(20px); transition: 0.6s ease-out;">
                    <h4>Fase 2 - Meses 3-5</h4>
                    <p>Bloque II: Desconexión Digital y Presencia</p>
                </div>
                <div class="timeline-item" style="opacity: 0; transform: translateY(20px); transition: 0.6s ease-out;">
                    <h4>Fase 3 - Meses 5-7</h4>
                    <p>Bloque III: Inclusión y Diversidad Funcional</p>
                </div>
                <div class="timeline-item" style="opacity: 0; transform: translateY(20px); transition: 0.6s ease-out;">
                    <h4>Fase 4 - Meses 7-11</h4>
                    <p>Bloque IV: Creación Colectiva y Expresión</p>
                </div>
                <div class="timeline-item" style="opacity: 0; transform: translateY(20px); transition: 0.6s ease-out;">
                    <h4>Fase 5 - Mes 12</h4>
                    <p>ConectaT Fest: Cierre y Evaluación Final</p>
                </div>
            </div>
        </div>
    </section>

    <section id="participar" style="background: var(--white);">
        <div class="container">
            <h2 class="section-title">Formulario de Participación</h2>
            <div class="success-message" id="successMessage">
                ✅ ¡Gracias por tu interés! Tu solicitud ha sido registrada. Nos pondremos en contacto contigo pronto.
            </div>
            <div class="form-section">
                <form id="participationForm">
                    <div class="form-group">
                        <label for="nombre">Nombre completo *</label>
                        <input type="text" id="nombre" required="">
                    </div>
                    <div class="form-group">
                        <label for="edad">Edad *</label>
                        <input type="number" id="edad" min="14" max="30" required="">
                    </div>
                    <div class="form-group">
                        <label for="email">Email *</label>
                        <input type="email" id="email" required="">
                    </div>
                    <div class="form-group">
                        <label for="telefono">Teléfono *</label>
                        <input type="tel" id="telefono" required="">
                    </div>
                    <div class="form-group">
                        <label for="barrio">Barrio de Málaga</label>
                        <select id="barrio">
                            <option value="">Selecciona tu barrio</option>
                            <option value="centro">Centro Histórico</option>
                            <option value="palma">Palma-Palmilla</option>
                            <option value="cruz">Cruz de Humilladero</option>
                            <option value="paz">La Paz</option>
                            <option value="campanillas">Campanillas</option>
                            <option value="puerto">Puerto de la Torre</option>
                            <option value="otro">Otro</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label for="origen">País de origen (tuyo o de tu familia)</label>
                        <input type="text" id="origen" placeholder="Ej: España, Marruecos, Argentina...">
                    </div>
                    <div class="form-group">
                        <label for="bloques">¿Qué bloques te interesan? (puedes seleccionar varios)</label>
                        <div class="checkbox-group">
                            <input type="checkbox" id="bloque1" value="bloque1">
                            <label for="bloque1">Interculturalidad y Encuentro</label>
                        </div>
                        <div class="checkbox-group">
                            <input type="checkbox" id="bloque2" value="bloque2">
                            <label for="bloque2">Desconexión Digital y Presencia</label>
                        </div>
                        <div class="checkbox-group">
                            <input type="checkbox" id="bloque3" value="bloque3">
                            <label for="bloque3">Inclusión y Diversidad</label>
                        </div>
                        <div class="checkbox-group">
                            <input type="checkbox" id="bloque4" value="bloque4">
                            <label for="bloque4">Creación Colectiva y Expresión</label>
                        </div>
                    </div>
                    <div class="form-group">
                        <label for="motivacion">¿Por qué quieres participar en ConectaT?</label>
                        <textarea id="motivacion" rows="4" placeholder="Cuéntanos tu motivación..."></textarea>
                    </div>
                    <div class="form-group">
                        <div class="checkbox-group">
                            <input type="checkbox" id="acepto" required="">
                            <label for="acepto">Acepto la política de privacidad y el uso de datos para este proyecto *</label>
                        </div>
                    </div>
                    <button type="submit" class="cta-button" style="width: 100%;">Enviar Solicitud</button>
                </form>
            </div>
        </div>
    </section>

    <section id="contacto">
        <div class="container">
            <h2 class="section-title">Contacto e Información</h2>
            <div class="cards">
                <div class="card" style="opacity: 0; transform: translateY(20px); transition: 0.6s ease-out;">
                    <h3>📍 Ubicación</h3>
                    <p>Área de Juventud<br>Ayuntamiento de Málaga<br>Málaga, España</p>
                </div>
                <div class="card" style="opacity: 0; transform: translateY(20px); transition: 0.6s ease-out;">
                    <h3>📧 Email</h3>
                    <p>conectat@malaga.eu<br>juventud@malaga.eu</p>
                </div>
                <div class="card" style="opacity: 0; transform: translateY(20px); transition: 0.6s ease-out;">
                    <h3>📱 Redes Sociales</h3>
                    <p>#ConectaTMálaga<br>@MalagaJoven<br>Síguenos en Instagram y Twitter</p>
                </div>
            </div>
        </div>
    </section>

    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3>ConectaT</h3>
                    <p>Proyecto Sociocultural de Interculturalidad, Inclusión y Diversidad para Jóvenes</p>
                </div>
                <div class="footer-section">
                    <h3>Convocatoria</h3>
                    <p>Málaga Joven 2025-2026</p>
                    <p>Dirigido a jóvenes de 14 a 30 años del municipio de Málaga</p>
                </div>
                <div class="footer-section">
                    <h3>Colaboración</h3>
                    <p>Con la colaboración de Pablo Rodríguez Colino</p>
                    <p>Área de Juventud - Ayuntamiento de Málaga</p>
                </div>
            </div>
            <p style="margin-top: 2rem; padding-top: 1rem; border-top: 1px solid rgba(255,255,255,0.2);">
                © 2025-2026 ConectaT - Área de Juventud, Ayuntamiento de Málaga. Todos los derechos reservados.
            </p>
        </div>
    </footer>

    <div class="modal" id="actividadesModal">
        <div class="modal-content">
            <button class="modal-close" onclick="closeModal()">×</button>
            <h2 style="color: var(--primary); margin-bottom: 1rem;">Todas las Actividades (20)</h2>
            <div style="max-height: 60vh; overflow-y: auto;">
                <h3 style="color: var(--secondary); margin-top: 1rem;">Bloque I - Interculturalidad y Encuentro</h3>
                <ul style="line-height: 2;">
                    <li>1. Mapas del mundo en mi barrio</li>
                    <li>2. La mesa de todos — cocina intercultural</li>
                    <li>3. Historias de ida y vuelta — storytelling oral</li>
                    <li>4. Pasaporte intercultural — gymkhana urbana</li>
                    <li>5. Festival ConectaT — muestra intercultural</li>
                </ul>
                <h3 style="color: var(--secondary); margin-top: 1rem;">Bloque II - Desconexión Digital</h3>
                <ul style="line-height: 2;">
                    <li>6. Retiro urbano — un día sin pantallas</li>
                    <li>7. Fotografía analógica y el instante presente</li>
                    <li>8. Cartas que se entregan en mano</li>
                    <li>9. Juegos del mundo — tablero sin cables</li>
                    <li>10. Taller de mindfulness intercultural</li>
                </ul>
                <h3 style="color: var(--secondary); margin-top: 1rem;">Bloque III - Inclusión y Diversidad</h3>
                <ul style="line-height: 2;">
                    <li>11. Teatro del oprimido</li>
                    <li>12. Deporte adaptado e integrador</li>
                    <li>13. Lengua de signos e interpretación cultural</li>
                    <li>14. Foro joven de diversidad</li>
                </ul>
                <h3 style="color: var(--secondary); margin-top: 1rem;">Bloque IV - Creación Colectiva</h3>
                <ul style="line-height: 2;">
                    <li>15. Murales participativos de barrio</li>
                    <li>16. Taller de música del mundo</li>
                    <li>17. Cine fórum sin teléfono</li>
                    <li>18. Huerto intercultural</li>
                    <li>19. Fanzine colectivo ConectaT</li>
                    <li>20. Jornada de cierre — ConectaT Fest</li>
                </ul>
            </div>
        </div>
    </div>

    <script>
        function scrollToSection(id) {
            const element = document.getElementById(id);
            if (element) {
                element.scrollIntoView({ behavior: 'smooth' });
            }
        }

        function openModal() {
            document.getElementById('actividadesModal').classList.add('active');
        }

        function closeModal() {
            document.getElementById('actividadesModal').classList.remove('active');
        }

        document.getElementById('actividadesModal').addEventListener('click', function(e) {
            if (e.target === this) {
                closeModal();
            }
        });

        document.getElementById('participationForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const formData = {
                nombre: document.getElementById('nombre').value,
                edad: document.getElementById('edad').value,
                email: document.getElementById('email').value,
                telefono: document.getElementById('telefono').value,
                barrio: document.getElementById('barrio').value,
                origen: document.getElementById('origen').value,
                motivacion: document.getElementById('motivacion').value,
                bloques: []
            };

            ['bloque1', 'bloque2', 'bloque3', 'bloque4'].forEach(id => {
                if (document.getElementById(id).checked) {
                    formData.bloques.push(id);
                }
            });

            console.log('Formulario enviado:', formData);
            
            document.getElementById('successMessage').classList.add('active');
            this.reset();
            
            setTimeout(() => {
                document.getElementById('successMessage').classList.remove('active');
            }, 5000);
        });

        document.querySelectorAll('.nav a').forEach(link => {
            link.addEventListener('click', function(e) {
                e.preventDefault();
                const targetId = this.getAttribute('href').substring(1);
                scrollToSection(targetId);
            });
        });

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, { threshold: 0.1 });

        document.querySelectorAll('.card, .actividad, .timeline-item').forEach(el => {
            el.style.opacity = '0';
            el.style.transform = 'translateY(20px)';
            el.style.transition = 'all 0.6s ease-out';
            observer.observe(el);
        });
    </script>

</body></html>
