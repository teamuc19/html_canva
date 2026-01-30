<script>
  import { onMount } from "svelte";

  // Referenzen auf Canvas und Zeichenkontext
  let canvas;
  let ctx;

  // Array für alle Schneeflocken
  let snowflakes = [];
  const INITIAL_FLAKES = 50;

  // Erzeugt eine neue Schneeflocke mit zufälligen Eigenschaften
  function createSnowflake(
    x = Math.random() * window.innerWidth,
    y = Math.random() * window.innerHeight
  ) {
    return {
      x,
      y,
      size: Math.random() * 4 + 2,       // Größe der Flocke
      speed: Math.random() * 1.5 + 0.5,  // Fallgeschwindigkeit
      drift: Math.random() * 1 - 0.5     // Seitliche Bewegung
    };
  }

  // Zeichnet eine Schneeflocke als sechszackige Form
  function drawSnowflake(flake) {
    ctx.strokeStyle = "rgba(255,255,255,0.85)";
    ctx.lineWidth = 1;
    ctx.beginPath();

    // Sechs Linien in 60°-Schritten erzeugen Sternform
    for (let i = 0; i < 6; i++) {
      const angle = (Math.PI / 3) * i;
      ctx.moveTo(flake.x, flake.y);
      ctx.lineTo(
        flake.x + Math.cos(angle) * flake.size * 4,
        flake.y + Math.sin(angle) * flake.size * 4
      );
    }

    ctx.stroke();
  }

  // Passt die Canvas-Größe an die Fenstergröße an
  function resizeCanvas() {
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
  }

  // Wird ausgeführt, sobald die Komponente im DOM ist
  onMount(() => {
    // Initialisierung des 2D-Zeichenkontexts
    ctx = canvas.getContext("2d");
    resizeCanvas();

    // Erzeugt die anfängliche Anzahl an Schneeflocken
    for (let i = 0; i < INITIAL_FLAKES; i++) {
      snowflakes.push(createSnowflake());
    }

    // Hintergrundbild laden
    const bg = new Image();
    bg.src = "/berg.jpg";

    // Haupt-Animationsschleife
    function animate() {
      // Hintergrund zeichnen (Bild oder Fallback-Farbe)
      if (bg.complete && bg.naturalWidth !== 0) {
        ctx.drawImage(bg, 0, 0, canvas.width, canvas.height);
        ctx.fillStyle = "rgba(0,0,0,0.2)";
        ctx.fillRect(0, 0, canvas.width, canvas.height);
      } else {
        ctx.fillStyle = "#0f1224";
        ctx.fillRect(0, 0, canvas.width, canvas.height);
      }

      // Titeltext auf dem Canvas
      ctx.font = "bold 70px 'Poppins', sans-serif";
      ctx.fillStyle = "rgba(255,255,255,0.9)";
      ctx.textAlign = "center";
      ctx.textBaseline = "top";
      ctx.fillText("LET IT SNOW", canvas.width / 2, 50);

      // Bewegung und Zeichnen aller Schneeflocken
      for (let flake of snowflakes) {
        flake.y += flake.speed;
        flake.x += flake.drift;

        // Schneeflocken erscheinen erneut, wenn sie den Bildschirm verlassen
        if (flake.y > canvas.height) flake.y = 0;
        if (flake.x > canvas.width) flake.x = 0;
        if (flake.x < 0) flake.x = canvas.width;

        drawSnowflake(flake);
      }

      // Nächsten Frame anfordern
      requestAnimationFrame(animate);
    }

    // Animation starten, sobald das Bild geladen ist
    bg.onload = animate;
    bg.onerror = animate;

    // Klick auf das Canvas erzeugt neue Schneeflocken
    canvas.addEventListener("click", (e) => {
      snowflakes.push(createSnowflake(e.clientX, e.clientY));
    });

    // Canvas passt sich bei Fensteränderung an
    window.addEventListener("resize", resizeCanvas);
  });
</script>

<svelte:head>
  <!-- Google Font für den Canvas-Text -->
  <link
    href="https://fonts.googleapis.com/css2?family=Poppins:wght@700&display=swap"
    rel="stylesheet"
  >
</svelte:head>

<!-- Canvas-Element -->
<canvas bind:this={canvas}></canvas>

<style>
  canvas {
    display: block;
    cursor: crosshair;
  }
</style>