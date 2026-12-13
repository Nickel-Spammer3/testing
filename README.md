# testing
from pathlib import Path

svg = """<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 400" role="img">
  <title>Plate and Press logo</title>
  <rect width="400" height="400" rx="16" fill="#f3e6cf"/>

  <!-- Big center plate -->
  <circle cx="200" cy="170" r="75" fill="#4a4545"/>
  <circle cx="200" cy="170" r="56" fill="#f3e6cf"/>
  <circle cx="200" cy="170" r="50" fill="none" stroke="#4a4545" stroke-width="4"/>

  <!-- Bar -->
  <rect x="62" y="164" width="276" height="12" rx="6" fill="#4a4545"/>

  <!-- Left weight -->
  <rect x="85" y="125" width="30" height="90" rx="15" fill="#4a4545"/>
  <rect x="92" y="132" width="18" height="76" rx="9" fill="#f26a3d"/>
  <rect x="115" y="150" width="10" height="40" rx="3" fill="#4a4545"/>

  <!-- Right weight -->
  <rect x="285" y="125" width="30" height="90" rx="15" fill="#4a4545"/>
  <rect x="290" y="132" width="18" height="76" rx="9" fill="#f26a3d"/>
  <rect x="275" y="150" width="10" height="40" rx="3" fill="#4a4545"/>

  <!-- Name -->
  <text x="200" y="310" text-anchor="middle" fill="#4a4545"
        font-family="Arial, Helvetica, sans-serif"
        font-size="34" font-weight="800" letter-spacing="2">PLATE AND PRESS</text>
</svg>
"""

Path("plate_and_press.svg").write_text(svg, encoding="utf-8")
print("Created plate_and_press.svg")
