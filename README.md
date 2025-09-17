<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Los Guardianes Matemáticos</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #1e3c72, #2a5298);
            min-height: 100vh;
            color: white;
            overflow-x: hidden;
            touch-action: manipulation;
        }

        .container {
            max-width: 100%;
            margin: 0 auto;
            padding: 10px;
        }

        /* HEADER OPTIMIZADO MÓVIL */
        .header {
            text-align: center;
            padding: 15px 10px;
            background: rgba(0,0,0,0.3);
            border-radius: 10px;
            margin-bottom: 20px;
        }

        .header h1 {
            font-size: clamp(1.5rem, 5vw, 2.5rem);
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        .stats {
            display: flex;
            justify-content: space-around;
            margin-top: 15px;
            flex-wrap: wrap;
            gap: 10px;
        }

        .stat {
            background: rgba(255,255,255,0.2);
            padding: 8px 12px;
            border-radius: 15px;
            font-size: clamp(0.8rem, 3vw, 1rem);
            min-width: 80px;
            text-align: center;
        }

        /* MAPA DE NIVELES - MÓVIL OPTIMIZADO */
        .nivel-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 15px;
            margin: 20px 0;
        }

        .nivel {
            background: linear-gradient(135deg, #4CAF50, #45a049);
            border: none;
            border-radius: 15px;
            padding: 20px;
            color: white;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
            min-height: 120px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            font-size: clamp(1rem, 4vw, 1.2rem);
            text-align: center;
        }

        .nivel:active {
            transform: scale(0.95);
            box-shadow: 0 2px 8px rgba(0,0,0,0.4);
        }

        .nivel.completado {
            background: linear-gradient(135deg, #FFD700, #FFA500);
        }

        .nivel h3 {
            margin-bottom: 8px;
            font-size: clamp(1.1rem, 4.5vw, 1.4rem);
        }

        .nivel p {
            font-size: clamp(0.9rem, 3.5vw, 1rem);
            opacity: 0.9;
        }

        /* PANTALLA DE BATALLA - MÓVIL */
        .batalla-screen {
            display: none;
            min-height: 100vh;
            padding: 10px;
        }

        .batalla-header {
            background: rgba(0,0,0,0.4);
            padding: 15px;
            border-radius: 10px;
            margin-bottom: 20px;
            text-align: center;
        }

        .vida-container {
            display: flex;
            justify-content: space-between;
            margin: 15px 0;
            gap: 10px;
        }

        .vida-bar {
            flex: 1;
            height: 30px;
            background: rgba(255,255,255,0.2);
            border-radius: 15px;
            overflow: hidden;
            position: relative;
        }

        .vida-fill {
            height: 100%;
            border-radius: 15px;
            transition: width 0.5s ease;
            position: relative;
        }

        .vida-mago { background: linear-gradient(90deg, #4CAF50, #81C784); }
        .vida-monstruo { background: linear-gradient(90deg, #f44336, #ef5350); }

        .vida-text {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-weight: bold;
            font-size: clamp(0.8rem, 3vw, 1rem);
            text-shadow: 1px 1px 2px rgba(0,0,0,0.7);
        }

        /* EJERCICIO CONTAINER - MÓVIL */
        .ejercicio-container {
            background: rgba(255,255,255,0.1);
            padding: 20px;
            border-radius: 15px;
            margin-bottom: 20px;
            text-align: center;
        }

        .ejercicio {
            font-size: clamp(1.2rem, 5vw, 2rem);
            margin-bottom: 20px;
            font-weight: bold;
            word-wrap: break-word;
        }

        .respuesta-container {
            display: flex;
            flex-direction: column;
            gap: 15px;
            align-items: center;
        }

        .input-respuesta {
            width: 100%;
            max-width: 200px;
            padding: 15px;
            font-size: clamp(1.2rem, 5vw, 1.5rem);
            border: 3px solid #4CAF50;
            border-radius: 10px;
            text-align: center;
            background: white;
            color: #333;
            outline: none;
        }

        .btn-responder {
            padding: 15px 30px;
            font-size: clamp(1rem, 4vw, 1.3rem);
            background: linear-gradient(135deg, #4CAF50, #45a049);
            color: white;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
            min-width: 120px;
            min-height: 50px;
        }

        .btn-responder:active {
            transform: scale(0.95);
        }

        .btn-volver {
            position: fixed;
            top: 20px;
            left: 20px;
            padding: 10px 15px;
            background: rgba(255,255,255,0.2);
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: clamp(0.9rem, 3.5vw, 1rem);
            z-index: 1000;
        }

        .btn-volver:active {
            background: rgba(255,255,255,0.4);
        }

        /* FEEDBACK VISUAL */
        .correcto {
            background: linear-gradient(135deg, #4CAF50, #81C784) !important;
            animation: pulso-correcto 0.6s ease;
        }

        .incorrecto {
            background: linear-gradient(135deg, #f44336, #ef5350) !important;
            animation: pulso-incorrecto 0.6s ease;
        }

        @keyframes pulso-correcto {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        @keyframes pulso-incorrecto {
            0%, 100% { transform: scale(1); }
            25% { transform: scale(0.95); }
            75% { transform: scale(1.02); }
        }

        /* RESPONSIVE ADICIONAL */
        @media (max-width: 480px) {
            .container { padding: 5px; }
            .nivel-container { grid-template-columns: 1fr; }
            .stats { justify-content: center; }
            .vida-container { flex-direction: column; gap: 5px; }
        }

        /* UTILIDADES */
        .hidden { display: none !important; }
        .fade-in { animation: fadeIn 0.5s ease; }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
    <body>
    <!-- PANTALLA DE BIENVENIDA -->
    <div id="welcome-screen" class="container">
        <div class="header">
            <h1>🧙‍♂️ Los Guardianes Matemáticos 🧙‍♂️</h1>
            <p>¡Bienvenido a la aventura matemática más épica!</p>
        </div>
        
        <div style="background: rgba(255,255,255,0.1); padding: 30px; border-radius: 20px; text-align: center; margin: 20px 0;">
            <h2 style="margin-bottom: 20px; font-size: clamp(1.3rem, 5vw, 1.8rem);">¿Cómo te llamas, valiente matemático?</h2>
            
            <input type="text" id="nombre-estudiante" placeholder="Escribe tu nombre aquí" 
                   style="width: 100%; max-width: 300px; padding: 15px; font-size: clamp(1.1rem, 4vw, 1.4rem); 
                          border: 3px solid #4CAF50; border-radius: 10px; text-align: center; 
                          background: white; color: #333; margin-bottom: 20px; outline: none;">
            
            <button onclick="comenzarAventura()" 
                    style="padding: 15px 30px; font-size: clamp(1.1rem, 4vw, 1.4rem); 
                           background: linear-gradient(135deg, #4CAF50, #45a049); color: white; 
                           border: none; border-radius: 10px; cursor: pointer; 
                           box-shadow: 0 4px 15px rgba(0,0,0,0.3); min-width: 150px; min-height: 50px;">
                🚀 ¡Comenzar Aventura!
            </button>
        </div>
        
        <div style="text-align: center; margin-top: 20px; opacity: 0.8;">
            <p>En esta aventura resolverás problemas con números enteros</p>
            <p>Todos los niveles están desbloqueados - ¡Elige tu desafío!</p>
        </div>
    </div>

    <!-- PANTALLA PRINCIPAL -->
    <div id="main-screen" class="container" style="display: none;">
        <div class="header">
            <h1>🧙‍♂️ Los Guardianes Matemáticos 🧙‍♂️</h1>
            <p>¡Hola <span id="nombre-jugador" style="color: #FFD700; font-weight: bold;">Estudiante</span>! Todos los niveles están disponibles</p>
            <div class="stats">
                <div class="stat">💫 Nivel: <span id="nivel-actual">1</span></div>
                <div class="stat">⭐ Puntos: <span id="puntos-total">0</span></div>
                <div class="stat">🏆 Completados: <span id="niveles-completados">0</span>/8</div>
            </div>
        </div>

        <div class="nivel-container">
            <button class="nivel" onclick="iniciarNivel(1)">
                <h3>🦎 Nivel 1: Gecko Travieso</h3>
                <p>Sumas y restas básicas con enteros</p>
            </button>
            
            <button class="nivel" onclick="iniciarNivel(2)">
                <h3>🦉 Nivel 2: Búho Corrupto</h3>
                <p>Operaciones con números negativos</p>
            </button>
            
            <button class="nivel" onclick="iniciarNivel(3)">
                <h3>🐺 Nivel 3: Lobo Sombrio</h3>
                <p>Multiplicación con enteros</p>
            </button>
            
            <button class="nivel" onclick="iniciarNivel(4)">
                <h3>🐻 Nivel 4: Oso Gigante</h3>
                <p>División de números enteros</p>
            </button>
            
            <button class="nivel" onclick="iniciarNivel(5)">
                <h3>🦅 Nivel 5: Águila Feroz</h3>
                <p>Operaciones combinadas</p>
            </button>
            
            <button class="nivel" onclick="iniciarNivel(6)">
                <h3>🐉 Nivel 6: Dragón Menor</h3>
                <p>Problemas con paréntesis</p>
            </button>
            
            <button class="nivel" onclick="iniciarNivel(7)">
                <h3>👹 Nivel 7: Demonio Guardián</h3>
                <p>Ecuaciones de primer grado</p>
            </button>
            
            <button class="nivel" onclick="iniciarNivel(8)">
                <h3>🌟 Nivel 8: Rey Monstruo</h3>
                <p>Desafío final épico</p>
            </button>
        </div>
    </div>

    <!-- PANTALLA DE BATALLA -->
    <div id="batalla-screen" class="batalla-screen">
        <button class="btn-volver" onclick="volverAlMenu()">← Volver</button>
        
        <div class="batalla-header">
            <h2 id="titulo-batalla">Batalla en Curso</h2>
            <div class="vida-container">
                <div class="vida-bar">
                    <div class="vida-fill vida-mago" id="vida-mago" style="width: 100%">
                        <div class="vida-text">Mago: <span id="vida-mago-text">100</span>%</div>
                    </div>
                </div>
                <div class="vida-bar">
                    <div class="vida-fill vida-monstruo" id="vida-monstruo" style="width: 100%">
                        <div class="vida-text">Monstruo: <span id="vida-monstruo-text">100</span>%</div>
                    </div>
                </div>
            </div>
            <p>Aciertos: <span id="aciertos">0</span>/15 | Intentos: <span id="intentos">0</span>/20</p>
        </div>

        <div class="ejercicio-container">
            <div class="ejercicio" id="ejercicio-actual">Cargando ejercicio...</div>
            <div class="respuesta-container">
                <input type="number" id="respuesta-input" class="input-respuesta" placeholder="Respuesta">
                <button class="btn-responder" onclick="verificarRespuesta()">Verificar</button>
            </div>
        </div>
    </div>

    <script>
        // ESTADO DEL JUEGO - SIMPLIFICADO
        let gameState = {
            nombreEstudiante: '',
            nivelActual: 1,
            puntosTotal: 0,
            nivelesCompletados: [],
            batallaActiva: false
        };

        let batallaState = {
            nivel: 1,
            aciertos: 0,
            intentos: 0,
            vidaMago: 100,
            vidaMonstruo: 100,
            ejercicioActual: null,
            ejercicios: []
        };

        // GENERADORES DE EJERCICIOS POR NIVEL
        const generadores = {
            1: () => generarSumaResta(),
            2: () => generarOperacionesNegativas(),
            3: () => generarMultiplicacion(),
            4: () => generarDivision(),
            5: () => generarOperacionesCombinadas(),
            6: () => generarConParentesis(),
            7: () => generarEcuacionSimple(),
            8: () => generarDesafioFinal()
        };

        // FUNCIONES DE GENERACIÓN DE EJERCICIOS
        function generarSumaResta() {
            const a = Math.floor(Math.random() * 21) - 10;
            const b = Math.floor(Math.random() * 21) - 10;
            const operacion = Math.random() > 0.5 ? '+' : '-';
            
            if (operacion === '+') {
                return {
                    ejercicio: `${a} + ${b}`,
                    respuesta: a + b
                };
            } else {
                return {
                    ejercicio: `${a} - ${b}`,
                    respuesta: a - b
                };
            }
        }

        function generarOperacionesNegativas() {
            const a = Math.floor(Math.random() * 21) - 10;
            const b = Math.floor(Math.random() * 21) - 10;
            const operaciones = ['+', '-'];
            const op = operaciones[Math.floor(Math.random() * operaciones.length)];
            
            if (op === '+') {
                return {
                    ejercicio: `(${a}) + (${b})`,
                    respuesta: a + b
                };
            } else {
                return {
                    ejercicio: `(${a}) - (${b})`,
                    respuesta: a - b
                };
            }
        }

        function generarMultiplicacion() {
            const a = Math.floor(Math.random() * 13) - 6;
            const b = Math.floor(Math.random() * 13) - 6;
            return {
                ejercicio: `${a} × ${b}`,
                respuesta: a * b
            };
        }

        function generarDivision() {
            const b = Math.floor(Math.random() * 9) + 1; // Evitar división por 0
            const resultado = Math.floor(Math.random() * 13) - 6;
            const a = b * resultado;
            return {
                ejercicio: `${a} ÷ ${b}`,
                respuesta: resultado
            };
        }

        function generarOperacionesCombinadas() {
            const a = Math.floor(Math.random() * 11) - 5;
            const b = Math.floor(Math.random() * 11) - 5;
            const c = Math.floor(Math.random() * 11) - 5;
            
            const operaciones = [
                { ej: `${a} + ${b} - ${c}`, resp: a + b - c },
                { ej: `${a} - ${b} + ${c}`, resp: a - b + c },
                { ej: `${a} × ${b} + ${c}`, resp: a * b + c },
                { ej: `${a} + ${b} × ${c}`, resp: a + b * c }
            ];
            
            return operaciones[Math.floor(Math.random() * operaciones.length)];
        }

        function generarConParentesis() {
            const a = Math.floor(Math.random() * 8) + 1;
            const b = Math.floor(Math.random() * 8) + 1;
            const c = Math.floor(Math.random() * 8) + 1;
            
            const operaciones = [
                { ej: `(${a} + ${b}) × ${c}`, resp: (a + b) * c },
                { ej: `${a} × (${b} + ${c})`, resp: a * (b + c) },
                { ej: `(${a} - ${b}) × ${c}`, resp: (a - b) * c },
                { ej: `${a} × (${b} - ${c})`, resp: a * (b - c) }
            ];
            
            return operaciones[Math.floor(Math.random() * operaciones.length)];
        }

        function generarEcuacionSimple() {
            const x = Math.floor(Math.random() * 11) - 5;
            const b = Math.floor(Math.random() * 11) - 5;
            const c = x + b;
            
            const ecuaciones = [
                { ej: `x + ${b} = ${c}`, resp: x },
                { ej: `x - ${b} = ${x - b}`, resp: x },
                { ej: `${c} - x = ${b}`, resp: x }
            ];
            
            return ecuaciones[Math.floor(Math.random() * ecuaciones.length)];
        }

        function generarDesafioFinal() {
            const a = Math.floor(Math.random() * 6) + 1;
            const b = Math.floor(Math.random() * 6) + 1;
            const c = Math.floor(Math.random() * 6) + 1;
            const d = Math.floor(Math.random() * 6) + 1;
            
            const desafios = [
                { ej: `(${a} + ${b}) × (${c} - ${d})`, resp: (a + b) * (c - d) },
                { ej: `${a} × ${b} + ${c} × ${d}`, resp: a * b + c * d },
                { ej: `(${a} × ${b}) - (${c} + ${d})`, resp: a * b - (c + d) }
            ];
            
            return desafios[Math.floor(Math.random() * desafios.length)];
        }

        // FUNCIÓN PARA COMENZAR LA AVENTURA
        function comenzarAventura() {
            const nombre = document.getElementById('nombre-estudiante').value.trim();
            
            if (nombre === '') {
                alert('¡Por favor escribe tu nombre para comenzar la aventura!');
                document.getElementById('nombre-estudiante').focus();
                return;
            }
            
            // Guardar el nombre del estudiante
            gameState.nombreEstudiante = nombre;
            document.getElementById('nombre-jugador').textContent = nombre;
            
            // Cambiar a la pantalla principal
            document.getElementById('welcome-screen').style.display = 'none';
            document.getElementById('main-screen').style.display = 'block';
            
            console.log(`¡Bienvenido ${nombre}! Aventura iniciada.`);
        }

        // FUNCIÓN PRINCIPAL PARA INICIAR NIVEL
        function iniciarNivel(nivel) {
            try {
                console.log(`Iniciando nivel ${nivel}`);
                
                // Limpiar estado anterior
                batallaState = {
                    nivel: nivel,
                    aciertos: 0,
                    intentos: 0,
                    vidaMago: 100,
                    vidaMonstruo: 100,
                    ejercicioActual: null,
                    ejercicios: []
                };
                
                // Generar ejercicios para este nivel
                for (let i = 0; i < 20; i++) {
                    batallaState.ejercicios.push(generadores[nivel]());
                }
                
                // Cambiar a pantalla de batalla
                document.getElementById('main-screen').style.display = 'none';
                document.getElementById('batalla-screen').style.display = 'block';
                
                // Configurar UI
                const titulos = [
                    '', 
                    '🦎 Batalla vs Gecko Travieso',
                    '🦉 Batalla vs Búho Corrupto', 
                    '🐺 Batalla vs Lobo Sombrio',
                    '🐻 Batalla vs Oso Gigante',
                    '🦅 Batalla vs Águila Feroz',
                    '🐉 Batalla vs Dragón Menor',
                    '👹 Batalla vs Demonio Guardián',
                    '🌟 Batalla vs Rey Monstruo'
                ];
                
                document.getElementById('titulo-batalla').textContent = titulos[nivel];
                
                // Mostrar primer ejercicio
                mostrarSiguienteEjercicio();
                
                // Configurar input para Enter
                const input = document.getElementById('respuesta-input');
                input.onkeypress = function(e) {
                    if (e.key === 'Enter') {
                        verificarRespuesta();
                    }
                };
                
                input.focus();
                
            } catch (error) {
                console.error('Error al iniciar nivel:', error);
                alert('Error al cargar el nivel. Intenta de nuevo.');
                volverAlMenu();
            }
        }

        function mostrarSiguienteEjercicio() {
            if (batallaState.ejercicios.length === 0) {
                console.error('No hay ejercicios disponibles');
                return;
            }
            
            const indiceAleatorio = Math.floor(Math.random() * batallaState.ejercicios.length);
            batallaState.ejercicioActual = batallaState.ejercicios[indiceAleatorio];
            
            document.getElementById('ejercicio-actual').textContent = batallaState.ejercicioActual.ejercicio;
            document.getElementById('respuesta-input').value = '';
            document.getElementById('respuesta-input').focus();
            
            actualizarUI();
        }

        function verificarRespuesta() {
            const respuestaUsuario = parseInt(document.getElementById('respuesta-input').value);
            const respuestaCorrecta = batallaState.ejercicioActual.respuesta;
            
            if (isNaN(respuestaUsuario)) {
                alert('Por favor ingresa un número válido');
                return;
            }
            
            batallaState.intentos++;
            
            const input = document.getElementById('respuesta-input');
            
            if (respuestaUsuario === respuestaCorrecta) {
                // Respuesta correcta
                batallaState.aciertos++;
                batallaState.vidaMonstruo = Math.max(0, batallaState.vidaMonstruo - 5);
                
                input.classList.add('correcto');
                setTimeout(() => input.classList.remove('correcto'), 600);
                
                gameState.puntosTotal += 10;
                
            } else {
                // Respuesta incorrecta
                batallaState.vidaMago = Math.max(0, batallaState.vidaMago - 5);
                
                input.classList.add('incorrecto');
                setTimeout(() => input.classList.remove('incorrecto'), 600);
            }
            
            actualizarUI();
            
            // Verificar condiciones de fin
            setTimeout(() => {
                if (batallaState.aciertos >= 15) {
                    nivelCompletado();
                } else if (batallaState.intentos >= 20) {
                    nivelFallido();
                } else {
                    mostrarSiguienteEjercicio();
                }
            }, 700);
        }

        function actualizarUI() {
            document.getElementById('aciertos').textContent = batallaState.aciertos;
            document.getElementById('intentos').textContent = batallaState.intentos;
            
            document.getElementById('vida-mago').style.width = batallaState.vidaMago + '%';
            document.getElementById('vida-mago-text').textContent = batallaState.vidaMago;
            
            document.getElementById('vida-monstruo').style.width = batallaState.vidaMonstruo + '%';
            document.getElementById('vida-monstruo-text').textContent = batallaState.vidaMonstruo;
            
            // Actualizar stats principales
            document.getElementById('nivel-actual').textContent = gameState.nivelActual;
            document.getElementById('puntos-total').textContent = gameState.puntosTotal;
            document.getElementById('niveles-completados').textContent = gameState.nivelesCompletados.length;
        }

        function nivelCompletado() {
            alert(`¡Felicitaciones ${gameState.nombreEstudiante}! Has derrotado al monstruo del nivel ${batallaState.nivel}!`);
            
            if (!gameState.nivelesCompletados.includes(batallaState.nivel)) {
                gameState.nivelesCompletados.push(batallaState.nivel);
                gameState.puntosTotal += 100; // Bonus por completar nivel
            }
            
            // Marcar nivel como completado visualmente
            const niveles = document.querySelectorAll('.nivel');
            if (niveles[batallaState.nivel - 1]) {
                niveles[batallaState.nivel - 1].classList.add('completado');
            }
            
            volverAlMenu();
        }

        function nivelFallido() {
            alert(`${gameState.nombreEstudiante}, has agotado tus intentos. ¡Inténtalo de nuevo, sé que puedes lograrlo!`);
            volverAlMenu();
        }

        function volverAlMenu() {
            document.getElementById('batalla-screen').style.display = 'none';
            document.getElementById('main-screen').style.display = 'block';
            
            // Limpiar estado de batalla
            batallaState = {
                nivel: 1,
                aciertos: 0,
                intentos: 0,
                vidaMago: 100,
                vidaMonstruo: 100,
                ejercicioActual: null,
                ejercicios: []
            };
            
            actualizarUI();
        }

        // INICIALIZACIÓN
        document.addEventListener('DOMContentLoaded', function() {
            console.log('Juego cargado correctamente');
            
            // Configurar Enter en el input del nombre
            document.getElementById('nombre-estudiante').onkeypress = function(e) {
                if (e.key === 'Enter') {
                    comenzarAventura();
                }
            };
            
            // Enfocar el input del nombre
            document.getElementById('nombre-estudiante').focus();
            
            actualizarUI();
        });

        // PREVENIR ZOOM EN IOS
        document.addEventListener('touchstart', function(e) {
            if (e.touches.length > 1) {
                e.preventDefault();
            }
        }, { passive: false });

        let lastTouchEnd = 0;
        document.addEventListener('touchend', function(e) {
            const now = (new Date()).getTime();
            if (now - lastTouchEnd <= 300) {
                e.preventDefault();
            }
            lastTouchEnd = now;
        }, false);
    </script>
</body>
</html>
