<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LeadForge — Client Intake Form</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --ink: #1a1a1a;
    --ink-soft: #4a4a4a;
    --ink-muted: #8a8a8a;
    --rule: #e0dbd4;
    --cream: #faf8f4;
    --cream-dark: #f0ece4;
    --gold: #b8966e;
    --gold-light: #d4b48a;
    --gold-pale: #f5ede0;
    --teal: #2a6b5c;
    --teal-light: #e8f2ef;
    --white: #ffffff;
    --danger: #c0392b;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--cream);
    color: var(--ink);
    font-size: 15px;
    line-height: 1.6;
    min-height: 100vh;
  }

  /* Progress bar */
  .progress-bar-wrap {
    position: fixed;
    top: 0; left: 0; right: 0;
    height: 3px;
    background: var(--rule);
    z-index: 200;
  }

  .progress-bar-fill {
    height: 100%;
    background: var(--gold);
    transition: width 0.4s ease;
  }

  /* Top nav */
  .topnav {
    position: fixed;
    top: 3px; left: 0; right: 0;
    height: 56px;
    background: var(--cream);
    border-bottom: 1px solid var(--rule);
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 40px;
    z-index: 100;
  }

  .nav-brand {
    font-family: 'Playfair Display', serif;
    font-size: 18px;
    font-weight: 700;
    color: var(--ink);
  }

  .nav-brand span {
    font-family: 'DM Sans', sans-serif;
    font-size: 11px;
    font-weight: 400;
    color: var(--ink-muted);
    letter-spacing: 0.1em;
    text-transform: uppercase;
    margin-left: 10px;
  }

  .nav-steps {
    display: flex;
    align-items: center;
    gap: 6px;
  }

  .nav-step {
    width: 28px;
    height: 28px;
    border-radius: 50%;
    border: 1.5px solid var(--rule);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 11px;
    font-weight: 600;
    color: var(--ink-muted);
    background: var(--white);
    transition: all 0.3s;
  }

  .nav-step.active {
    border-color: var(--gold);
    background: var(--gold);
    color: var(--white);
  }

  .nav-step.done {
    border-color: var(--teal);
    background: var(--teal);
    color: var(--white);
  }

  .nav-step-line {
    width: 20px;
    height: 1px;
    background: var(--rule);
  }

  /* Page layout */
  .page {
    max-width: 680px;
    margin: 0 auto;
    padding: 100px 40px 80px;
  }

  /* Step panels */
  .step-panel {
    display: none;
    animation: fadeUp 0.35s ease both;
  }

  .step-panel.active { display: block; }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(16px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* Step header */
  .step-eyebrow {
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 8px;
  }

  .step-title {
    font-family: 'Playfair Display', serif;
    font-size: 30px;
    font-weight: 700;
    color: var(--ink);
    margin-bottom: 6px;
    line-height: 1.2;
  }

  .step-desc {
    font-size: 14px;
    color: var(--ink-muted);
    margin-bottom: 36px;
    line-height: 1.6;
  }

  /* Form fields */
  .field-group {
    margin-bottom: 24px;
  }

  .field-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 16px;
    margin-bottom: 24px;
  }

  label {
    display: block;
    font-size: 12px;
    font-weight: 600;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: var(--ink-soft);
    margin-bottom: 7px;
  }

  label .req {
    color: var(--gold);
    margin-left: 2px;
  }

  input[type="text"],
  input[type="email"],
  input[type="tel"],
  input[type="url"],
  textarea,
  select {
    width: 100%;
    background: var(--white);
    border: 1px solid var(--rule);
    border-radius: 6px;
    padding: 11px 14px;
    font-family: 'DM Sans', sans-serif;
    font-size: 14px;
    color: var(--ink);
    transition: border-color 0.2s, box-shadow 0.2s;
    outline: none;
    appearance: none;
  }

  input:focus, textarea:focus, select:focus {
    border-color: var(--gold);
    box-shadow: 0 0 0 3px rgba(184,150,110,0.12);
  }

  input.error, textarea.error, select.error {
    border-color: var(--danger);
  }

  textarea {
    resize: vertical;
    min-height: 100px;
    line-height: 1.6;
  }

  select {
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3E%3Cpath d='M1 1l5 5 5-5' stroke='%238a8a8a' stroke-width='1.5' fill='none' stroke-linecap='round'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 14px center;
    padding-right: 36px;
    cursor: pointer;
  }

  .field-hint {
    font-size: 12px;
    color: var(--ink-muted);
    margin-top: 5px;
  }

  .error-msg {
    font-size: 12px;
    color: var(--danger);
    margin-top: 5px;
    display: none;
  }

  .field-group.has-error .error-msg { display: block; }

  /* Pill checkbox group */
  .pill-group {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 4px;
  }

  .pill-option {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 8px 14px;
    border: 1px solid var(--rule);
    border-radius: 100px;
    font-size: 13px;
    color: var(--ink-soft);
    cursor: pointer;
    transition: all 0.15s;
    user-select: none;
    background: var(--white);
  }

  .pill-option:hover {
    border-color: var(--gold-light);
    color: var(--ink);
  }

  .pill-option.selected {
    border-color: var(--gold);
    background: var(--gold-pale);
    color: var(--ink);
    font-weight: 500;
  }

  .pill-option input { display: none; }

  /* Package selector cards */
  .pkg-cards {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 12px;
    margin-bottom: 8px;
  }

  .pkg-card {
    border: 1.5px solid var(--rule);
    border-radius: 10px;
    padding: 16px 14px;
    cursor: pointer;
    transition: all 0.2s;
    background: var(--white);
    user-select: none;
  }

  .pkg-card:hover { border-color: var(--gold-light); transform: translateY(-1px); }

  .pkg-card.selected {
    border-color: var(--gold);
    background: var(--gold-pale);
    transform: translateY(-1px);
  }

  .pkg-card-name {
    font-family: 'Playfair Display', serif;
    font-size: 15px;
    font-weight: 700;
    color: var(--ink);
    margin-bottom: 2px;
  }

  .pkg-card-price {
    font-size: 18px;
    font-weight: 600;
    color: var(--gold);
    margin-bottom: 6px;
  }

  .pkg-card-note {
    font-size: 11px;
    color: var(--ink-muted);
    line-height: 1.4;
  }

  .pkg-card-check {
    width: 18px;
    height: 18px;
    border-radius: 50%;
    border: 1.5px solid var(--rule);
    background: var(--white);
    display: inline-flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 10px;
    transition: all 0.2s;
  }

  .pkg-card.selected .pkg-card-check {
    background: var(--gold);
    border-color: var(--gold);
  }

  .pkg-card.selected .pkg-card-check::after {
    content: '';
    width: 9px;
    height: 5px;
    border-left: 2px solid var(--white);
    border-bottom: 2px solid var(--white);
    transform: rotate(-45deg) translateY(-1px);
  }

  /* Retainer cards */
  .ret-cards {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 12px;
    margin-bottom: 8px;
  }

  .ret-card {
    border: 1.5px solid var(--rule);
    border-radius: 10px;
    padding: 14px;
    cursor: pointer;
    transition: all 0.2s;
    background: var(--white);
    user-select: none;
    text-align: center;
  }

  .ret-card:hover { border-color: var(--teal); }

  .ret-card.selected {
    border-color: var(--teal);
    background: var(--teal-light);
  }

  .ret-card-name {
    font-size: 13px;
    font-weight: 600;
    color: var(--ink);
    margin-bottom: 4px;
  }

  .ret-card-price {
    font-size: 17px;
    font-weight: 600;
    color: var(--teal);
  }

  .ret-card-price span { font-size: 11px; font-weight: 400; color: var(--ink-muted); }

  /* Divider */
  .form-divider {
    border: none;
    border-top: 1px solid var(--rule);
    margin: 28px 0;
  }

  .form-section-label {
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--ink-muted);
    margin-bottom: 16px;
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .form-section-label::after {
    content: '';
    flex: 1;
    height: 1px;
    background: var(--rule);
  }

  /* Scope summary box */
  .scope-box {
    background: var(--ink);
    color: var(--white);
    border-radius: 10px;
    padding: 24px 28px;
    margin-bottom: 28px;
  }

  .scope-box-title {
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--gold-light);
    margin-bottom: 14px;
  }

  .scope-row {
    display: flex;
    justify-content: space-between;
    font-size: 13px;
    color: rgba(255,255,255,0.7);
    padding: 6px 0;
    border-bottom: 1px solid rgba(255,255,255,0.08);
  }

  .scope-row:last-child { border-bottom: none; }
  .scope-row .sval { color: var(--gold-light); font-weight: 500; }

  /* Nav buttons */
  .step-nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: 36px;
    padding-top: 24px;
    border-top: 1px solid var(--rule);
  }

  .btn-back {
    font-size: 13px;
    color: var(--ink-muted);
    background: none;
    border: none;
    cursor: pointer;
    font-family: 'DM Sans', sans-serif;
    display: flex;
    align-items: center;
    gap: 6px;
    transition: color 0.15s;
    padding: 0;
  }

  .btn-back:hover { color: var(--ink); }
  .btn-back::before { content: '←'; font-size: 15px; }

  .btn-next {
    background: var(--ink);
    color: var(--white);
    border: none;
    padding: 13px 32px;
    font-family: 'Playfair Display', serif;
    font-size: 15px;
    font-weight: 600;
    cursor: pointer;
    border-radius: 6px;
    transition: background 0.2s, transform 0.15s;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .btn-next::after { content: '→'; font-size: 16px; }
  .btn-next:hover { background: var(--ink-soft); transform: translateY(-1px); }
  .btn-next:active { transform: translateY(0); }

  .btn-submit {
    background: var(--teal);
    color: var(--white);
    border: none;
    padding: 14px 36px;
    font-family: 'Playfair Display', serif;
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    border-radius: 6px;
    transition: background 0.2s, transform 0.15s;
  }

  .btn-submit:hover { background: #1f5245; transform: translateY(-1px); }

  /* Confirmation screen */
  .confirm-screen {
    text-align: center;
    padding: 40px 20px;
    animation: fadeUp 0.5s ease both;
  }

  .confirm-icon {
    width: 64px;
    height: 64px;
    border-radius: 50%;
    background: var(--teal-light);
    border: 2px solid var(--teal);
    display: flex;
    align-items: center;
    justify-content: center;
    margin: 0 auto 24px;
  }

  .confirm-icon::after {
    content: '';
    width: 24px;
    height: 14px;
    border-left: 3px solid var(--teal);
    border-bottom: 3px solid var(--teal);
    transform: rotate(-45deg) translateY(-3px);
  }

  .confirm-title {
    font-family: 'Playfair Display', serif;
    font-size: 28px;
    font-weight: 700;
    color: var(--ink);
    margin-bottom: 10px;
  }

  .confirm-sub {
    font-size: 14px;
    color: var(--ink-muted);
    margin-bottom: 32px;
    line-height: 1.7;
    max-width: 420px;
    margin-left: auto;
    margin-right: auto;
  }

  .confirm-card {
    background: var(--white);
    border: 1px solid var(--rule);
    border-radius: 10px;
    padding: 24px 28px;
    text-align: left;
    margin-bottom: 24px;
  }

  .confirm-card-title {
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--ink-muted);
    margin-bottom: 14px;
  }

  .confirm-detail {
    display: flex;
    justify-content: space-between;
    font-size: 13px;
    padding: 6px 0;
    border-bottom: 1px solid var(--rule);
    color: var(--ink-soft);
  }

  .confirm-detail:last-child { border-bottom: none; }
  .confirm-detail strong { color: var(--ink); font-weight: 500; }

  .next-steps {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 12px;
    margin-bottom: 28px;
  }

  .next-step {
    background: var(--cream-dark);
    border-radius: 8px;
    padding: 14px;
    text-align: center;
  }

  .next-step-num {
    font-family: 'Playfair Display', serif;
    font-size: 22px;
    font-weight: 700;
    color: var(--gold);
    margin-bottom: 4px;
  }

  .next-step p {
    font-size: 12px;
    color: var(--ink-soft);
    line-height: 1.5;
  }

  /* Char counter */
  .char-counter {
    font-size: 11px;
    color: var(--ink-muted);
    text-align: right;
    margin-top: 4px;
  }
</style>
</head>
<body>

<div class="progress-bar-wrap">
  <div class="progress-bar-fill" id="progress-fill" style="width:20%"></div>
</div>

<nav class="topnav">
  <div class="nav-brand">LeadForge <span>Client Intake</span></div>
  <div class="nav-steps" id="nav-steps">
    <div class="nav-step active" id="ns-1">1</div>
    <div class="nav-step-line"></div>
    <div class="nav-step" id="ns-2">2</div>
    <div class="nav-step-line"></div>
    <div class="nav-step" id="ns-3">3</div>
    <div class="nav-step-line"></div>
    <div class="nav-step" id="ns-4">4</div>
    <div class="nav-step-line"></div>
    <div class="nav-step" id="ns-5">5</div>
  </div>
</nav>

<div class="page">

  <!-- Step 1: Package Selection -->
  <div class="step-panel active" id="step-1">
    <p class="step-eyebrow">Step 1 of 5</p>
    <h1 class="step-title">Your selected package</h1>
    <p class="step-desc">Confirm the website package and care plan you've chosen. This defines the scope of work for your project.</p>

    <p class="form-section-label">Website build package</p>
    <div class="pkg-cards">
      <div class="pkg-card" onclick="selectCard(this,'pkg','Launch','$1,200')">
        <div class="pkg-card-check"></div>
        <div class="pkg-card-name">Launch</div>
        <div class="pkg-card-price">$1,200</div>
        <div class="pkg-card-note">4-page site · Basic SEO · 14-day delivery</div>
      </div>
      <div class="pkg-card" onclick="selectCard(this,'pkg','Grow','$2,500')">
        <div class="pkg-card-check"></div>
        <div class="pkg-card-name">Grow</div>
        <div class="pkg-card-price">$2,500</div>
        <div class="pkg-card-note">6–8 pages · Local SEO · SMS leads · 21 days</div>
      </div>
      <div class="pkg-card" onclick="selectCard(this,'pkg','Dominate','$4,500')">
        <div class="pkg-card-check"></div>
        <div class="pkg-card-name">Dominate</div>
        <div class="pkg-card-price">$4,500</div>
        <div class="pkg-card-note">10–15 pages · CRM · Full SEO · 30 days</div>
      </div>
    </div>
    <p id="pkg-error" style="font-size:12px;color:var(--danger);margin-top:6px;display:none;">Please select a package to continue.</p>

    <hr class="form-divider">
    <p class="form-section-label">Monthly care plan</p>
    <div class="ret-cards">
      <div class="ret-card" onclick="selectCard(this,'ret','Basic Care','$150/mo')">
        <div class="ret-card-name">Basic Care</div>
        <div class="ret-card-price">$150 <span>/ month</span></div>
      </div>
      <div class="ret-card" onclick="selectCard(this,'ret','Growth Care','$299/mo')">
        <div class="ret-card-name">Growth Care</div>
        <div class="ret-card-price">$299 <span>/ month</span></div>
      </div>
      <div class="ret-card" onclick="selectCard(this,'ret','Full Management','$599/mo')">
        <div class="ret-card-name">Full Management</div>
        <div class="ret-card-price">$599 <span>/ month</span></div>
      </div>
    </div>
    <p id="ret-error" style="font-size:12px;color:var(--danger);margin-top:6px;display:none;">Please select a care plan to continue.</p>

    <hr class="form-divider">
    <p class="form-section-label">Add-ons included</p>
    <div class="pill-group" id="addon-pills">
      <label class="pill-option" onclick="this.classList.toggle('selected')"><input type="checkbox">Extra service area page(s)</label>
      <label class="pill-option" onclick="this.classList.toggle('selected')"><input type="checkbox">Google Ads setup</label>
      <label class="pill-option" onclick="this.classList.toggle('selected')"><input type="checkbox">Photo/video coordination</label>
      <label class="pill-option" onclick="this.classList.toggle('selected')"><input type="checkbox">Logo design</label>
      <label class="pill-option" onclick="this.classList.toggle('selected')"><input type="checkbox">GoHighLevel setup</label>
      <label class="pill-option" onclick="this.classList.toggle('selected')"><input type="checkbox">Rush delivery</label>
    </div>

    <div class="step-nav">
      <span></span>
      <button class="btn-next" onclick="goTo(2)">Business Info</button>
    </div>
  </div>

  <!-- Step 2: Business Info -->
  <div class="step-panel" id="step-2">
    <p class="step-eyebrow">Step 2 of 5</p>
    <h1 class="step-title">Your business</h1>
    <p class="step-desc">Tell us about the business we're building for. This becomes the foundation of your website copy and branding.</p>

    <div class="field-row">
      <div class="field-group" id="fg-bizname">
        <label>Business name <span class="req">*</span></label>
        <input type="text" id="bizname" placeholder="e.g. Johnson Roofing LLC">
        <div class="error-msg">Please enter your business name.</div>
      </div>
      <div class="field-group" id="fg-tradetype">
        <label>Trade / service type <span class="req">*</span></label>
        <select id="tradetype">
          <option value="">Select your trade…</option>
          <option>Roofing</option>
          <option>Plumbing</option>
          <option>Electrical</option>
          <option>HVAC</option>
          <option>Painting</option>
          <option>Landscaping / Lawn care</option>
          <option>General contracting / Remodeling</option>
          <option>Flooring</option>
          <option>Concrete / Masonry</option>
          <option>Fencing</option>
          <option>Pest control</option>
          <option>Cleaning services</option>
          <option>Other</option>
        </select>
        <div class="error-msg">Please select your trade.</div>
      </div>
    </div>

    <div class="field-row">
      <div class="field-group" id="fg-owner">
        <label>Owner / contact name <span class="req">*</span></label>
        <input type="text" id="owner" placeholder="First and last name">
        <div class="error-msg">Please enter the owner's name.</div>
      </div>
      <div class="field-group" id="fg-phone">
        <label>Phone number <span class="req">*</span></label>
        <input type="tel" id="phone" placeholder="(702) 555-0100">
        <div class="error-msg">Please enter a phone number.</div>
      </div>
    </div>

    <div class="field-group" id="fg-email">
      <label>Business email <span class="req">*</span></label>
      <input type="email" id="email" placeholder="you@yourbusiness.com">
      <div class="error-msg">Please enter a valid email address.</div>
    </div>

    <div class="field-group">
      <label>Current website (if any)</label>
      <input type="url" id="website" placeholder="https://www.yourbusiness.com">
      <p class="field-hint">Leave blank if you don't have one yet — that's fine!</p>
    </div>

    <div class="field-group">
      <label>Years in business</label>
      <select id="years">
        <option value="">Select…</option>
        <option>Less than 1 year</option>
        <option>1–3 years</option>
        <option>3–5 years</option>
        <option>5–10 years</option>
        <option>10+ years</option>
      </select>
    </div>

    <div class="step-nav">
      <button class="btn-back" onclick="goTo(1)">Package</button>
      <button class="btn-next" onclick="goTo(3)">Service Area</button>
    </div>
  </div>

  <!-- Step 3: Service Area -->
  <div class="step-panel" id="step-3">
    <p class="step-eyebrow">Step 3 of 5</p>
    <h1 class="step-title">Where you work</h1>
    <p class="step-desc">Your service area drives local SEO. The more specific you are, the better we can target the right customers in the right neighborhoods.</p>

    <div class="field-group" id="fg-primary-city">
      <label>Primary city / location <span class="req">*</span></label>
      <input type="text" id="primary-city" placeholder="e.g. Las Vegas, NV">
      <div class="error-msg">Please enter your primary city.</div>
    </div>

    <div class="field-group">
      <label>Additional cities or zip codes you serve</label>
      <textarea id="service-cities" placeholder="e.g. Henderson, NV&#10;Summerlin, NV&#10;North Las Vegas, NV&#10;Pahrump, NV" style="min-height:120px;"></textarea>
      <p class="field-hint">List each city on its own line. These become dedicated SEO pages on your site.</p>
    </div>

    <div class="field-group">
      <label>How far do you typically travel for a job?</label>
      <select id="travel-radius">
        <option value="">Select…</option>
        <option>Within 10 miles</option>
        <option>10–25 miles</option>
        <option>25–50 miles</option>
        <option>50+ miles / statewide</option>
      </select>
    </div>

    <div class="field-group">
      <label>What types of customers do you serve?</label>
      <div class="pill-group">
        <label class="pill-option" onclick="this.classList.toggle('selected')"><input type="checkbox">Residential homeowners</label>
        <label class="pill-option" onclick="this.classList.toggle('selected')"><input type="checkbox">Commercial / businesses</label>
        <label class="pill-option" onclick="this.classList.toggle('selected')"><input type="checkbox">Property managers</label>
        <label class="pill-option" onclick="this.classList.toggle('selected')"><input type="checkbox">Real estate investors</label>
        <label class="pill-option" onclick="this.classList.toggle('selected')"><input type="checkbox">New construction</label>
        <label class="pill-option" onclick="this.classList.toggle('selected')"><input type="checkbox">Insurance / storm work</label>
      </div>
    </div>

    <div class="step-nav">
      <button class="btn-back" onclick="goTo(2)">Business Info</button>
      <button class="btn-next" onclick="goTo(4)">Goals & Vision</button>
    </div>
  </div>

  <!-- Step 4: Goals & Pain Points -->
  <div class="step-panel" id="step-4">
    <p class="step-eyebrow">Step 4 of 5</p>
    <h1 class="step-title">Goals & vision</h1>
    <p class="step-desc">This is the most important section. Understanding what you want — and what's been holding you back — lets us build a site that actually moves the needle.</p>

    <div class="field-group">
      <label>What is your #1 goal for this website? <span class="req">*</span></label>
      <div class="pill-group" id="goal-pills">
        <label class="pill-option" onclick="toggleSingle(this,'goal-pills')"><input type="radio" name="goal">Get more phone calls</label>
        <label class="pill-option" onclick="toggleSingle(this,'goal-pills')"><input type="radio" name="goal">Generate online quote requests</label>
        <label class="pill-option" onclick="toggleSingle(this,'goal-pills')"><input type="radio" name="goal">Show up on Google in my area</label>
        <label class="pill-option" onclick="toggleSingle(this,'goal-pills')"><input type="radio" name="goal">Look more professional / credible</label>
        <label class="pill-option" onclick="toggleSingle(this,'goal-pills')"><input type="radio" name="goal">All of the above</label>
      </div>
      <p id="goal-error" style="font-size:12px;color:var(--danger);margin-top:6px;display:none;">Please select your main goal.</p>
    </div>

    <hr class="form-divider">

    <div class="field-group" id="fg-problems">
      <label>What's the biggest problem with your current online presence? <span class="req">*</span></label>
      <textarea id="problems" placeholder="e.g. I don't show up when people search for roofers in my city. My current site looks outdated and I'm losing jobs to competitors with better websites…" style="min-height:110px;"></textarea>
      <div class="char-counter"><span id="problems-count">0</span> / 500</div>
      <div class="error-msg">Please describe your current challenge.</div>
    </div>

    <div class="field-group">
      <label>What makes your business different from competitors?</label>
      <textarea id="differentiator" placeholder="e.g. We're family-owned, licensed for 15 years, offer a lifetime workmanship warranty, and always show up on time…" style="min-height:90px;"></textarea>
      <p class="field-hint">This becomes the core messaging on your homepage.</p>
    </div>

    <div class="field-group">
      <label>Do you have photos of your work?</label>
      <div class="pill-group">
        <label class="pill-option" onclick="toggleSingle(this,'photo-pills')"><input type="radio" name="photos">Yes — lots of good ones</label>
        <label class="pill-option" onclick="toggleSingle(this,'photo-pills')"><input type="radio" name="photos">A few, but could use more</label>
        <label class="pill-option" onclick="toggleSingle(this,'photo-pills')"><input type="radio" name="photos">No — I need photos taken</label>
      </div>
    </div>

    <div class="field-group">
      <label>How are you currently getting most of your leads?</label>
      <div class="pill-group">
        <label class="pill-option" onclick="this.classList.toggle('selected')"><input type="checkbox">Word of mouth / referrals</label>
        <label class="pill-option" onclick="this.classList.toggle('selected')"><input type="checkbox">Google / organic search</label>
        <label class="pill-option" onclick="this.classList.toggle('selected')"><input type="checkbox">Paid ads (Google, Facebook)</label>
        <label class="pill-option" onclick="this.classList.toggle('selected')"><input type="checkbox">Door knocking / direct outreach</label>
        <label class="pill-option" onclick="this.classList.toggle('selected')"><input type="checkbox">Nextdoor / neighborhood apps</label>
        <label class="pill-option" onclick="this.classList.toggle('selected')"><input type="checkbox">Home Advisor / Angi / Thumbtack</label>
      </div>
    </div>

    <div class="step-nav">
      <button class="btn-back" onclick="goTo(3)">Service Area</button>
      <button class="btn-next" onclick="goTo(5)">Final Details</button>
    </div>
  </div>

  <!-- Step 5: Budget, Referral, Confirm -->
  <div class="step-panel" id="step-5">
    <p class="step-eyebrow">Step 5 of 5</p>
    <h1 class="step-title">Final details</h1>
    <p class="step-desc">Almost done. Review your scope of work and confirm your project details below.</p>

    <!-- Scope summary -->
    <div class="scope-box" id="scope-summary">
      <div class="scope-box-title">Project scope summary</div>
      <div class="scope-row"><span>Build package</span><span class="sval" id="scope-pkg">—</span></div>
      <div class="scope-row"><span>Monthly care plan</span><span class="sval" id="scope-ret">—</span></div>
      <div class="scope-row"><span>Add-ons</span><span class="sval" id="scope-addons">None selected</span></div>
      <div class="scope-row"><span>Business name</span><span class="sval" id="scope-biz">—</span></div>
      <div class="scope-row"><span>Trade</span><span class="sval" id="scope-trade">—</span></div>
      <div class="scope-row"><span>Primary location</span><span class="sval" id="scope-city">—</span></div>
      <div class="scope-row" style="border-top:1px solid rgba(255,255,255,0.15);margin-top:6px;padding-top:10px;">
        <span style="font-weight:500;color:rgba(255,255,255,0.9);">One-time total</span>
        <span class="sval" id="scope-total" style="font-size:16px;">—</span>
      </div>
      <div class="scope-row">
        <span>Due today (50% deposit)</span>
        <span class="sval" id="scope-deposit" style="color:#d4b48a;">—</span>
      </div>
    </div>

    <div class="field-group">
      <label>How did you hear about LeadForge?</label>
      <select id="referral">
        <option value="">Select…</option>
        <option>Google search</option>
        <option>Referral from another contractor</option>
        <option>Facebook / Instagram</option>
        <option>Cold call / email from LeadForge</option>
        <option>Nextdoor</option>
        <option>Home show / trade event</option>
        <option>Other</option>
      </select>
    </div>

    <div class="field-group">
      <label>Preferred start date</label>
      <select id="start-date">
        <option value="">Select…</option>
        <option>As soon as possible</option>
        <option>Within 2 weeks</option>
        <option>Within a month</option>
        <option>1–2 months from now</option>
        <option>Just planning ahead</option>
      </select>
    </div>

    <div class="field-group">
      <label>Anything else we should know before starting?</label>
      <textarea id="notes" placeholder="Special requests, specific competitors you want to outrank, colors or style preferences, pages you definitely want included…" style="min-height:90px;"></textarea>
    </div>

    <div id="submit-error" style="display:none;background:#fcebeb;border-left:3px solid #c0392b;border-radius:0;padding:12px 16px;font-size:13px;color:#791f1f;line-height:1.5;margin-bottom:16px;"></div>

    <div class="step-nav">
      <button class="btn-back" onclick="goTo(4)">Goals & Vision</button>
      <button class="btn-submit" id="submit-btn" onclick="submitForm()">Submit & confirm scope</button>
    </div>
  </div>

  <!-- Confirmation screen -->
  <div class="step-panel" id="step-confirm">
    <div class="confirm-screen">
      <div class="confirm-icon"></div>
      <h1 class="confirm-title">You're all set!</h1>
      <p class="confirm-sub">Your project intake is complete. Here's a summary of your scope of work. LeadForge will follow up at <strong id="confirm-email"></strong> within 1 business day to confirm your deposit and kick things off.</p>

      <div class="confirm-card">
        <div class="confirm-card-title">Project summary</div>
        <div class="confirm-detail"><span>Client</span><strong id="c-biz"></strong></div>
        <div class="confirm-detail"><span>Contact</span><strong id="c-owner"></strong></div>
        <div class="confirm-detail"><span>Trade</span><strong id="c-trade"></strong></div>
        <div class="confirm-detail"><span>Primary market</span><strong id="c-city"></strong></div>
        <div class="confirm-detail"><span>Package</span><strong id="c-pkg"></strong></div>
        <div class="confirm-detail"><span>Care plan</span><strong id="c-ret"></strong></div>
        <div class="confirm-detail"><span>One-time total</span><strong id="c-total"></strong></div>
        <div class="confirm-detail"><span>Deposit due today</span><strong id="c-deposit" style="color:var(--gold)"></strong></div>
      </div>

      <div class="next-steps">
        <div class="next-step">
          <div class="next-step-num">1</div>
          <p>LeadForge sends invoice for 50% deposit</p>
        </div>
        <div class="next-step">
          <div class="next-step-num">2</div>
          <p>Deposit paid → project officially starts</p>
        </div>
        <div class="next-step">
          <div class="next-step-num">3</div>
          <p>We send your onboarding content checklist</p>
        </div>
      </div>

      <p style="font-size:13px;color:var(--ink-muted);">Questions? <strong>ClankerMatt@gmail.com</strong></p>
    </div>
  </div>

</div>

<script>
  const data = {
    pkg: null, pkgPrice: 0,
    ret: null, retPrice: 0,
    addons: []
  };

  const pkgPrices = { 'Launch': 1200, 'Grow': 2500, 'Dominate': 4500 };
  const retPrices = { 'Basic Care': 150, 'Growth Care': 299, 'Full Management': 599 };

  let currentStep = 1;

  function fmt(n) {
    return '$' + n.toLocaleString('en-US');
  }

  function selectCard(el, type, name, price) {
    const parent = el.closest('.pkg-cards, .ret-cards');
    parent.querySelectorAll('.pkg-card, .ret-card').forEach(c => c.classList.remove('selected'));
    el.classList.add('selected');
    if (type === 'pkg') {
      data.pkg = name;
      data.pkgPrice = pkgPrices[name] || 0;
      document.getElementById('pkg-error').style.display = 'none';
    } else {
      data.ret = name;
      data.retPrice = retPrices[name] || 0;
      document.getElementById('ret-error').style.display = 'none';
    }
  }

  function toggleSingle(el, groupId) {
    const group = document.getElementById(groupId);
    if (group) {
      group.querySelectorAll('.pill-option').forEach(p => p.classList.remove('selected'));
    } else {
      el.closest('.pill-group').querySelectorAll('.pill-option').forEach(p => p.classList.remove('selected'));
    }
    el.classList.add('selected');
  }

  function getSelectedAddons() {
    return Array.from(document.querySelectorAll('#addon-pills .pill-option.selected'))
      .map(p => p.textContent.trim());
  }

  function goTo(step) {
    if (step > currentStep && !validateStep(currentStep)) return;

    if (step === 5) populateScopeSummary();

    document.getElementById('step-' + currentStep).classList.remove('active');
    document.getElementById('step-' + step).classList.add('active');

    const oldNs = document.getElementById('ns-' + currentStep);
    if (oldNs) {
      oldNs.classList.remove('active');
      if (step > currentStep) oldNs.classList.add('done');
    }

    currentStep = step;
    const ns = document.getElementById('ns-' + step);
    if (ns) { ns.classList.remove('done'); ns.classList.add('active'); }

    const progress = (step / 5) * 100;
    document.getElementById('progress-fill').style.width = progress + '%';
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  function validateStep(step) {
    let valid = true;

    if (step === 1) {
      if (!data.pkg) { document.getElementById('pkg-error').style.display = 'block'; valid = false; }
      if (!data.ret) { document.getElementById('ret-error').style.display = 'block'; valid = false; }
    }

    if (step === 2) {
      const fields = [
        { id: 'bizname', fg: 'fg-bizname' },
        { id: 'tradetype', fg: 'fg-tradetype' },
        { id: 'owner', fg: 'fg-owner' },
        { id: 'phone', fg: 'fg-phone' },
        { id: 'email', fg: 'fg-email' }
      ];
      fields.forEach(f => {
        const el = document.getElementById(f.id);
        const fg = document.getElementById(f.fg);
        if (!el.value.trim()) {
          fg.classList.add('has-error');
          el.classList.add('error');
          valid = false;
        } else {
          fg.classList.remove('has-error');
          el.classList.remove('error');
        }
      });
    }

    if (step === 3) {
      const city = document.getElementById('primary-city');
      const fg = document.getElementById('fg-primary-city');
      if (!city.value.trim()) {
        fg.classList.add('has-error');
        city.classList.add('error');
        valid = false;
      } else {
        fg.classList.remove('has-error');
        city.classList.remove('error');
      }
    }

    if (step === 4) {
      const goal = document.querySelector('#goal-pills .pill-option.selected');
      if (!goal) { document.getElementById('goal-error').style.display = 'block'; valid = false; }
      else document.getElementById('goal-error').style.display = 'none';

      const problems = document.getElementById('problems');
      const fgp = document.getElementById('fg-problems');
      if (!problems.value.trim()) {
        fgp.classList.add('has-error');
        problems.classList.add('error');
        valid = false;
      } else {
        fgp.classList.remove('has-error');
        problems.classList.remove('error');
      }
    }

    return valid;
  }

  function populateScopeSummary() {
    const addons = getSelectedAddons();
    const total = data.pkgPrice;
    const deposit = Math.round(total * 0.5);

    document.getElementById('scope-pkg').textContent = data.pkg ? data.pkg + ' — ' + fmt(data.pkgPrice) : '—';
    document.getElementById('scope-ret').textContent = data.ret ? data.ret + ' — ' + fmt(data.retPrice) + '/mo' : '—';
    document.getElementById('scope-addons').textContent = addons.length > 0 ? addons.join(', ') : 'None selected';
    document.getElementById('scope-biz').textContent = document.getElementById('bizname').value || '—';
    document.getElementById('scope-trade').textContent = document.getElementById('tradetype').value || '—';
    document.getElementById('scope-city').textContent = document.getElementById('primary-city').value || '—';
    document.getElementById('scope-total').textContent = total > 0 ? fmt(total) : '—';
    document.getElementById('scope-deposit').textContent = deposit > 0 ? fmt(deposit) : '—';
  }

  const FORMSPREE_URL = 'https://formspree.io/f/xpqkodjw';

  async function submitForm() {
    if (!validateStep(5)) return;

    const total = data.pkgPrice;
    const deposit = Math.round(total * 0.5);
    const addons = getSelectedAddons();

    const payload = {
      _subject: 'New LeadForge Client Intake — ' + (document.getElementById('bizname').value || 'Unknown'),
      _replyto: document.getElementById('email').value,

      '--- PACKAGE ---': '---',
      'Build Package':       data.pkg + ' (' + fmt(data.pkgPrice) + ')',
      'Care Plan':           data.ret + ' (' + fmt(data.retPrice) + '/mo)',
      'Add-ons':             addons.length > 0 ? addons.join(', ') : 'None',
      'One-Time Total':      fmt(total),
      'Deposit Due Today':   fmt(deposit),

      '--- BUSINESS ---': '---',
      'Business Name':       document.getElementById('bizname').value,
      'Trade / Service':     document.getElementById('tradetype').value,
      'Owner Name':          document.getElementById('owner').value,
      'Phone':               document.getElementById('phone').value,
      'Email':               document.getElementById('email').value,
      'Current Website':     document.getElementById('website').value || 'None',
      'Years in Business':   document.getElementById('years').value || 'Not specified',

      '--- SERVICE AREA ---': '---',
      'Primary City':        document.getElementById('primary-city').value,
      'Additional Cities':   document.getElementById('service-cities').value || 'None listed',
      'Travel Radius':       document.getElementById('travel-radius').value || 'Not specified',
      'Customer Types':      Array.from(document.querySelectorAll('#step-3 .pill-option.selected')).map(p => p.textContent.trim()).join(', ') || 'Not specified',

      '--- GOALS ---': '---',
      'Primary Goal':        (document.querySelector('#goal-pills .pill-option.selected') || {}).textContent?.trim() || 'Not selected',
      'Current Problems':    document.getElementById('problems').value,
      'Differentiator':      document.getElementById('differentiator').value || 'Not provided',
      'Has Work Photos':     (document.querySelector('[name="photos"]:checked') ? document.querySelector('#step-4 .pill-option.selected[onclick*="photo"]') : null)?.textContent?.trim() || Array.from(document.querySelectorAll('#step-4 .pill-option.selected')).find(p => p.querySelector('[name="photos"]'))?.textContent?.trim() || 'Not specified',
      'Current Lead Sources': Array.from(document.querySelectorAll('#step-4 .pill-group:last-child .pill-option.selected')).map(p => p.textContent.trim()).join(', ') || 'Not specified',

      '--- FINAL DETAILS ---': '---',
      'How They Found LeadForge': document.getElementById('referral').value || 'Not specified',
      'Preferred Start Date':     document.getElementById('start-date').value || 'Not specified',
      'Additional Notes':         document.getElementById('notes').value || 'None',
    };

    const submitBtn = document.getElementById('submit-btn');
    submitBtn.textContent = 'Sending…';
    submitBtn.disabled = true;
    submitBtn.style.opacity = '0.7';
    submitBtn.style.cursor = 'not-allowed';

    const errorBar = document.getElementById('submit-error');

    try {
      const res = await fetch(FORMSPREE_URL, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json', 'Accept': 'application/json' },
        body: JSON.stringify(payload)
      });

      if (!res.ok) throw new Error('Server error: ' + res.status);

      document.getElementById('confirm-email').textContent = document.getElementById('email').value;
      document.getElementById('c-biz').textContent = document.getElementById('bizname').value;
      document.getElementById('c-owner').textContent = document.getElementById('owner').value;
      document.getElementById('c-trade').textContent = document.getElementById('tradetype').value;
      document.getElementById('c-city').textContent = document.getElementById('primary-city').value;
      document.getElementById('c-pkg').textContent = data.pkg + ' — ' + fmt(data.pkgPrice);
      document.getElementById('c-ret').textContent = data.ret + ' — ' + fmt(data.retPrice) + '/mo';
      document.getElementById('c-total').textContent = fmt(total);
      document.getElementById('c-deposit').textContent = fmt(deposit);

      document.getElementById('step-5').classList.remove('active');
      document.getElementById('step-confirm').classList.add('active');
      document.getElementById('progress-fill').style.width = '100%';
      document.querySelectorAll('.nav-step').forEach(n => { n.classList.remove('active'); n.classList.add('done'); });
      window.scrollTo({ top: 0, behavior: 'smooth' });

    } catch (err) {
      submitBtn.textContent = 'Submit & confirm scope';
      submitBtn.disabled = false;
      submitBtn.style.opacity = '1';
      submitBtn.style.cursor = 'pointer';
      if (errorBar) {
        errorBar.style.display = 'block';
        errorBar.textContent = 'Something went wrong sending your form. Please check your internet connection and try again, or email ClankerMatt@gmail.com directly.';
      }
    }
  }

  // Char counter for problems textarea
  document.getElementById('problems').addEventListener('input', function() {
    const count = Math.min(this.value.length, 500);
    document.getElementById('problems-count').textContent = count;
    if (this.value.length > 500) this.value = this.value.substring(0, 500);
  });

  // Clear errors on input
  ['bizname','owner','phone','email','primary-city','problems'].forEach(id => {
    const el = document.getElementById(id);
    if (el) el.addEventListener('input', function() {
      this.classList.remove('error');
      const fg = this.closest('.field-group');
      if (fg) fg.classList.remove('has-error');
    });
  });
</script>
</body>
</html>
