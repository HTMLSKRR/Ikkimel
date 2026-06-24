<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Toms und Meikes Ikkimel Ranking</title>
    <style>
        body {
            /* Magischer, tieferer Sternenhimmel-Verlauf */
            background: radial-gradient(circle at center, #7dd3fc 0%, #38bdf8 40%, #0c4a6e 100%);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: white;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
            margin: 0;
            min-height: 100vh;
            position: relative;
            overflow-x: hidden;
        }

        /* Container für den Sternenhimmel */
        .stars-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none; /* Klicks gehen hindurch */
            z-index: 0;
            overflow: hidden;
        }

        /* Einzelne Sterne-Stile */
        .star {
            position: absolute;
            background-color: white;
            border-radius: 50%;
            box-shadow: 0 0 10px 2px rgba(255, 255, 255, 0.7);
            animation: pulse 4s infinite ease-in-out;
        }

        /* Die GROSSEN Sterne */
        .star-large {
            filter: drop-shadow(0 0 15px white);
            animation: slow-glow 8s infinite alternate ease-in-out;
        }

        /* Die KLEINEN funkelnden Partikel */
        .star-tiny {
            animation: twinkle 3s infinite ease-in-out;
        }

        /* Sternenstaub-Partikel */
        .star-dust {
            background-color: #fef08a; /* Zartes Gold */
            animation: slow-drift 15s infinite linear;
        }

        /* Animationen */
        @keyframes pulse {
            0%, 100% { transform: scale(0.9); opacity: 0.6; }
            50% { transform: scale(1.1); opacity: 0.9; }
        }

        @keyframes slow-glow {
            0% { transform: scale(1) rotate(0deg); opacity: 0.7; filter: drop-shadow(0 0 10px white); }
            100% { transform: scale(1.2) rotate(5deg); opacity: 1; filter: drop-shadow(0 0 25px gold); }
        }

        @keyframes twinkle {
            0%, 100% { opacity: 0; }
            50% { opacity: 0.8; }
        }

        @keyframes slow-drift {
            0% { transform: translate(0, 0) scale(1); }
            100% { transform: translate(50px, 30px) scale(0.8); }
        }

        /* Spiel-Inhalte (über den Sternen) */
        h1 {
            color: #1e3a8a;
            margin-bottom: 30px;
            text-shadow: 0 2px 4px rgba(255, 255, 255, 0.8);
            z-index: 1;
            text-align: center;
        }

        .container {
            display: flex;
            gap: 40px;
            max-width: 1200px;
            width: 100%;
            justify-content: center;
            z-index: 1;
        }

        .panel {
            background: rgba(255, 255, 255, 0.2); /* Stark transparent für Sternenblick */
            backdrop-filter: blur(10px); /* Stärkerer Unschärfeeffekt */
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 12px 40px 0 rgba(0, 0, 0, 0.2);
            border: 1px solid rgba(255, 255, 255, 0.3);
            width: 45%;
            min-height: 500px;
        }

        h2 {
            font-size: 1.2rem;
            color: #bae6fd;
            border-bottom: 2px solid rgba(186, 230, 253, 0.4);
            padding-bottom: 10px;
            margin-top: 0;
            text-shadow: 0 1px 2px rgba(0,0,0,0.3);
        }

        #answers-zone {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            align-content: flex-start;
        }

        .draggable {
            background-color: #38bdf8;
            color: white;
            padding: 10px 15px;
            border-radius: 6px;
            cursor: grab;
            font-weight: bold;
            user-select: none;
            box-shadow: 0 4px 6px rgb(245, 124, 198);
            transition: transform 0.2s, background-color 0.2s;
        }

        .draggable:active {
            cursor: grabbing;
            transform: scale(0.95);
        }

        #slots-zone {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .slot-row {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .slot-label {
            font-weight: bold;
            width: 80px;
            color: #f1f5f9;
            text-shadow: 0 1px 2px rgba(236, 27, 191, 0.3);
        }

        .dropzone {
            flex-grow: 1;
            min-height: 44px;
            background-color: rgba(241, 245, 249, 0.4);
            border: 2px dashed #93c5fd;
            border-radius: 6px;
            display: flex;
            align-items: center;
            padding: 2px 10px;
            transition: background-color 0.2s, border-color 0.2s;
        }

        .dropzone.hovered {
            background-color: rgba(186, 230, 253, 0.7);
            border-color: #0ea5e9;
        }
    </style>
