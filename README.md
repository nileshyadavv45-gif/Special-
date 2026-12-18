<!--
  Project: Secret Birthday Gift
  Author: @saklin_01
-->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="author" content="@saklin_01" />
  <title>Happy Birthday 🎂</title>
  <link href="https://fonts.googleapis.com/css2?family=Bubblegum+Sans&family=Chewy&family=Comic+Neue:wght@700&family=Courier+Prime:ital,wght@0,400;0,700;1,400;1,700&family=DynaPuff:wght@600;700&family=Fredoka:wght@600;700;800;900&family=Great+Vibes&family=Playfair+Display:wght@400;600;700;900&family=Poppins:wght@400;500;600;700&family=Sniglet:wght@800&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="style.css" />
</head>
<body>

  <!-- Ambient Warm Candlelight & Rose Petal Layer -->
  <div id="bg-ambient"></div>

  <!-- Shinchan Date Verification Screen -->
  <div id="quiz-screen">
    <div class="quiz-card" id="quiz-card">
      
      <!-- Left Side: Scalloped Cameo Frame with Shinchan GIF -->
      <div class="quiz-visual-side">
        <span class="cameo-star s1">★</span>
        <span class="cameo-star s2">★</span>
        <span class="cameo-star s3">★</span>
        <span class="cameo-star s4">★</span>
        <span class="cameo-star s5">★</span>
        <span class="cameo-star s6">★</span>

        <div class="rosette-cameo">
          <svg class="rosette-svg" viewBox="0 0 340 340" aria-hidden="true">
            <path class="rosette-petals" d="M 40 18 Q 56.3 5, 72.5 18 Q 88.8 5, 105.0 18 Q 121.3 5, 137.5 18 Q 153.8 5, 170.0 18 Q 186.3 5, 202.5 18 Q 218.8 5, 235.0 18 Q 251.3 5, 267.5 18 Q 283.8 5, 300.0 18 Q 335 7, 322 40 Q 335 56.3, 322 72.5 Q 335 88.8, 322 105.0 Q 335 121.3, 322 137.5 Q 335 153.8, 322 170.0 Q 335 186.3, 322 202.5 Q 335 218.8, 322 235.0 Q 335 251.3, 322 267.5 Q 335 283.8, 322 300.0 Q 335 333, 300 322 Q 283.8 335, 267.5 322 Q 251.3 335, 235.0 322 Q 218.8 335, 202.5 322 Q 186.3 335, 170.0 322 Q 153.8 335, 137.5 322 Q 121.3 335, 105.0 322 Q 88.8 335, 72.5 322 Q 56.3 335, 40.0 322 Q 5 333, 18 300 Q 5 283.8, 18 267.5 Q 5 251.3, 18 235.0 Q 5 218.8, 18 202.5 Q 5 186.3, 18 170.0 Q 5 153.8, 18 137.5 Q 5 121.3, 18 105.0 Q 5 88.8, 18 72.5 Q 5 56.3, 18 40.0 Q 5 7, 40 18 Z" />
            <rect x="36" y="36" width="268" height="268" rx="18" ry="18" class="rosette-ring-outer" />
            <rect x="44" y="44" width="252" height="252" rx="14" ry="14" class="rosette-ring-inner" />
          </svg>
          <div class="shinchan-box">
            <img id="shinchan-img" src="assets/shinchan-birthday.png" alt="Shinchan Birthday" />
          </div>
        </div>
      </div>

      <!-- Right Side: Passcode Style Date Writing & Round Keypad -->
      <div class="quiz-input-side">
        <!-- Organic Torn Deckle Paper Divider -->
        <svg class="torn-deckle" viewBox="0 0 30 1000" preserveAspectRatio="none" aria-hidden="true">
          <path d="M 30 0 L 16 70 L 26 150 L 12 250 L 25 350 L 10 450 L 26 560 L 12 660 L 26 770 L 14 880 L 27 1000 L 30 1000 Z" fill="#9983b3" />
        </svg>

        <div class="passcode-container">
          <div class="passcode-header">
            <h3 id="quiz-title">Enter a passcode</h3>
            <p id="quiz-text">Enter the 4-digit secret passcode 💖</p>
          </div>

          <!-- 4 Passcode Boxes (Matching Reference Exactly) -->
          <div class="passcode-boxes-wrap">
            <div class="passcode-box" id="b0"></div>
            <div class="passcode-box" id="b1"></div>
            <div class="passcode-box" id="b2"></div>
            <div class="passcode-box" id="b3"></div>
          </div>

          <!-- Virtual Circular Keypad (Reference Aesthetic) -->
          <div class="keypad" id="keypad">
            <button class="key-btn" onclick="pressKey('1')"><span>1</span></button>
            <button class="key-btn" onclick="pressKey('2')"><span>2</span></button>
            <button class="key-btn" onclick="pressKey('3')"><span>3</span></button>
            <button class="key-btn" onclick="pressKey('4')"><span>4</span></button>
            <button class="key-btn" onclick="pressKey('5')"><span>5</span></button>
            <button class="key-btn" onclick="pressKey('6')"><span>6</span></button>
            <button class="key-btn" onclick="pressKey('7')"><span>7</span></button>
            <button class="key-btn" onclick="pressKey('8')"><span>8</span></button>
            <button class="key-btn" onclick="pressKey('9')"><span>9</span></button>
            <button class="key-btn key-action" onclick="deleteDigit()">⌫</button>
            <button class="key-btn" onclick="pressKey('0')"><span>0</span></button>
            <button class="key-btn key-submit" onclick="submitBirthdayDate()">💖</button>
          </div>

          <button id="retry-btn" class="hidden-btn" onclick="resetQuiz()">Try Again 🔄</button>
        </div>
      </div>

    </div>
  </div>

  <!-- Surprise Question Screen (Gingham Tablecloth & Dancing Shinchan Card) -->
  <div id="surprise-screen" class="hidden-screen">
    <div class="gingham-stage">
      <div class="surprise-paper-card">
        
        <!-- Decorative Sprinkled Stars inside Card -->
        <span class="card-bg-star cs1">✦</span>
        <span class="card-bg-star cs2">★</span>
        <span class="card-bg-star cs3">✦</span>
        <span class="card-bg-star cs4">★</span>
        <span class="card-bg-star cs5">✦</span>
        <span class="card-bg-star cs6">★</span>
        <span class="card-bg-star cs7">✦</span>
        <span class="card-bg-star cs8">★</span>

        <!-- Curved Arched Title: "I have made something for you" / "Are you really excited?" -->
        <div class="curved-title-wrap">
          <svg class="curved-title-svg" viewBox="0 0 960 190" preserveAspectRatio="xMidYMid meet">
            <path id="arch-path" d="M 50,155 Q 480,65 910,155" fill="none" />
            <text class="arched-text">
              <textPath id="arch-text-path" href="#arch-path" xlink:href="#arch-path" startOffset="50%" text-anchor="middle">
                I have made something for you
              </textPath>
            </text>
          </svg>
        </div>

        <!-- Center: Shinchan Dancing GIF -->
        <div class="dance-gif-wrap">
          <img id="dance-gif" src="assets/shinchan-dance.gif" alt="Shinchan Dancing" />
        </div>

        <!-- Question Prompt: "Do you wanna see it ?" -->
        <h2 class="prompt-text" id="surprise-prompt">Do you wanna see it ?</h2>

        <!-- Red Capsule YES / NO Buttons (Matching Reference Image) -->
        <div class="surprise-btn-group">
          <button id="btn-yes" class="pill-btn yes-btn" onclick="handleChoice('yes')">
            <span class="btn-shine-tr"></span>
            <span class="btn-label">YES</span>
            <span class="btn-shine-bl"></span>
          </button>
          <button id="btn-no" class="pill-btn no-btn" onclick="handleChoice('no')">
            <span class="btn-shine-tr"></span>
            <span class="btn-label">NO</span>
            <span class="btn-shine-bl"></span>
          </button>
        </div>

      </div>
    </div>
  </div>

  <!-- Mystery Gift Boxes Screen (3 Floating Heart Gift Boxes Matching Screenshot) -->
  <div id="gift-screen" class="hidden-screen">
    <!-- Decorative Sprinkled Stars (Inspired by Passcode Wallpaper in a romantic pastel style) -->
    <span class="gift-bg-star gs1">✦</span>
    <span class="gift-bg-star gs2">★</span>
    <span class="gift-bg-star gs3">✦</span>
    <span class="gift-bg-star gs4">★</span>
    <span class="gift-bg-star gs5">✦</span>
    <span class="gift-bg-star gs6">★</span>
    <span class="gift-bg-star gs7">✦</span>
    <span class="gift-bg-star gs8">★</span>
    <span class="gift-bg-star gs9">✦</span>
    <span class="gift-bg-star gs10">★</span>

    <div class="gift-stage">
      
      <!-- 3 Floating Mystery Heart Boxes Row -->
      <div class="mystery-boxes-row">
        <!-- Reusable Heart Box Asset in hidden SVG defs -->
        <svg style="display:none">
          <defs>
            <filter id="neon-glow-def" x="-20%" y="-20%" width="140%" height="140%">
              <feGaussianBlur stdDeviation="3.5" result="blur"/>
              <feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge>
            </filter>
            <pattern id="heart-dots-def" width="14" height="14" patternUnits="userSpaceOnUse">
              <circle cx="7" cy="7" r="2.2" fill="#8f0f20" opacity="0.55"/>
            </pattern>
            <g id="heart-box-asset">
              <g class="box-rays">
                <line x1="20" y1="45" x2="6" y2="35" stroke="#f48fb1" stroke-width="3" stroke-linecap="round" />
                <line x1="12" y1="85" x2="0" y2="85" stroke="#f48fb1" stroke-width="3" stroke-linecap="round" />
                <line x1="24" y1="130" x2="10" y2="142" stroke="#f48fb1" stroke-width="3" stroke-linecap="round" />
                <line x1="45" y1="175" x2="35" y2="190" stroke="#f48fb1" stroke-width="3" stroke-linecap="round" />
                <line x1="240" y1="45" x2="254" y2="35" stroke="#f48fb1" stroke-width="3" stroke-linecap="round" />
                <line x1="248" y1="85" x2="260" y2="85" stroke="#f48fb1" stroke-width="3" stroke-linecap="round" />
                <line x1="236" y1="130" x2="250" y2="142" stroke="#f48fb1" stroke-width="3" stroke-linecap="round" />
                <line x1="215" y1="175" x2="225" y2="190" stroke="#f48fb1" stroke-width="3" stroke-linecap="round" />
                <line x1="85" y1="12" x2="80" y2="0" stroke="#f48fb1" stroke-width="3" stroke-linecap="round" />
                <line x1="175" y1="12" x2="180" y2="0" stroke="#f48fb1" stroke-width="3" stroke-linecap="round" />
              </g>
              <path d="M 30,85 C 30,135 130,185 130,185 C 130,185 230,135 230,85 L 230,115 C 230,165 130,212 130,212 C 130,212 30,165 30,115 Z" fill="#6d0a17" />
              <path d="M 30,105 C 30,155 130,202 130,202 C 130,202 230,155 230,105 L 230,115 C 230,165 130,212 130,212 C 130,212 30,165 30,115 Z" fill="#500610" />
              <path class="box-lid" d="M 130,180 C 130,180 30,130 30,80 C 30,42 60,25 90,25 C 112,25 125,40 130,52 C 135,40 148,25 170,25 C 200,25 230,42 230,80 C 230,130 130,180 130,180 Z" fill="#c9172f" />
              <path d="M 130,180 C 130,180 30,130 30,80 C 30,42 60,25 90,25 C 112,25 125,40 130,52 C 135,40 148,25 170,25 C 200,25 230,42 230,80 C 230,130 130,180 130,180 Z" fill="url(#heart-dots-def)" />
              <path d="M 85,25 Q 110,95 140,175 L 122,176 Q 95,95 68,27 Z" fill="#ea2440" opacity="0.9" />
              <path d="M 175,25 Q 150,95 120,175 L 138,176 Q 165,95 192,27 Z" fill="#ea2440" opacity="0.9" />
              <g class="box-bow">
                <path d="M 130,95 C 105,72 78,82 84,102 C 89,116 112,110 130,98 C 148,110 171,116 176,102 C 182,82 155,72 130,95 Z" fill="none" stroke="#ffffff" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round" filter="url(#neon-glow-def)" />
                <circle cx="130" cy="97" r="7.5" fill="#ffffff" filter="url(#neon-glow-def)" />
                <path d="M 126,102 Q 115,130 102,148 Q 112,142 128,112" fill="none" stroke="#ffffff" stroke-width="3.5" stroke-linecap="round" filter="url(#neon-glow-def)" />
                <path d="M 134,102 Q 145,130 158,148 Q 148,142 132,112" fill="none" stroke="#ffffff" stroke-width="3.5" stroke-linecap="round" filter="url(#neon-glow-def)" />
              </g>
            </g>
          </defs>
        </svg>

        <!-- Box 1 -->
        <div class="mystery-box-item float-box-1" onclick="openMysteryBox(1)">
          <div class="heart-box-visual">
            <svg class="heart-box-svg" viewBox="0 0 260 220"><use href="#heart-box-asset"/></svg>
          </div>
        </div>

        <!-- Box 2 -->
        <div class="mystery-box-item float-box-2" onclick="openMysteryBox(2)">
          <div class="heart-box-visual">
            <svg class="heart-box-svg" viewBox="0 0 260 220"><use href="#heart-box-asset"/></svg>
          </div>
        </div>

        <!-- Box 3 -->
        <div class="mystery-box-item float-box-3" onclick="openMysteryBox(3)">
          <div class="heart-box-visual">
            <svg class="heart-box-svg" viewBox="0 0 260 220"><use href="#heart-box-asset"/></svg>
          </div>
        </div>
      </div>

      <!-- Aesthetic Framed Shinchan Cameo Mascot -->
      <div class="mystery-shinchan-frame">
        <span class="cameo-decor-star c-star1">✦</span>
        <span class="cameo-decor-star c-star2">✦</span>
        <div class="shinchan-cameo-inner">
          <img src="assets/shinchan-gift.gif" alt="Shinchan Blushing Gift" />
        </div>
      </div>

      <!-- Bottom Prompt Text -->
      <div class="mystery-prompt-wrap">
        <h2 class="mystery-title">Tap on the mystery box</h2>
        <p class="mystery-subtitle">to unlock your gifts!</p>
      </div>

    </div>

    <!-- Special Box 1: Clothesline Hanging Memories Board (Matching Reference Image 2) -->
    <div id="memories-modal" class="gift-modal memories-board-overlay hidden">
      <div class="memories-backdrop" onclick="closeMemoriesModal()">
        <!-- Sprinkled Pastel Twinkling Stars in Background (matching other screens) -->
        <span class="mem-bg-star mbs1">✦</span>
        <span class="mem-bg-star mbs2">★</span>
        <span class="mem-bg-star mbs3">✦</span>
        <span class="mem-bg-star mbs4">★</span>
        <span class="mem-bg-star mbs5">✦</span>
        <span class="mem-bg-star mbs6">★</span>
        <span class="mem-bg-star mbs7">✦</span>
        <span class="mem-bg-star mbs8">★</span>
        <span class="mem-bg-star mbs9">✦</span>
        <span class="mem-bg-star mbs10">★</span>
      </div>

      <div class="memories-board-container" id="memories-board-container">
        <!-- Close Button -->
        <button class="memories-board-close" onclick="closeMemoriesModal()" title="Close Memories">✕</button>

        <!-- Scrapbook Letter Cutout Tiles: M E M O R I E S -->
        <div class="scrapbook-title-row">
          <div class="letter-tile lt-1"><span>M</span></div>
          <div class="letter-tile lt-2"><span>E</span></div>
          <div class="letter-tile lt-3"><span>M</span></div>
          <div class="letter-tile lt-4"><span>O</span></div>
          <div class="letter-tile lt-5"><span>R</span></div>
          <div class="letter-tile lt-6"><span>I</span></div>
          <div class="letter-tile lt-7"><span>E</span></div>
          <div class="letter-tile lt-8"><span>S</span></div>
          <span class="title-sparkle-star">✦</span>
        </div>

        <!-- Clothesline Garland Stage -->
        <div class="clothesline-stage">
          <!-- Fairy Lights Hanging Wire SVG with glowing light bulbs -->
          <svg class="clothesline-wire-svg" viewBox="0 0 1200 80" preserveAspectRatio="none">
            <path d="M 0,22 Q 300,52 600,26 Q 900,52 1200,22" fill="none" stroke="#6d4c41" stroke-width="2.5" />
            <!-- Glowing hanging bulbs along the wire -->
            <g class="wire-bulb" transform="translate(130, 36)">
              <rect x="-2" y="-12" width="4" height="6" fill="#3e2723" />
              <circle cx="0" cy="0" r="9" fill="#ffee58" opacity="0.95" />
              <circle cx="0" cy="0" r="15" fill="#ffd54f" opacity="0.3" />
            </g>
            <g class="wire-bulb" transform="translate(370, 46)">
              <rect x="-2" y="-12" width="4" height="6" fill="#3e2723" />
              <circle cx="0" cy="0" r="9" fill="#ffee58" opacity="0.95" />
              <circle cx="0" cy="0" r="15" fill="#ffd54f" opacity="0.3" />
            </g>
            <g class="wire-bulb" transform="translate(610, 34)">
              <rect x="-2" y="-12" width="4" height="6" fill="#3e2723" />
              <circle cx="0" cy="0" r="9" fill="#ffee58" opacity="0.95" />
              <circle cx="0" cy="0" r="15" fill="#ffd54f" opacity="0.3" />
            </g>
            <g class="wire-bulb" transform="translate(850, 46)">
              <rect x="-2" y="-12" width="4" height="6" fill="#3e2723" />
              <circle cx="0" cy="0" r="9" fill="#ffee58" opacity="0.95" />
              <circle cx="0" cy="0" r="15" fill="#ffd54f" opacity="0.3" />
            </g>
            <g class="wire-bulb" transform="translate(1070, 30)">
              <rect x="-2" y="-12" width="4" height="6" fill="#3e2723" />
              <circle cx="0" cy="0" r="9" fill="#ffee58" opacity="0.95" />
              <circle cx="0" cy="0" r="15" fill="#ffd54f" opacity="0.3" />
            </g>
          </svg>

          <!-- Horizontal Clothesline Photos Track -->
          <div class="clothesline-photos-track" id="clothesline-photos-track">
            
            <!-- Photo 1: Anya Birthday Cake -->
            <div class="hanging-polaroid-item tilt-left" onclick="focusHangingPhoto(this)">
              <div class="wooden-clothespin">
                <span class="peg-slit"></span>
                <span class="peg-spring"></span>
              </div>
              <div class="gingham-frame">
                <div class="photo-inner-box">
                  <img src="assets/memory1.jpg" alt="Anya with Birthday Cake" />
                </div>
                <div class="photo-caption-tag">Waku Waku Cake! 🎂</div>
              </div>
            </div>

            <!-- Red Bow Deco -->
            <div class="line-deco-element bow-deco">🎀</div>

            <!-- Photo 2: Anya Smug Heh Face -->
            <div class="hanging-polaroid-item tilt-right" onclick="focusHangingPhoto(this)">
              <div class="wooden-clothespin">
                <span class="peg-slit"></span>
                <span class="peg-spring"></span>
              </div>
              <div class="gingham-frame">
                <div class="photo-inner-box">
                  <img src="assets/memory2.jpg" alt="Anya Smug Heh Face" />
                </div>
                <div class="photo-caption-tag">Heh! Peanuts & Gift 🎁</div>
              </div>
            </div>

            <!-- Red Hibiscus Flower Deco -->
            <div class="line-deco-element flower-deco">🌺</div>

            <!-- Photo 3: Anya with Chimera & Balloons -->
            <div class="hanging-polaroid-item tilt-straight" onclick="focusHangingPhoto(this)">
              <div class="wooden-clothespin">
                <span class="peg-slit"></span>
                <span class="peg-spring"></span>
              </div>
              <div class="gingham-frame">
                <div class="photo-inner-box">
                  <img src="assets/memory3.jpg" alt="Anya with Chimera Plushie" />
                </div>
                <div class="photo-caption-tag">Best Friend Chimera! 🎈</div>
              </div>
            </div>

            <!-- Red Bow Deco -->
            <div class="line-deco-element bow-deco">🎀</div>

            <!-- Photo 4: Anya Blowing Birthday Candles -->
            <div class="hanging-polaroid-item tilt-left" onclick="focusHangingPhoto(this)">
              <div class="wooden-clothespin">
                <span class="peg-slit"></span>
                <span class="peg-spring"></span>
              </div>
              <div class="gingham-frame">
                <div class="photo-inner-box">
                  <img src="assets/memory4.jpg" alt="Anya Blowing Out Candles" />
                </div>
                <div class="photo-caption-tag">Make A Wish 🕯️✨</div>
              </div>
            </div>

            <!-- Red Hibiscus Flower Deco -->
            <div class="line-deco-element flower-deco">🌺</div>

            <!-- Photo 5: Anya Secret Spy with Bond -->
            <div class="hanging-polaroid-item tilt-right" onclick="focusHangingPhoto(this)">
              <div class="wooden-clothespin">
                <span class="peg-slit"></span>
                <span class="peg-spring"></span>
              </d
