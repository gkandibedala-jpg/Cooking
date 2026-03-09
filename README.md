<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Recipe Ingredients</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      min-height: 100vh;
      background-color: #f5efe6;
      background-image:
        radial-gradient(ellipse at 20% 20%, rgba(210,160,90,0.15) 0%, transparent 60%),
        radial-gradient(ellipse at 80% 80%, rgba(180,100,60,0.1) 0%, transparent 60%);
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: 'DM Sans', sans-serif;
      padding: 2rem;
    }

    .card {
      background: #fffdf8;
      border-radius: 4px;
      max-width: 480px;
      width: 100%;
      padding: 3rem 3rem 2.5rem;
      box-shadow: 0 2px 6px rgba(80,40,10,0.06), 0 12px 48px rgba(80,40,10,0.1);
      position: relative;
      overflow: hidden;
      animation: fadeUp 0.6s ease both;
    }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(24px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    /* decorative corner strip */
    .card::before {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 5px;
      background: linear-gradient(90deg, #c47d3a, #e8a55a, #c47d3a);
    }

    /* watermark icon */
    .card::after {
      content: '⚑';
      position: absolute;
      bottom: -10px; right: 16px;
      font-size: 9rem;
      color: rgba(196,125,58,0.06);
      line-height: 1;
      pointer-events: none;
      user-select: none;
    }

    .label {
      font-size: 0.65rem;
      font-weight: 500;
      letter-spacing: 0.22em;
      text-transform: uppercase;
      color: #c47d3a;
      margin-bottom: 0.4rem;
    }

    .title {
      font-family: 'Playfair Display', serif;
      font-size: 2rem;
      color: #2c1a0e;
      line-height: 1.2;
      margin-bottom: 0.3rem;
    }

    .subtitle {
      font-size: 0.8rem;
      color: #9e8070;
      font-style: italic;
      margin-bottom: 1.8rem;
    }

    .meta {
      display: flex;
      gap: 1.5rem;
      margin-bottom: 2rem;
      padding-bottom: 1.5rem;
      border-bottom: 1px solid #e8ddd2;
    }

    .meta-item {
      display: flex;
      flex-direction: column;
      gap: 2px;
    }

    .meta-item span:first-child {
      font-size: 0.6rem;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: #c47d3a;
      font-weight: 500;
    }

    .meta-item span:last-child {
      font-family: 'Playfair Display', serif;
      font-size: 1.1rem;
      color: #2c1a0e;
    }

    /* Servings adjuster */
    .servings-control {
      display: flex;
      align-items: center;
      gap: 8px;
      margin-top: 2px;
    }

    .adj-btn {
      width: 22px; height: 22px;
      border-radius: 50%;
      border: 1.5px solid #c47d3a;
      background: transparent;
      color: #c47d3a;
      font-size: 1rem;
      cursor: pointer;
      display: flex; align-items: center; justify-content: center;
      line-height: 1;
      transition: background 0.2s, color 0.2s;
      padding-bottom: 1px;
    }
    .adj-btn:hover { background: #c47d3a; color: #fff; }

    #serving-count {
      font-family: 'Playfair Display', serif;
      font-size: 1.1rem;
      color: #2c1a0e;
      min-width: 16px;
      text-align: center;
    }

    /* Section headers */
    .section-title {
      font-size: 0.6rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: #c47d3a;
      font-weight: 500;
      margin-bottom: 0.9rem;
    }

    /* Ingredient list */
    .ingredients {
      list-style: none;
      margin-bottom: 2rem;
    }

    .ingredients li {
      display: flex;
      align-items: baseline;
      gap: 0.8rem;
      padding: 0.55rem 0;
      border-bottom: 1px dashed #ecddd0;
      cursor: pointer;
      transition: opacity 0.2s;
      animation: fadeUp 0.5s ease both;
    }

    .ingredients li:nth-child(1) { animation-delay: 0.05s; }
    .ingredients li:nth-child(2) { animation-delay: 0.10s; }
    .ingredients li:nth-child(3) { animation-delay: 0.15s; }
    .ingredients li:nth-child(4) { animation-delay: 0.20s; }
    .ingredients li:nth-child(5) { animation-delay: 0.25s; }
    .ingredients li:nth-child(6) { animation-delay: 0.30s; }
    .ingredients li:nth-child(7) { animation-delay: 0.35s; }

    .ingredients li:last-child { border-bottom: none; }

    .ingredients li.checked {
      opacity: 0.38;
    }

    .check-box {
      width: 16px; height: 16px;
      border-radius: 3px;
      border: 1.5px solid #d4b49a;
      flex-shrink: 0;
      display: flex; align-items: center; justify-content: center;
      transition: background 0.2s, border-color 0.2s;
      margin-top: 2px;
    }

    .ingredients li.checked .check-box {
      background: #c47d3a;
      border-color: #c47d3a;
    }

    .check-box svg { display: none; }
    .ingredients li.checked .check-box svg { display: block; }

    .qty {
      font-family: 'Playfair Display', serif;
      font-size: 0.9rem;
      color: #c47d3a;
      min-width: 52px;
      flex-shrink: 0;
    }

    .ing-name {
      font-size: 0.88rem;
      color: #3a2215;
      flex: 1;
    }

    .ing-note {
      font-size: 0.75rem;
      color: #a08878;
      font-style: italic;
    }

    /* Notes */
    .notes-box {
      background: #fdf3e7;
      border-left: 3px solid #c47d3a;
      padding: 0.9rem 1rem;
      border-radius: 0 4px 4px 0;
    }

    .notes-box p {
      font-size: 0.8rem;
      color: #6b4a30;
      line-height: 1.6;
      font-style: italic;
    }

    /* Footer */
    .card-footer {
      margin-top: 2rem;
      padding-top: 1.2rem;
      border-top: 1px solid #e8ddd2;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .progress-label {
      font-size: 0.72rem;
      color: #9e8070;
    }

    .progress-bar {
      width: 120px;
      height: 4px;
      background: #ecddd0;
      border-radius: 99px;
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      background: linear-gradient(90deg, #c47d3a, #e8a55a);
      border-radius: 99px;
      transition: width 0.4s ease;
    }
  </style>
</head>
<body>

<div class="card">
  <p class="label">Ingredients</p>
  <h1 class="title">Classic Chicken<br><em>Provençal</em></h1>
  <p class="subtitle">A rustic French countryside favourite</p>

  <div class="meta">
    <div class="meta-item">
      <span>Prep</span>
      <span>20 min</span>
    </div>
    <div class="meta-item">
      <span>Cook</span>
      <span>45 min</span>
    </div>
    <div class="meta-item">
      <span>Servings</span>
      <div class="servings-control">
        <button class="adj-btn" onclick="adjustServings(-1)">−</button>
        <span id="serving-count">4</span>
        <button class="adj-btn" onclick="adjustServings(1)">+</button>
      </div>
    </div>
  </div>

  <p class="section-title">Ingredients List</p>

  <ul class="ingredients" id="ingredients-list">
    <li onclick="toggleCheck(this)">
      <div class="check-box">
        <svg width="10" height="8" viewBox="0 0 10 8" fill="none">
          <path d="M1 4L3.5 6.5L9 1" stroke="white" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </div>
      <span class="qty">4 pcs</span>
      <span class="ing-name">Chicken thighs</span>
      <span class="ing-note">bone-in, skin-on</span>
    </li>
    <li onclick="toggleCheck(this)">
      <div class="check-box">
        <svg width="10" height="8" viewBox="0 0 10 8" fill="none">
          <path d="M1 4L3.5 6.5L9 1" stroke="white" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </div>
      <span class="qty">400 g</span>
      <span class="ing-name">Cherry tomatoes</span>
      <span class="ing-note">halved</span>
    </li>
    <li onclick="toggleCheck(this)">
      <div class="check-box">
        <svg width="10" height="8" viewBox="0 0 10 8" fill="none">
          <path d="M1 4L3.5 6.5L9 1" stroke="white" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </div>
      <span class="qty">1 cup</span>
      <span class="ing-name">Kalamata olives</span>
      <span class="ing-note">pitted</span>
    </li>
    <li onclick="toggleCheck(this)">
      <div class="check-box">
        <svg width="10" height="8" viewBox="0 0 10 8" fill="none">
          <path d="M1 4L3.5 6.5L9 1" stroke="white" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </div>
      <span class="qty">4 cloves</span>
      <span class="ing-name">Garlic</span>
      <span class="ing-note">thinly sliced</span>
    </li>
    <li onclick="toggleCheck(this)">
      <div class="check-box">
        <svg width="10" height="8" viewBox="0 0 10 8" fill="none">
          <path d="M1 4L3.5 6.5L9 1" stroke="white" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </div>
      <span class="qty">½ cup</span>
      <span class="ing-name">Dry white wine</span>
      <span class="ing-note">or chicken stock</span>
    </li>
    <li onclick="toggleCheck(this)">
      <div class="check-box">
        <svg width="10" height="8" viewBox="0 0 10 8" fill="none">
          <path d="M1 4L3.5 6.5L9 1" stroke="white" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </div>
      <span class="qty">2 tbsp</span>
      <span class="ing-name">Fresh thyme</span>
      <span class="ing-note">leaves only</span>
    </li>
    <li onclick="toggleCheck(this)">
      <div class="check-box">
        <svg width="10" height="8" viewBox="0 0 10 8" fill="none">
          <path d="M1 4L3.5 6.5L9 1" stroke="white" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </div>
      <span class="qty">3 tbsp</span>
      <span class="ing-name">Extra virgin olive oil</span>
      <span class="ing-note">for searing</span>
    </li>
  </ul>

  <p class="section-title">Chef's Note</p>
  <div class="notes-box">
    <p>Pat chicken completely dry before searing — moisture is the enemy of a golden crust. Don't rush the initial sear; let the skin release naturally from the pan.</p>
  </div>

  <div class="card-footer">
    <span class="progress-label" id="progress-label">0 of 7 gathered</span>
    <div class="progress-bar">
      <div class="progress-fill" id="progress-fill" style="width: 0%"></div>
    </div>
  </div>
</div>

<script>
  const total = 7;

  function toggleCheck(li) {
    li.classList.toggle('checked');
    updateProgress();
  }

  function updateProgress() {
    const checked = document.querySelectorAll('.ingredients li.checked').length;
    document.getElementById('progress-label').textContent = `${checked} of ${total} gathered`;
    document.getElementById('progress-fill').style.width = `${(checked / total) * 100}%`;
  }

  let servings = 4;
  function adjustServings(delta) {
    servings = Math.max(1, Math.min(20, servings + delta));
    document.getElementById('serving-count').textContent = servings;
  }
</script>

</body>
</html>
