<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Солнечная система</title>
    <style>
        body {
            margin: 0;
            overflow: hidden;
            background: #000;
            font-family: Arial, sans-serif;
            color: white;
        }
        canvas {
            display: block;
        }
        .controls {
            position: absolute;
            bottom: 10px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(0, 0, 0, 0.7);
            padding: 10px 15px;
            border-radius: 10px;
            display: flex;
            gap: 10px;
            align-items: center;
            z-index: 100;
            flex-wrap: wrap;
            max-width: 90%;
        }
        .controls h2 {
            margin: 0;
            margin-right: 15px;
            color: #ffcc00;
            font-size: 16px;
            white-space: nowrap;
        }
        button {
            background: #3366ff;
            color: white;
            border: none;
            padding: 6px 12px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 14px;
            white-space: nowrap;
        }
        button:hover {
            background: #5588ff;
        }
        .button-active {
            background: #ff9900;
        }
        .button-active:hover {
            background: #ffaa33;
        }
        .planet-label {
            position: absolute;
            background: rgba(0, 0, 0, 0.7);
            padding: 4px 8px;
            border-radius: 4px;
            font-size: 12px;
            pointer-events: none;
            transform: translate(-50%, -100%);
            white-space: nowrap;
            transition: opacity 0.3s;
        }
        .instructions {
            position: absolute;
            top: 10px;
            right: 10px;
            background: rgba(0, 0, 0, 0.7);
            padding: 10px;
            border-radius: 10px;
            font-size: 12px;
            max-width: 200px;
        }
        .speed-control {
            display: flex;
            align-items: center;
            gap: 8px;
            white-space: nowrap;
        }
        .speed-control span {
            font-size: 14px;
            color: #ffcc00;
            min-width: 80px;
        }
        .speed-slider {
            width: 120px;
            height: 6px;
            -webkit-appearance: none;
            appearance: none;
            background: #333;
            outline: none;
            border-radius: 3px;
        }
        .speed-slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 16px;
            height: 16px;
            border-radius: 50%;
            background: #3366ff;
            cursor: pointer;
        }
        .speed-slider::-moz-range-thumb {
            width: 16px;
            height: 16px;
            border-radius: 50%;
            background: #3366ff;
            cursor: pointer;
            border: none;
        }
        .speed-value {
            min-width: 40px;
            text-align: center;
            font-size: 14px;
        }
    </style>
