TULIP BOUQUET - BROWSER VERSION (EXPERIMENTAL)

Is folder ko GitHub repository ke main branch me upload karo.

IMPORTANT:
- main.py original tulip_bouquet.py ka browser-friendly entry version hai.
- main_original.py tumhari original Python file ki backup copy hai.
- .github/workflows/deploy.yml GitHub ko automatically browser build banane aur publish karne ko kehta hai.

GitHub par upload karne ke baad:
1. Repository ke Actions tab ko kholo.
2. "Build and publish Tulip Bouquet" workflow ka result dekho.
3. Green tick aaye to Settings > Pages kholo.
4. Agar Pages URL show ho, use open karo.

KNOWN TEST LIMIT:
Original project NumPy ka heavy use karta hai. Pygbag Pygame projects ko browser me chalane me madad karta hai, lekin NumPy ke is particular project ke saath compatibility guaranteed nahi hai. Agar Actions me build error aaye, screenshot bhejna. Agar build pass ho lekin page blank/error de, uska screenshot bhejna. Is package ko abhi browser par successfully tested nahi kaha ja sakta.

Original source: tulip_bouquet.py
Browser entry file: main.py
