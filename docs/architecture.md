# System Architecture (2026 Edition)

Building on lessons from the 2016 and 2024 broadcast engines, the UBC 2026 edition separates editorial control from on-air rendering:
1. **Pre-Election Data Store (MySQL):** District profiles, voter registration baselines, government priority area tags, and key race flags.
2. **Editorial Control Desk (PHP/AJAX):** Verification interface for UBC news editors to approve incoming figures and queue active talking points.
3. **Overlay Renderer (HTML5/CSS3/JS):** Lightweight browser-source layers pushed to UBC's live broadcast switcher for crisp on-screen graphics.
