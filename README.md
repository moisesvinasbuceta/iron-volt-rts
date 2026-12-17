# IRON VOLT v1.2 — Conflicto Global (RTS HTML5)

Juego de estrategia en tiempo real (RTS) clásico inspirado en *Command & Conquer: Red Alert* / *Red Alert 2*, jugable directamente en el navegador sin dependencias externas.

**Demo en vivo:** https://moisesvinasbuceta.github.io/iron-volt-rts/

## Novedades v1.2
- **Selector en vivo de 6 Idiomas:** **Español (`ES`), English (`EN`), Français (`FR`), Deutsch (`DE`), Italiano (`IT`) y Português (`PT`)**, accesible tanto en la portada del menú inicial como en la barra superior durante la partida (con autodetección de idioma del navegador y guardado en `localStorage`), traduciendo menús, países, tooltips, edificios, unidades, rangos, radio táctica e informe final sin recargar.
- **Voces de Comandante Multilingües:** Avisos tácticos hablados en el idioma seleccionado (*Construcción completada*, *Unidad lista*, *Nuestra base está siendo atacada*, *Baja tensión*, *Unidad ascendida*, *Oleada enemiga*, *Satélite en línea*, *Victoria/Derrota*), sincronizados con el botón de audio.
- **Puntos de Reunión (Rally Points):** Selecciona tu Cuartel, Fábrica, Aeródromo o Astillero y haz clic derecho en el mapa para fijar una bandera de reunión (`⚑`) con línea discontinua cian; las nuevas unidades marcharán/navegarán automáticamente a esa posición.
- **Reconstrucción Automática de Bases IA:** Las facciones controladas por la IA reconstruyen de forma orgánica edificios clave destruidos (Reactor, Refinería con cosechador, Cuartel, Fábrica, Aeródromo, Tecnología y defensas AA/Tesla/Prisma/EW) alrededor de su Centro de Mando cuando disponen de créditos.

## Novedades v1.1
- **Diplomacia de Escaramuza:** Elige entre **Todos contra Todos** (FFA) o **Alianza por Bloques** (2 vs 2 con aliado IA compartiendo visión y defensas, o 1 vs 2 por bloques).
- **IA Equilibrada y Autorreparación:** En modo **Normal**, las IAs combaten entre sí sin sesgo contra el jugador humano y reparan sus edificios dañados (<70% HP). En modo **Veterano**, ejercen mayor presión táctica, lanzan oleadas más fuertes y reparan con mayor rapidez (<90% HP).

## Características Principales (v1.0+)
- **8 Países Reales (4 Alianza Occidental vs 4 Bloque Oriental)** con tarjetas limpias, tooltips flotantes con miniatura y arma/estructura exclusiva:
  - 🔵 **Alianza Occidental** (Abrams, Torre/Tanque Prisma, Apache, Destructor Aegis, Satélite GPS 1:00):
    - 🇺🇸 **Estados Unidos:** Bombardero furtivo total **B-2 Spirit** (solo el S-400 ruso lo detecta y derriba).
    - 🇫🇷 **Francia:** Caza supersónico **Dassault Rafale** (6 misiles aire-aire y aire-tierra).
    - 🇺🇦 **Ucrania:** **Drones FPV Kamikaze** + **Torre Antidrones EW**.
    - 🇮🇹 **Italia:** Cazacarros sobre ruedas **B1 Centauro 8×8** ultrarrápido antiblindaje.
  - 🔴 **Bloque Oriental** (Apocalipsis, Bobina Tesla, MiG-29, Kirov, Submarino Tifón, Escáner Espía 1:00):
    - 🇷🇺 **Rusia:** Batería antiaérea **S-400 Triumf** con radar anti-furtivo.
    - 🇨🇳 **China:** **Campo de Minas Antitanque** ocultas.
    - 🇮🇷 **Irán:** Enjambres de **Drones Kamikaze Shahed-136**.
    - 🇰🇵 **Corea del Norte:** Obús pesado autopropulsado **Koksan 170 mm**.
- **Galones de Veteranía estilo Red Alert 2 (`^`, `^^`, `★`)** y **Balance Final de Bajas, Vehículos y Edificios por País**.
- **Asistente en 3 pasos y 30 mapas únicos** (tamaños S / M / L, 5 biomas, costas orgánicas, ríos con vados, mesetas y rampas).
