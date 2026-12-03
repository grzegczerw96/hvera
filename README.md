# HVERA

Strona koncepcyjna fikcyjnej islandzkiej firmy geotermalnej (poszukiwania, odwierty do 5 km, elektrownie, sieci ciepłownicze; Reykjavík, od 1998). Jedna długa strona w rozdziałach I–VII, z ruchem sterowanym przewijaniem, działająca od telefonu do szerokiego ekranu.

Strona: https://grzegczerw96.github.io/hvera-steam-editorial/

- HTML + CSS + GSAP 3.13 (ScrollTrigger, SplitText, CustomEase) + Lenis, bez frameworka i bez buildu.
- Jednostka `u` liczona z szerokości i wysokości okna naraz, z granicami: `u = clamp(min, min(100vw / dw, 100svh / dh), max)`. Ramki odniesienia: desktop 1440×900, tablet 834×1080, telefon 390×660. Progi to container queries.
- Każda sekcja to jeden ekran albo zaplanowana wielokrotność (pin Depth, Projects na 2 ekrany).
- Po zmianie okna strona przebudowuje się w tym samym miejscu, bez odświeżania.
- `prefers-reduced-motion` wyłącza płynne przewijanie, odsłanianie, liczniki i paralaksę.

Pliki: `index.html` (treść i CSS), `js/` (ruch strony i biblioteki), `fonts/` (Instrument Serif, Instrument Sans, IBM Plex Mono; OFL), `img/` (zdjęcia JPG i WebP).

Zdjęcia: Pexels (licencja Pexels), ID: 5469873, 464390, 31896523, 464395, 11968565, 18199392, 37066100, 28467914, 15391048, 21047659, 29411310, 32845660, 15202606, 4338175, 6731385.
Firma, ludzie i liczby są fikcyjne.
