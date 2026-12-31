
<svg xmlns="http://www.w3.org/2000/svg" width="1200" height="340" viewBox="0 0 1200 340">
  <defs>
    <linearGradient id="bg" x2="1" y2="1">
      <stop stop-color="#0D0B09"/>
      <stop offset="1" stop-color="#352116"/>
    </linearGradient>
    <radialGradient id="glow">
      <stop stop-color="#B98350" stop-opacity=".23"/>
      <stop offset="1" stop-color="#B98350" stop-opacity="0"/>
    </radialGradient>
    <pattern id="grid" width="32" height="32" patternUnits="userSpaceOnUse">
      <path d="M32 0H0V32" fill="none" stroke="#8F6545" stroke-opacity=".10"/>
    </pattern>
  </defs>

  <rect width="1200" height="340" rx="16" fill="url(#bg)"/>
  <rect width="1200" height="340" rx="16" fill="url(#grid)"/>
  <circle cx="960" cy="170" r="255" fill="url(#glow)"/>

  <rect x="44" y="44" width="36" height="3" fill="#C8996B">
    <animate attributeName="width" values="36;120;36" dur="5s" repeatCount="indefinite"/>
  </rect>

  <text x="44" y="82" fill="#C8996B" font-family="monospace" font-size="16" letter-spacing="5">
    XHV0DR / DIGITAL LAB
  </text>

  <text x="40" y="164" fill="#F1E4D4" font-family="Arial, sans-serif" font-size="76" font-weight="bold" letter-spacing="-3">
    AHMAD BABAR.
  </text>

  <text x="44" y="211" fill="#C8996B" font-family="monospace" font-size="19">
    Software. Intelligence. Creativity.
  </text>

  <text x="44" y="274" fill="#9C8271" font-family="monospace" font-size="15">
    Currently building the next thing.
  </text>

  <rect x="356" y="260" width="10" height="18" fill="#C8996B">
    <animate attributeName="opacity" values="1;0;1" dur="1.2s" repeatCount="indefinite"/>
  </rect>

  <g transform="translate(960 170)" fill="none" stroke="#C8996B">
    <circle r="125" stroke-opacity=".25"/>
    <circle r="100" stroke-opacity=".35"/>
    <circle r="72" stroke-opacity=".55"/>
    <circle r="40" stroke-opacity=".2"/>

    <g>
      <animateTransform attributeName="transform" type="rotate" from="0" to="360" dur="16s" repeatCount="indefinite"/>
      <circle r="145" stroke-dasharray="85 826" stroke-width="2"/>
      <circle cy="-145" r="5" fill="#E9BE92"/>
    </g>

    <g>
      <animateTransform attributeName="transform" type="rotate" from="360" to="0" dur="9s" repeatCount="indefinite"/>
      <ellipse rx="130" ry="55" stroke-opacity=".65"/>
      <circle cx="130" r="4" fill="#C8996B"/>
    </g>

    <circle r="15" fill="#C8996B" stroke="none">
      <animate attributeName="opacity" values=".3;1;.3" dur="3s" repeatCount="indefinite"/>
      <animate attributeName="r" values="12;20;12" dur="3s" repeatCount="indefinite"/>
    </circle>
  </g>

  <path d="M44 313H1156" stroke="#78553B" stroke-opacity=".55"/>
  <rect x="44" y="311" width="80" height="3" fill="#C8996B">
    <animate attributeName="x" values="44;1076;44" dur="10s" repeatCount="indefinite"/>
  </rect>
</svg>