</head>
<body>
    <div class="instructions">
        <p>🖱️ Вращайте: ЛКМ<br>📦 Приближайте: Колесико<br>🚀 Перемещайте: ПКМ</p>
    </div>
    
    <div class="controls">
        <h2>Солнечная система</h2>
        <button id="toggleEpicycles">Эпициклы</button>
        <button id="toggleOrbits">Орбиты</button>
        <button id="toggleLabels">Подписи</button>
        <button id="togglePause">Пауза</button>
        <div class="speed-control">
            <span>Скорость:</span>
            <input type="range" id="speedSlider" class="speed-slider" min="0" max="200" value="100">
            <span id="speedValue" class="speed-value">100%</span>
        </div>
    </div>

    <div id="planetLabels"></div>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.min.js"></script>

    <script>
        // Сцена
        const scene = new THREE.Scene();
        
        // Камера
        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        camera.position.z = 50;
        
        // Рендерер
        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setPixelRatio(window.devicePixelRatio);
        document.body.appendChild(renderer.domElement);
        
        // Управление
        const controls = new THREE.OrbitControls(camera, renderer.domElement);
        controls.enableDamping = true;
        controls.dampingFactor = 0.05;
        
        // Освещение
        const ambientLight = new THREE.AmbientLight(0x333333);
        scene.add(ambientLight);
        
        // Яркий свет от Солнца
        const sunLight = new THREE.PointLight(0xffffff, 2.5, 500, 1.5);
        scene.add(sunLight);
        
        // Дополнительное освещение для лучшего эффекта
        const fillLight = new THREE.DirectionalLight(0xffffff, 0.3);
        fillLight.position.set(0, 1, 0);
        scene.add(fillLight);
        
        // Переменные состояния
        let showEpicycles = true;
        let showOrbits = true;
        let isPaused = false;
        let showLabels = true;
        let speedMultiplier = 1.0;
        
        // Создание контейнера для подписей
        const planetLabelsContainer = document.getElementById('planetLabels');
        
        // Создание небесных тел
        function createCelestialBody(radius, color, emissive = null) {
            const geometry = new THREE.SphereGeometry(radius, 32, 32);
            const material = new THREE.MeshPhongMaterial({ 
                color: color,
                emissive: emissive || color,
                emissiveIntensity: 0.3
            });
            return new THREE.Mesh(geometry, material);
        }
        
        // Солнце с ярким свечением
        const sun = createCelestialBody(5, 0xffff00, 0xff6600);
        
        // Создаем эффект свечения для Солнца
        const sunGlowGeometry = new THREE.SphereGeometry(5.5, 32, 32);
        const sunGlowMaterial = new THREE.MeshBasicMaterial({
            color: 0xff9900,
            transparent: true,
            opacity: 0.3
        });
        const sunGlow = new THREE.Mesh(sunGlowGeometry, sunGlowMaterial);
        scene.add(sunGlow);
        
        scene.add(sun);
        
        // Планеты и их параметры
        const planets = [
            { 
                name: 'Меркурий', 
                radius: 0.4, 
                distance: 10, 
                color: 0x888888, 
                orbitSpeed: 0.02,
                epicycleRadius: 1.5,
                epicycleSpeed: 0.08,
                hasEpicycle: true,
                info: 'Ближайшая к Солнцу планета. Температура поверхности от -180°C до +430°C.'
            },
            { 
                name: 'Венера', 
                radius: 0.6, 
                distance: 15, 
                color: 0xffaa66, 
                orbitSpeed: 0.015,
                epicycleRadius: 1.8,
                epicycleSpeed: 0.06,
                hasEpicycle: true,
                info: 'Вторая планета от Солнца. Атмосфера состоит в основном из углекислого газа.'
            },
            { 
                name: 'Земля', 
                radius: 0.6, 
                distance: 20, 
                color: 0x3366ff, 
                orbitSpeed: 0.012,
                epicycleRadius: 0,
                epicycleSpeed: 0,
                hasEpicycle: false,
                info: 'Третья планета от Солнца. Единственное известное небесное тело, населенное живыми организмами.',
                hasMoon: true,
                moonRadius: 0.15,
                moonDistance: 1.2,
                moonSpeed: 0.05,
                moonColor: 0xcccccc,
                moonName: 'Луна',
                moonInfo: 'Естественный спутник Земли. Единственное небесное тело, на котором побывал человек.'
            },
            { 
                name: 'Марс', 
                radius: 0.5, 
                distance: 25, 
                color: 0xff6633, 
                orbitSpeed: 0.01,
                epicycleRadius: 2.2,
                epicycleSpeed: 0.04,
                hasEpicycle: true,
                info: 'Четвертая планета от Солнца. Известен как "Красная планета" из-за оксида железа на поверхности.'
            },
            { 
                name: 'Юпитер', 
                radius: 1.2, 
                distance: 35, 
                color: 0xffcc99, 
                orbitSpeed: 0.006,
                epicycleRadius: 2.5,
                epicycleSpeed: 0.03,
                hasEpicycle: true,
                info: 'Крупнейшая планета Солнечной системы. Газовый гигант с заметным Большим Красным Пятном.'
            },
            { 
                name: 'Сатурн', 
                radius: 1.0, 
                distance: 45, 
                color: 0xffdd66, 
                orbitSpeed: 0.004,
                epicycleRadius: 2.8,
                epicycleSpeed: 0.025,
                hasEpicycle: true,
                info: 'Вторая по величине планета. Известен своими кольцами, состоящими из частиц льда и камня.'
            }
        ];
        
        const planetMeshes = [];
        const epicycleLines = [];
        const orbitLines = [];
        const planetLabels = [];
        const moonLabels = [];
        
        // Создание подписи для планеты
        function createPlanetLabel(planetName) {
            const label = document.createElement('div');
            label.className = 'planet-label';
            label.textContent = planetName;
            planetLabelsContainer.appendChild(label);
            return label;
        }
        
        // Создание Луны
        function createMoon(radius, color) {
            const geometry = new THREE.SphereGeometry(radius, 16, 16);
            const material = new THREE.MeshPhongMaterial({ 
                color: color,
                emissiveIntensity: 0.1
            });
            return new THREE.Mesh(geometry, material);
        }
        
        // Создание планет и их орбит
        planets.forEach((planet, index) => {
            // Планета
            const planetMesh = createCelestialBody(planet.radius, planet.color);
            scene.add(planetMesh);
            
            // Подпись планеты
            const label = createPlanetLabel(planet.name);
            planetLabels.push(label);
            
            // Создание Луны для Земли
            let moon = null;
            let moonLabel = null;
            let moonAngle = Math.random() * Math.PI * 2;
            if (planet.hasMoon) {
                moon = createMoon(planet.moonRadius, planet.moonColor);
                planetMesh.add(moon); // Добавляем луну как дочерний элемент Земли
                
                // Создаем подпись для Луны
                moonLabel = createPlanetLabel(planet.moonName);
                moonLabels.push({
                    label: moonLabel,
                    moon: moon
                });
            }
            
            // Линия эпицикла (только для планет с эпициклом)
            let epicycleLine = null;
            if (planet.hasEpicycle) {
                const epicycleLineGeometry = new THREE.BufferGeometry();
                const epicycleLineMaterial = new THREE.LineBasicMaterial({ 
                    color: 0x00ff00, 
                    transparent: true,
                    opacity: 0.5
                });
                epicycleLine = new THREE.Line(epicycleLineGeometry, epicycleLineMaterial);
                scene.add(epicycleLine);
            }
            epicycleLines.push(epicycleLine);
            
            // Линия орбитальной траектории
            const orbitPoints = [];
            for (let i = 0; i <= 64; i++) {
                const angle = (i / 64) * Math.PI * 2;
                orbitPoints.push(new THREE.Vector3(
                    Math.cos(angle) * planet.distance,
                    0,
                    Math.sin(angle) * planet.distance
                ));
            }
            const orbitGeometry = new THREE.BufferGeometry().setFromPoints(orbitPoints);
            const orbitMaterial = new THREE.LineBasicMaterial({ 
                color: 0xffffff, 
                transparent: true,
                opacity: 0.3
            });
            const orbitLine = new THREE.Line(orbitGeometry, orbitMaterial);
            scene.add(orbitLine);
            orbitLines.push(orbitLine);
            
            planetMeshes.push({
                mesh: planetMesh,
                epicycleLine: epicycleLine,
                label: label,
                moon: moon,
                moonLabel: moonLabel,
                ...planet,
                orbitAngle: Math.random() * Math.PI * 2,
                epicycleAngle: Math.random() * Math.PI * 2,
                moonAngle: moonAngle
            });
        });
        
        // Кольца Сатурна
        const saturnRingsGeometry = new THREE.RingGeometry(1.2, 2.0, 32);
        const saturnRingsMaterial = new THREE.MeshBasicMaterial({ 
            color: 0xffdd99, 
            side: THREE.DoubleSide,
            transparent: true,
            opacity: 0.8
        });
        const saturnRings = new THREE.Mesh(saturnRingsGeometry, saturnRingsMaterial);
        saturnRings.rotation.x = Math.PI / 3;
        planetMeshes[5].mesh.add(saturnRings);
        
        // Звездное небо
        function createStars() {
            const starsGeometry = new THREE.BufferGeometry();
            const starsMaterial = new THREE.PointsMaterial({
                color: 0xffffff,
                size: 0.1,
                sizeAttenuation: true
            });
            
            const starsVertices = [];
            for (let i = 0; i < 10000; i++) {
                const x = (Math.random() - 0.5) * 2000;
                const y = (Math.random() - 0.5) * 2000;
                const z = (Math.random() - 0.5) * 2000;
                starsVertices.push(x, y, z);
            }
            
            starsGeometry.setAttribute('position', new THREE.Float32BufferAttribute(starsVertices, 3));
            return new THREE.Points(starsGeometry, starsMaterial);
        }
        
        scene.add(createStars());
        
        // Обновление позиций планет
        function updatePlanetPositions() {
            planetMeshes.forEach(planet => {
                if (!isPaused) {
                    planet.orbitAngle += planet.orbitSpeed * speedMultiplier;
                    // Обновляем угол эпицикла только для планет с эпициклом
                    if (planet.hasEpicycle) {
                        planet.epicycleAngle += planet.epicycleSpeed * speedMultiplier;
                    }
                }
                
                if (planet.hasEpicycle) {
                    // Для планет с эпициклом: центр эпицикла движется по основной орбите
                    const centerX = Math.cos(planet.orbitAngle) * planet.distance;
                    const centerZ = Math.sin(planet.orbitAngle) * planet.distance;
                    
                    // Положение планеты на эпицикле
                    const planetX = centerX + Math.cos(planet.epicycleAngle) * planet.epicycleRadius;
                    const planetZ = centerZ + Math.sin(planet.epicycleAngle) * planet.epicycleRadius;
                    
                    // Обновление позиции планеты
                    planet.mesh.position.set(planetX, 0, planetZ);
                    
                    // Обновление линии эпицикла
                    if (showEpicycles && planet.epicycleLine) {
                        const epicyclePoints = [];
                        for (let i = 0; i <= 32; i++) {
                            const angle = (i / 32) * Math.PI * 2;
                            epicyclePoints.push(new THREE.Vector3(
                                centerX + Math.cos(angle) * planet.epicycleRadius,
                                0,
                                centerZ + Math.sin(angle) * planet.epicycleRadius
                            ));
                        }
                        planet.epicycleLine.geometry.setFromPoints(epicyclePoints);
                        planet.epicycleLine.visible = true;
                    } else if (planet.epicycleLine) {
                        planet.epicycleLine.visible = false;
                    }
                } else {
                    // Для Земли (без эпицикла): простое круговое движение
                    const planetX = Math.cos(planet.orbitAngle) * planet.distance;
                    const planetZ = Math.sin(planet.orbitAngle) * planet.distance;
                    
                    // Обновление позиции планеты
                    planet.mesh.position.set(planetX, 0, planetZ);
                }
            });
            
            // Обновление видимости орбит
            orbitLines.forEach(line => {
                line.visible = showOrbits;
            });
        }
        
        // Обновление позиций лун
        function updateMoons() {
            planetMeshes.forEach(planet => {
                if (planet.hasMoon && planet.moon && !isPaused) {
                    // Обновляем угол вращения Луны
                    planet.moonAngle += planet.moonSpeed * speedMultiplier;
                    
                    // Позиция Луны относительно Земли
                    const moonX = Math.cos(planet.moonAngle) * planet.moonDistance;
                    const moonZ = Math.sin(planet.moonAngle) * planet.moonDistance;
                    
                    // Устанавливаем позицию Луны относительно Земли
                    planet.moon.position.set(moonX, 0, moonZ);
                }
            });
        }
        
        // Обновление позиций подписей планет и лун
        function updateLabels() {
            planetMeshes.forEach(planet => {
                // Получаем позицию планеты в мировых координатах
                const position = new THREE.Vector3();
                planet.mesh.getWorldPosition(position);
                
                // Проецируем 3D координаты в 2D (экранные координаты)
                position.project(camera);
                
                // Преобразуем в координаты экрана
                const x = (position.x * 0.5 + 0.5) * window.innerWidth;
                const y = -(position.y * 0.5 - 0.5) * window.innerHeight;
                
                // Обновляем позицию подписи планеты
                if (planet.label) {
                    planet.label.style.left = `${x}px`;
                    planet.label.style.top = `${y}px`;
                    planet.label.style.display = showLabels ? 'block' : 'none';
                }
                
                // Обновляем позицию подписи луны, если она есть
                if (planet.hasMoon && planet.moonLabel) {
                    const moonPosition = new THREE.Vector3();
                    planet.moon.getWorldPosition(moonPosition);
                    
                    moonPosition.project(camera);
                    
                    const moonX = (moonPosition.x * 0.5 + 0.5) * window.innerWidth;
                    const moonY = -(moonPosition.y * 0.5 - 0.5) * window.innerHeight;
                    
                    planet.moonLabel.style.left = `${moonX}px`;
                    planet.moonLabel.style.top = `${moonY}px`;
                    planet.moonLabel.style.display = showLabels ? 'block' : 'none';
                }
            });
        }
        
        // Обработчики событий для кнопок
        const epicyclesButton = document.getElementById('toggleEpicycles');
        const orbitsButton = document.getElementById('toggleOrbits');
        const labelsButton = document.getElementById('toggleLabels');
        const pauseButton = document.getElementById('togglePause');
        const speedSlider = document.getElementById('speedSlider');
        const speedValue = document.getElementById('speedValue');
        
        epicyclesButton.addEventListener('click', function() {
            showEpicycles = !showEpicycles;
            this.classList.toggle('button-active', !showEpicycles);
        });
        
        orbitsButton.addEventListener('click', function() {
            showOrbits = !showOrbits;
            this.classList.toggle('button-active', !showOrbits);
        });
        
        labelsButton.addEventListener('click', function() {
            showLabels = !showLabels;
            this.classList.toggle('button-active', !showLabels);
        });
        
        pauseButton.addEventListener('click', function() {
            isPaused = !isPaused;
            this.textContent = isPaused ? 'Продолжить' : 'Пауза';
            this.classList.toggle('button-active', isPaused);
        });
        
        // Обработчик изменения скорости
        speedSlider.addEventListener('input', function() {
            const value = parseInt(this.value);
            speedMultiplier = value / 100;
            speedValue.textContent = value + '%';
        });
        
        // Анимация
        function animate() {
            requestAnimationFrame(animate);
            
            // Вращение Солнца
            sun.rotation.y += 0.005 * speedMultiplier;
            sunGlow.rotation.y += 0.003 * speedMultiplier;
            
            // Обновление позиций планет
            updatePlanetPositions();
            
            // Обновление позиций лун
            updateMoons();
            
            // Обновление подписей планет и лун
            updateLabels();
            
            controls.update();
            renderer.render(scene, camera);
        }
        
        // Обработка изменения размера окна
        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });
        
        animate();
    </script>
</body>
</html>
