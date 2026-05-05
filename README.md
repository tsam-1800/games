<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Neon Horizon Racer</title>
    <style>
        body { margin: 0; background: #000; overflow: hidden; touch-action: none; font-family: 'Courier New', Courier; }
        canvas { display: block; background: #111; }
        #ui { position: absolute; top: 20px; left: 20px; color: #0ff; font-size: 24px; pointer-events: none; text-shadow: 0 0 10px #0ff; }
    </style>
</head>
<body>
    <div id="ui">DISTANCE: 0km</div>
    <canvas id="gameCanvas"></canvas>

    <script>
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const ui = document.getElementById('ui');

        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;

        // --- Game State ---
        let speed = 0;
        let maxSpeed = 15;
        let distance = 0;
        let playerX = canvas.width / 2;
        let targetX = canvas.width / 2;
        let traffic = [];
        let isGameOver = false;
        const keys = {};

        // --- Input Handling ---
        window.addEventListener('keydown', e => keys[e.code] = true);
        window.addEventListener('keyup', e => keys[e.code] = false);
        window.addEventListener('mousemove', e => targetX = e.clientX);
        window.addEventListener('touchmove', e => { e.preventDefault(); targetX = e.touches[0].clientX; });

        function spawnTraffic() {
            if (Math.random() < 0.03 && traffic.length < 6) {
                const laneWidth = 100;
                const centerX = canvas.width / 2;
                // Three lanes: -1, 0, 1
                const lane = Math.floor(Math.random() * 3) - 1; 
                traffic.push({
                    lane: lane,
                    y: 0, // Starts at the "horizon"
                    scale: 0.1, // Small at first
                    speed: 2 + Math.random() * 3,
                    color: `hsl(${Math.random() * 360}, 70%, 50%)`
                });
            }
        }

        function update() {
            if (isGameOver) return;

            // 1. Player Speed & Movement
            if (keys['ArrowUp'] || keys['KeyW']) speed += 0.2;
            else speed *= 0.98; // Natural friction
            speed = Math.min(speed, maxSpeed);

            // Smooth Steering
            playerX += (targetX - playerX) * 0.15;

            // 2. Traffic Logic (Pseudo-3D)
            spawnTraffic();
            traffic.forEach((car, i) => {
                car.y += (speed - car.speed) * 0.5;
                car.scale = (car.y / canvas.height) * 1.5; // Gets bigger as it approaches

                // Calculate screen X based on perspective
                const horizonX = canvas.width / 2;
                const laneOffset = car.lane * 150 * car.scale;
                car.screenX = horizonX + laneOffset;

                // Collision Detection
                if (car.y > canvas.height * 0.7 && Math.abs(car.screenX - playerX) < 50 * car.scale) {
                    isGameOver = true;
                }

                if (car.y > canvas.height + 100 || car.y < -100) traffic.splice(i, 1);
            });

            distance += speed / 100;
            ui.innerText = `DISTANCE: ${distance.toFixed(2)}km`;
        }

        function draw() {
            ctx.fillStyle = '#111';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            // Draw Pseudo-3D Road
            ctx.fillStyle = '#333';
            ctx.beginPath();
            ctx.moveTo(canvas.width / 2 - 20, canvas.height * 0.2); // Horizon
            ctx.lineTo(canvas.width / 2 + 20, canvas.height * 0.2);
            ctx.lineTo(canvas.width * 0.9, canvas.height); // Bottom Right
            ctx.lineTo(canvas.width * 0.1, canvas.height); // Bottom Left
            ctx.fill();

            // Draw Lane Markers (Moving)
            ctx.strokeStyle = '#fff';
            ctx.setLineDash([20, 40]);
            ctx.lineDashOffset = -distance * 100;
            ctx.lineWidth = 5;
            ctx.beginPath();
            ctx.moveTo(canvas.width / 2, canvas.height * 0.2);
            ctx.lineTo(canvas.width / 2, canvas.height);
            ctx.stroke();

            // Draw Traffic
            traffic.forEach(car => {
                const w = 60 * car.scale;
                const h = 40 * car.scale;
                ctx.fillStyle = car.color;
                ctx.fillRect(car.screenX - w/2, canvas.height * 0.2 + car.y, w, h);
            });

            // Draw Player Car
            const pW = 80;
            const pH = 50;
            ctx.fillStyle = isGameOver ? '#555' : '#ff0033';
            ctx.fillRect(playerX - pW/2, canvas.height - 100, pW, pH);
            // Windshield
            ctx.fillStyle = '#000';
            ctx.fillRect(playerX - pW/2 + 10, canvas.height - 95, pW - 20, 15);

            if (isGameOver) {
                ctx.fillStyle = 'rgba(0,0,0,0.8)';
                ctx.fillRect(0, 0, canvas.width, canvas.height);
                ctx.fillStyle = '#fff';
                ctx.textAlign = 'center';
                ctx.font = '30px Courier';
                ctx.fillText("CRASHED", canvas.width/2, canvas.height/2);
                ctx.font = '15px Courier';
                ctx.fillText("TAP OR CLICK TO RESTART", canvas.width/2, canvas.height/2 + 40);
            }
        }

        function loop() { update(); draw(); requestAnimationFrame(loop); }
        window.addEventListener('mousedown', () => { if(isGameOver) location.reload(); });
        window.addEventListener('touchstart', () => { if(isGameOver) location.reload(); });
        loop();
    </script>
</body>
</html>
