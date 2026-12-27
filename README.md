<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1300 340" width="100%" height="100%">
  <defs>
    <!-- Background Gradient -->
    <linearGradient id="bg" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#02060c"/>
      <stop offset="50%" stop-color="#06101c"/>
      <stop offset="100%" stop-color="#020a05"/>
    </linearGradient>

    <!-- Neon Glow Gradient -->
    <linearGradient id="neonGreen" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#00ff88"/>
      <stop offset="100%" stop-color="#00e5ff"/>
    </linearGradient>

    <!-- Glow Filter -->
    <filter id="glow" x="-20%" y="-20%" width="140%" height="140%">
      <feGaussianBlur stdDeviation="4" result="blur" />
      <feComposite in="SourceGraphic" in2="blur" operator="over"/>
    </filter>

    <!-- Grid Pattern -->
    <pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse">
      <path d="M 40 0 L 0 0 0 40" fill="none" stroke="#00ff88" stroke-width="0.5" stroke-opacity="0.08"/>
    </pattern>
  </defs>

  <!-- Base Background -->
  <rect width="1300" height="340" fill="url(#bg)"/>
  <rect width="1300" height="340" fill="url(#grid)"/>

  <!-- Left Terminal Mockup -->
  <g transform="translate(35, 35)" opacity="0.85">
    <rect x="0" y="0" width="250" height="195" rx="6" fill="#050c14" stroke="#00ff88" stroke-opacity="0.3" stroke-width="1.5"/>
    <rect x="15" y="18" width="12" height="3" fill="#00e5ff"/>
    <text x="15" y="45" fill="#00ff88" font-family="monospace" font-size="9" opacity="0.9">def security_posture():</text>
    <text x="25" y="60" fill="#5ce1e6" font-family="monospace" font-size="9" opacity="0.8"># GRC &amp; Compliance</text>
    <text x="25" y="75" fill="#00ff88" font-family="monospace" font-size="9" opacity="0.8">return "Defensible"</text>
    <text x="15" y="100" fill="#5ce1e6" font-family="monospace" font-size="9" opacity="0.7">&gt; iam_zero_trust()</text>
    <text x="15" y="115" fill="#5ce1e6" font-family="monospace" font-size="9" opacity="0.7">&gt; cloud_security_audit()</text>
    <text x="15" y="130" fill="#5ce1e6" font-family="monospace" font-size="9" opacity="0.7">&gt; ai_threat_modeling()</text>
    <text x="15" y="145" fill="#00ff88" font-family="monospace" font-size="9" opacity="0.9">&gt; detect_and_respond()</text>
    <text x="15" y="165" fill="#00ff88" font-family="monospace" font-size="9" opacity="0.6">_ [SecOps Active]</text>
    <!-- Laptop Base -->
    <path d="M -20 195 L 270 195 L 290 210 L -40 210 Z" fill="#0a1926" stroke="#00ff88" stroke-opacity="0.3"/>
  </g>

  <!-- Center Content -->
  <g transform="translate(650, 130)" text-anchor="middle">
    <!-- Main Name -->
    <text x="0" y="0" font-family="Segoe UI, Arial, sans-serif" font-weight="900" font-size="54" letter-spacing="1">
      <tspan fill="#ffffff">Henry </tspan><tspan fill="url(#neonGreen)" filter="url(#glow)">Nwogu</tspan>
    </text>

    <!-- Role Subtitle -->
    <text x="0" y="38" fill="#d0e8f2" font-family="Segoe UI, Arial, sans-serif" font-weight="600" font-size="14" letter-spacing="3">
      CYBERSECURITY ANALYST  |  GRC &amp; SECOPS  |  SECURITY ENGINEER
    </text>

    <!-- New Tagline -->
    <text x="0" y="68" fill="#9fb3c8" font-family="Segoe UI, Arial, sans-serif" font-size="13" letter-spacing="1">
      Securing the Digital Frontier Through Governance, Risk &amp; Compliance
    </text>
  </g>

  <!-- Bottom 5 Pillars: GRC, SecOps, IAM, Cloud, AI Security -->
  <g transform="translate(365, 265)">
    <!-- GRC -->
    <g transform="translate(30, 0)" text-anchor="middle">
      <circle cx="0" cy="-10" r="14" fill="none" stroke="#00ff88" stroke-width="1.5" opacity="0.8"/>
      <text x="0" y="-5" fill="#00ff88" font-family="sans-serif" font-weight="bold" font-size="11">GRC</text>
      <text x="0" y="20" fill="#d0e8f2" font-family="sans-serif" font-weight="600" font-size="10" letter-spacing="1">GOVERNANCE</text>
    </g>
    <line x1="82" y1="-22" x2="82" y2="25" stroke="#00ff88" stroke-opacity="0.25" stroke-width="1"/>

    <!-- SecOps -->
    <g transform="translate(155, 0)" text-anchor="middle">
      <circle cx="0" cy="-10" r="14" fill="none" stroke="#00ff88" stroke-width="1.5" opacity="0.8"/>
      <text x="0" y="-5" fill="#00ff88" font-family="sans-serif" font-weight="bold" font-size="11">🛡</text>
      <text x="0" y="20" fill="#d0e8f2" font-family="sans-serif" font-weight="600" font-size="10" letter-spacing="1">SECOPS</text>
    </g>
    <line x1="210" y1="-22" x2="210" y2="25" stroke="#00ff88" stroke-opacity="0.25" stroke-width="1"/>

    <!-- IAM -->
    <g transform="translate(280, 0)" text-anchor="middle">
      <circle cx="0" cy="-10" r="14" fill="none" stroke="#00ff88" stroke-width="1.5" opacity="0.8"/>
      <text x="0" y="-5" fill="#00ff88" font-family="sans-serif" font-weight="bold" font-size="11">🔑</text>
      <text x="0" y="20" fill="#d0e8f2" font-family="sans-serif" font-weight="600" font-size="10" letter-spacing="1">IAM</text>
    </g>
    <line x1="335" y1="-22" x2="335" y2="25" stroke="#00ff88" stroke-opacity="0.25" stroke-width="1"/>

    <!-- Cloud -->
    <g transform="translate(405, 0)" text-anchor="middle">
      <circle cx="0" cy="-10" r="14" fill="none" stroke="#00ff88" stroke-width="1.5" opacity="0.8"/>
      <text x="0" y="-5" fill="#00ff88" font-family="sans-serif" font-weight="bold" font-size="11">☁</text>
      <text x="0" y="20" fill="#d0e8f2" font-family="sans-serif" font-weight="600" font-size="10" letter-spacing="1">CLOUD SECURITY</text>
    </g>
    <line x1="455" y1="-22" x2="455" y2="25" stroke="#00ff88" stroke-opacity="0.25" stroke-width="1"/>

    <!-- AI Security -->
    <g transform="translate(530, 0)" text-anchor="middle">
      <circle cx="0" cy="-10" r="14" fill="none" stroke="#00ff88" stroke-width="1.5" opacity="0.8"/>
      <text x="0" y="-5" fill="#00ff88" font-family="sans-serif" font-weight="bold" font-size="11">🤖</text>
      <text x="0" y="20" fill="#d0e8f2" font-family="sans-serif" font-weight="600" font-size="10" letter-spacing="1">AI SECURITY</text>
    </g>
  </g>

  <!-- Right Side: Africa Map + Shield -->
  <g transform="translate(1050, 170)">
    <!-- Radar Circles -->
    <circle cx="0" cy="0" r="115" fill="none" stroke="#00ff88" stroke-opacity="0.15" stroke-width="1.5" stroke-dasharray="6 6"/>
    <circle cx="0" cy="0" r="85" fill="none" stroke="#00e5ff" stroke-opacity="0.2" stroke-width="1"/>
    <circle cx="0" cy="0" r="55" fill="none" stroke="#00ff88" stroke-opacity="0.25" stroke-width="1"/>

    <!-- Stylized Map Silhouette (kept from sample style) -->
    <path d="M-15,-70 C-5,-75 15,-72 25,-60 C38,-55 45,-35 40,-10 C48,5 42,25 35,40 C42,50 35,72 20,85 C5,78 0,60 -10,55 C-25,62 -45,58 -52,45 C-40,30 -38,15 -45,0 C-35,-10 -35,-28 -30,-42 C-22,-52 -25,-62 -15,-70 Z" 
          fill="#00ff88" fill-opacity="0.1" stroke="#00ff88" stroke-width="1.2" stroke-opacity="0.6"/>

    <!-- Tech Nodes -->
    <circle cx="-15" cy="-30" r="2.5" fill="#00e5ff"/>
    <circle cx="15" cy="-10" r="2.5" fill="#00ff88"/>
    <circle cx="-10" cy="25" r="2.5" fill="#00e5ff"/>
    <circle cx="20" cy="45" r="2.5" fill="#00ff88"/>

    <!-- Shield Icon -->
    <g transform="translate(30, 10)">
      <path d="M0,-35 L28,-22 L28,5 C28,22 0,35 0,35 C0,35 -28,22 -28,5 L-28,-22 Z" 
            fill="#041a0e" stroke="#00ff88" stroke-width="2.5" filter="url(#glow)"/>
      <!-- Lock Inside Shield -->
      <rect x="-9" y="-2" width="18" height="15" rx="3" fill="#00ff88"/>
      <path d="M-5,-2 L-5,-9 C-5,-14 5,-14 5,-9 L5,-2" fill="none" stroke="#00ff88" stroke-width="2.5"/>
    </g>
  </g>
</svg>