</head>
<body>

    <div class="stars-container" id="stars-bg"></div>

    <h1>Toms und Meikes Ikkimel Popstar Ranking</h1>

    <div class="container">
        <div class="panel">
            <h2>Plätze (Ziele)</h2>
            <div id="slots-zone"></div>
        </div>

        <div class="panel">
            <h2>Antworten (Ziehen)</h2>
            <div id="answers-zone"></div>
        </div>
    </div>

    <script>
        // Automatische Erzeugung der Sterne
        const bg = document.getElementById('stars-bg');

        // 1. Die GROSSEN, dominanten Sterne (feste Positionen für visuelle Tiefe)
        const largeStarsCount = 8;
        for (let i = 0; i < largeStarsCount; i++) {
            const star = document.createElement('div');
            star.className = 'star star-large';
            const size = Math.random() * 20 + 25; // Größe zwischen 25px und 45px
            star.style.width = `${size}px`;
            star.style.height = `${size}px`;
            // Zufällige, aber weit verteilte Positionen
            star.style.left = `${Math.random() * 90 + 5}%`;
            star.style.top = `${Math.random() * 90 + 5}%`;
            star.style.animationDelay = `${Math.random() * 5}s`;
            bg.appendChild(star);
        }

        // 2. Die MITTLEREN Sterne
        for (let i = 0; i < 20; i++) {
            const star = document.createElement('div');
            star.className = 'star';
            const size = Math.random() * 8 + 6; // Größe zwischen 6px und 14px
            star.style.width = `${size}px`;
            star.style.height = `${size}px`;
            star.style.left = `${Math.random() * 100}%`;
            star.style.top = `${Math.random() * 100}%`;
            star.style.animationDelay = `${Math.random() * 3}s`;
            bg.appendChild(star);
        }

        // 3. Die KLEINEN, funkelnden Partikel
        for (let i = 0; i < 40; i++) {
            const star = document.createElement('div');
            star.className = 'star star-tiny';
            const size = Math.random() * 3 + 2; // Größe zwischen 2px und 5px
            star.style.width = `${size}px`;
            star.style.height = `${size}px`;
            star.style.left = `${Math.random() * 100}%`;
            star.style.top = `${Math.random() * 100}%`;
            star.style.animationDelay = `${Math.random() * 2}s`;
            bg.appendChild(star);
        }

        // 4. Sternenstaub (zartes Gold, treibend)
        for (let i = 0; i < 15; i++) {
            const dust = document.createElement('div');
            dust.className = 'star star-dust';
            const size = Math.random() * 6 + 4; // Größe zwischen 4px und 10px
            dust.style.width = `${size}px`;
            dust.style.height = `${size}px`;
            dust.style.left = `${Math.random() * 100}%`;
            dust.style.top = `${Math.random() * 100}%`;
            dust.style.animationDelay = `${Math.random() * 4}s`;
            bg.appendChild(dust);
        }

        // Generiere 14 Plätze
        const slotsZone = document.getElementById('slots-zone');
        for (let i = 1; i <= 14; i++) {
            const row = document.createElement('div');
            row.className = 'slot-row';
            
            const label = document.createElement('div');
            label.className = 'slot-label';
            label.innerText = `Platz ${i}:`;
            
            const dropzone = document.createElement('div');
            dropzone.className = 'dropzone';
            dropzone.dataset.slot = i;
            
            row.appendChild(label);
            row.appendChild(dropzone);
            slotsZone.appendChild(row);
        }

        // Generiere 14 Antworten
        const answersZone = document.getElementById('answers-zone');
        // Beispielliste für Antworten (ähnlich dem Bild)
        const answerTexts = [
            "Whos", "Was", "Face", "Schere", "Koko", "today", "Tipps",
            "Country", "Mami", "Gift", "Eier", "Wander", "Kink", "Ran"
        ];
        
        for (let i = 0; i < 14; i++) {
            const answer = document.createElement('div');
            answer.className = 'draggable';
            answer.draggable = true;
            answer.id = `antwort-${i+1}`;
            answer.innerText = `${i+1}. ${answerTexts[i]}`;
            
            answersZone.appendChild(answer);
        }

        // Drag and Drop Logik
        const draggables = document.querySelectorAll('.draggable');
        const dropzones = document.querySelectorAll('.dropzone');
        const answersContainer = document.getElementById('answers-zone');

        draggables.forEach(draggable => {
            draggable.addEventListener('dragstart', () => {
                draggable.classList.add('dragging');
            });

            draggable.addEventListener('dragend', () => {
                draggable.classList.remove('dragging');
            });
        });

        [...dropzones, answersContainer].forEach(zone => {
            zone.addEventListener('dragover', (e) => {
                e.preventDefault();
                if(zone.classList.contains('dropzone')) {
                    zone.classList.add('hovered');
                }
            });

            zone.addEventListener('dragleave', () => {
                zone.classList.remove('hovered');
            });

            zone.addEventListener('drop', (e) => {
                e.preventDefault();
                zone.classList.remove('hovered');
                const draggedElement = document.querySelector('.dragging');
                
                if (draggedElement) {
                    if (zone.classList.contains('dropzone') && zone.children.length > 0) {
                        return; 
                    }
                    zone.appendChild(draggedElement);
                }
            });
        });
    </script>

</body>
</html>
