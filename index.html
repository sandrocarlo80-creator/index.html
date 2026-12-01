<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DJ FRANK • Radio Corigliano Scalo</title>
  <style>
    :root {
      --cyan: #00f0ff;
      --pink: #ff1e8a;
      --gold: #ffbe0b;
      --bg-dark: #070913;
      --panel: rgba(13, 17, 34, 0.88);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      color: #ffffff;
      background:
        radial-gradient(circle at 20% 20%, rgba(255, 30, 138, 0.22), transparent 45%),
        radial-gradient(circle at 80% 80%, rgba(0, 240, 255, 0.22), transparent 45%),
        linear-gradient(160deg, #050711 0%, #0d1229 50%, #060814 100%);
      overflow-x: hidden;
      padding: 16px;
    }

    /* Griglia laser sottile di sfondo */
    body::before {
      content: "";
      position: fixed;
      inset: 0;
      background-image:
        linear-gradient(rgba(0, 240, 255, 0.04) 1px, transparent 1px),
        linear-gradient(90deg, rgba(0, 240, 255, 0.04) 1px, transparent 1px);
      background-size: 32px 32px;
      pointer-events: none;
      z-index: 0;
    }

    .console-frame {
      position: relative;
      z-index: 1;
      width: 100%;
      max-width: 680px;
      background: var(--panel);
      border-radius: 24px;
      padding: 24px 20px;
      border: 1px solid rgba(255, 255, 255, 0.14);
      box-shadow:
        0 25px 60px rgba(0, 0, 0, 0.75),
        inset 0 1px 0 rgba(255, 255, 255, 0.15);
    }

    /* Barra superiore stile broadcast */
    .top-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 18px;
      padding-bottom: 12px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.09);
    }

    .on-air {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 6px 14px;
      border-radius: 999px;
      background: rgba(255, 30, 138, 0.16);
      border: 1px solid rgba(255, 30, 138, 0.6);
      color: #ff7ab8;
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 1.8px;
      text-transform: uppercase;
    }

    .rec-dot {
      width: 9px;
      height: 9px;
      border-radius: 50%;
      background: #ff1e8a;
      box-shadow: 0 0 12px #ff1e8a;
      animation: pulseRec 1.1s infinite;
    }

    @keyframes pulseRec {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.3; transform: scale(0.75); }
    }

    .bpm-tag {
      font-family: 'Courier New', monospace;
      font-size: 12px;
      font-weight: 700;
      color: var(--cyan);
      background: rgba(0, 240, 255, 0.08);
      border: 1px solid rgba(0, 240, 255, 0.3);
      padding: 5px 12px;
      border-radius: 8px;
      letter-spacing: 1px;
    }

    /* Display centrale DJ */
    .display-screen {
      background: linear-gradient(180deg, rgba(5, 8, 20, 0.95), rgba(14, 21, 46, 0.95));
      border: 1px solid rgba(0, 240, 255, 0.25);
      border-radius: 16px;
      padding: 18px 14px;
      text-align: center;
      margin-bottom: 20px;
      box-shadow: inset 0 0 25px rgba(0, 240, 255, 0.08);
    }

    .dj-title {
      font-size: 2.5rem;
      font-weight: 900;
      letter-spacing: 3px;
      text-transform: uppercase;
      background: linear-gradient(90deg, #ffffff, var(--cyan), #ff6eb4, var(--gold), #ffffff);
      background-size: 250% auto;
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      animation: flowTitle 4.5s linear infinite;
      line-height: 1.1;
    }

    @keyframes flowTitle {
      0% { background-position: 0% center; }
      100% { background-position: 250% center; }
    }

    .radio-name {
      margin-top: 6px;
      font-size: 0.95rem;
      font-weight: 700;
      letter-spacing: 2.2px;
      color: #bfe9ff;
      text-transform: uppercase;
    }

    /* Consolle con 2 piatti + mixer centrale */
    .deck-grid {
      display: grid;
      grid-template-columns: 1fr auto 1fr;
      align-items: center;
      gap: 14px;
      margin-bottom: 20px;
    }

    .jog-box {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
    }

    .jog-wheel {
      position: relative;
      width: 112px;
      height: 112px;
      border-radius: 50%;
      background:
        radial-gradient(circle, #0d1224 0 18px, #00f0ff 19px 21px, #121626 22px 34px, #252b42 35px 36px, #111524 37px 48px, #252b42 49px 50px, #0b0e19 51px 100%);
      border: 3px solid rgba(0, 240, 255, 0.55);
      box-shadow: 0 0 22px rgba(0, 240, 255, 0.25);
      animation: spinDeck 4s linear infinite;
    }

    .jog-wheel.right {
      border-color: rgba(255, 30, 138, 0.6);
      box-shadow: 0 0 22px rgba(255, 30, 138, 0.25);
      animation-duration: 3.6s;
    }

    .jog-wheel::after {
      content: "";
      position: absolute;
      top: 10px;
      left: 50%;
      transform: translateX(-50%);
      width: 6px;
      height: 16px;
      border-radius: 4px;
      background: #ffffff;
      box-shadow: 0 0 8px #ffffff;
    }

    @keyframes spinDeck {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }

    .deck-label {
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 1.4px;
      color: #8fa9c9;
      text-transform: uppercase;
    }

    /* Mixer centrale con fader animati */
    .mixer-center {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 14px;
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid rgba(255, 255, 255, 0.09);
      border-radius: 14px;
      padding: 12px 14px;
    }

    .fader-track {
      position: relative;
      width: 8px;
      height: 82px;
      background: #060812;
      border-radius: 6px;
      border: 1px solid rgba(255, 255, 255, 0.14);
    }

    .fader-knob {
      position: absolute;
      left: 50%;
      transform: translateX(-50%);
      width: 20px;
      height: 12px;
      border-radius: 3px;
      background: linear-gradient(180deg, #ffffff, #9fb4cc);
      box-shadow: 0 0 8px rgba(0, 240, 255, 0.6);
      animation: moveFader1 3.2s ease-in-out infinite alternate;
    }

    .fader-knob.ch2 {
      animation: moveFader2 2.7s ease-in-out infinite alternate;
    }

    @keyframes moveFader1 {
      0% { top: 10px; }
      100% { top: 54px; }
    }

    @keyframes moveFader2 {
      0% { top: 50px; }
      100% { top: 12px; }
    }

    /* Analizzatore di spettro a barre LED */
    .spectrum {
      height: 54px;
      display: flex;
      align-items: flex-end;
      justify-content: center;
      gap: 5px;
      background: rgba(5, 8, 18, 0.9);
      border: 1px solid rgba(255, 255, 255, 0.08);
      border-radius: 12px;
      padding: 8px 12px;
      margin-bottom: 16px;
    }

    .spec-bar {
      width: 7px;
      height: 10px;
      border-radius: 4px;
      background: linear-gradient(to top, #00f59b 0%, #00e5ff 55%, #ffbe0b 80%, #ff1e8a 100%);
      animation: beatPulse 0.95s ease-in-out infinite;
    }

    .spec-bar:nth-child(2n) { animation-duration: 0.78s; }
    .spec-bar:nth-child(3n) { animation-duration: 1.12s; }
    .spec-bar:nth-child(4n) { animation-delay: 0.2s; }
    .spec-bar:nth-child(5n) { animation-delay: 0.35s; }
    .spec-bar:nth-child(7n) { animation-delay: 0.15s; }

    @keyframes beatPulse {
      0%, 100% { height: 10px; }
      50% { height: 36px; }
    }

    /* Striscia benvenuto */
    .welcome-strip {
      text-align: center;
      font-size: 0.92rem;
      color: #e4f1ff;
      background: rgba(255, 255, 255, 0.05);
      border-radius: 12px;
      padding: 11px 14px;
      line-height: 1.45;
    }

    @media (max-width: 480px) {
      .dj-title { font-size: 2rem; }
      .jog-wheel { width: 88px; height: 88px; }
      .deck-grid { gap: 8px; }
    }
  </style>
</head>
<body>
  <div class="console-frame">
    <div class="top-bar">
      <div class="on-air">
        <span class="rec-dot"></span>
        LIVE STREAM • ON AIR
      </div>
      <div class="bpm-tag">128 BPM • STEREO</div>
    </div>

    <div class="display-screen">
      <div class="dj-title">DJ FRANK</div>
      <div class="radio-name">Radio Corigliano Scalo</div>
    </div>

    <div class="deck-grid" aria-hidden="true">
      <div class="jog-box">
        <div class="jog-wheel"></div>
        <div class="deck-label">Deck A</div>
      </div>

      <div class="mixer-center">
        <div class="fader-track"><div class="fader-knob"></div></div>
        <div class="fader-track"><div class="fader-knob ch2"></div></div>
      </div>

      <div class="jog-box">
        <div class="jog-wheel right"></div>
        <div class="deck-label">Deck B</div>
      </div>
    </div>

    <div class="spectrum" aria-hidden="true">
      <div class="spec-bar"></div>
      <div class="spec-bar"></div>
      <div class="spec-bar"></div>
      <div class="spec-bar"></div>
      <div class="spec-bar"></div>
      <div class="spec-bar"></div>
      <div class="spec-bar"></div>
      <div class="spec-bar"></div>
      <div class="spec-bar"></div>
      <div class="spec-bar"></div>
      <div class="spec-bar"></div>
      <div class="spec-bar"></div>
      <div class="spec-bar"></div>
      <div class="spec-bar"></div>
      <div class="spec-bar"></div>
      <div class="spec-bar"></div>
    </div>

    <div class="welcome-strip">
      Benvenuti nella stanza! Musica selezionata, energia e buona compagnia con <strong>DJ FRANK</strong>.
    </div>
  </div>
</body>
</html>
