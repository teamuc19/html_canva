<slot /> <!-- Platzhalter für den Inhalt der aktuellen Seite (z. B. +page.svelte) -->

<style>
  /* Globale Styles für die gesamte Seite */
  :global(html, body) {
    margin: 0;
    padding: 0;
    height: 100%;
    overflow: hidden;

    /* Hintergrundfarbe als Fallback, falls das Bild nicht geladen wird */
    background: #0f1224;
  }
</style>