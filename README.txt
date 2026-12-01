PHENIX GROUP’S OF COMPANIES — CACHE RELOAD PROMPT UPDATE

Upload the contents of this ZIP to the ROOT of the existing PHENIX_PWA GitHub repository, replacing files with the same names. Keep the assets folder at the root.

Updated files: index.html and service-worker.js. Other files and assets are included unchanged.

Behavior:
- The popup waits at least 30 seconds after the page starts running.
- It appears only after an active service worker and cached index.html are confirmed.
- It has one button: “Reload now”. The user chooses whether to reload; the page never reloads automatically.
- Clicking it reloads once and suppresses another prompt for the rest of that browser tab session, avoiding a reload loop.
- Navigation is cache-first when a cached page exists, while a fresh copy is updated in the background.

Notes: First-visit performance still depends on connection speed and downloading the large HTML document. Browser storage can be cleared/evicted, and cache readiness cannot be guaranteed on every device.


Integration update (2026-11-11)
- Added an Employee link to the fixed bottom navigation.
- The link opens the official PHENIX Employee Portal in a new tab.
- Updated the bottom navigation to seven equal columns.
- Incremented the service-worker cache version so deployed browsers can receive the updated homepage.


BRAND LOGOS
The supplied official logo artwork is included without visual edits in assets/company-logos/.
Files are renamed with clear, consistent brand filenames:
- phenix-groups-of-companies.jpg
- stp-editing-studio.jpg
- phenix-xnocore.jpg
- phenix-astrocore.jpg
- phenix-xno-labs.jpg
- phenix-gravix.jpg
- phenix-dreamforge.jpg
- phenix-l-os.jpg
- phenix-airlines.jpg
- phenix-vivenza.jpg
- phenix-verse.jpg
\n\nEMPLOYEE PORTAL INTEGRATION UPDATE\n- Replaced the previous external Employee navigation URL with the supplied employee portal.\n- Added employee-portal.html to the repository root; the original portal HTML is included as supplied.\n- Employee navigation now opens the integrated local portal in a new tab.\n- Service worker cache version incremented to v5 and employee-portal.html is precached.\n- Navigation caching now stores/serves the requested page URL so the employee portal is not mistakenly replaced by the homepage.\n

EMPLOYEE PORTAL SHARED HEADER UPDATE (2026-12-01)
- Added a persistent PHENIX header bar to the separately opened Employee Portal.
- Added a prominent Back to PHENIX button that returns to the main website home page.
- Added direct navigation links to Genesis, The Founder, Our Universe, Innovation Forge, The Frontier, Media Sphere, Atlas and Careers.
- Marked Employee Portal as the current destination in the navigation.
- Used the existing official PHENIX logo asset from the website package.
- Made the header and horizontal navigation responsive for desktop and mobile screens.
- Updated the service-worker cache version to v6 so deployed browsers can receive the new portal header.
