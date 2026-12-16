# IRON VOLT: Guerra Fría — Operaciones Tácticas (v0.8)

Juego de estrategia en tiempo real (**RTS clásico + Defensa de Torres + Mejoras Roguelike**) en HTML5, inspirado en *Command & Conquer: Red Alert* con **figuras militares 3D fotorrealistas en 8 direcciones**, edificios anclados al terreno con sombra de contacto isométrica, infantería con ciclo natural de 4 fotogramas de marcha, helicópteros con hélices giratorias reales, costas orgánicas suaves y mapas **S / M / L**.

👉 **Jugar Demo En Vivo:** https://moisesvinasbuceta.github.io/iron-volt-rts/

## Novedades de la v0.8 — *Acabado Realista*
- **Edificios anclados al terreno (adiós efecto flotante):** lecho de tierra compactada/grava que funde el cemento con el terreno, sombra proyectada isométrica y sombra de contacto pegada al zócalo en rombo (y olas animadas alrededor del Astillero Naval), eliminando los recuadros planos flotantes.
- **Infantería con marcha natural en 4 fotogramas + postura de combate:** ciclo fluido de zancada real de 4 fotogramas sincronizado con el desplazamiento (con el arma baja estable e inclinación natural), cambiando a la postura dedicada de apuntado solo al combatir.
- **Helicóptero Apache con hélices giratorias físicas:** rotor principal animado de 4 palas con puntas amarillas y disco borroso de alta velocidad sobre el mástil Longbow; las palas cogen revoluciones antes de despegar, giran a tope en vuelo y se frenan al aterrizar en el Aeródromo.

## Novedades de la v0.7 — *Operaciones Tácticas*
- **Camión Cosechador con piezas móviles:** pala frontal recogiendo mineral con chispas doradas al minar y **caja basculante hidráulica levantada a 45°** vertiendo el mineral al descargar en la Refinería.
- **Aeródromos realistas de 4 plazas:** máximo **4 aeronaves por Aeródromo**, aparcadas visiblemente sobre 4 pistas numeradas (`✈X/4`). Los aviones/helicópteros permanecen en tierra y **solo despegan cuando les das un objetivo o defienden la base**, consumen munición limitada y **vuelven a aterrizar para recargar y repararse**.
- **Costas orgánicas y sin bordes cuadrados:** máscara de agua por píxeles suaves con textura real del océano Atlántico sobre playas curvas de arena/guijarros y espuma animada siguiendo el contorno natural de la costa.
- **Mapas S, M y L + Geografía táctica avanzada:** selector de tamaño **S** (`60×38`), **M** (`84×54`) y **L** (`112×72`) en los 3 teatros (*Bahía de Hierro*, *Valle de los Riscos* y *Río y Cordillera*), incorporando **ríos sinuosos con vados de cruce**, **mesetas elevadas** (`+15 %` alcance y `+2` visión) bordeadas por **riscos y rampas**, y **cordilleras montañosas**.
- **Sin Pulso / Superarma + Reloj de Reconocimiento Aéreo (1:00):**
  - Eliminada por completo la superarma orbital/pulso para un equilibrio justo.
  - Al construir un **Aeródromo**, se activa un **reloj visible de 1:00** en la barra superior y el panel lateral:
    - **Alianza Occidental:** tras 1:00, el **Satélite GPS** revela todo el mapa mientras mantengas un Aeródromo en pie.
    - **Pacto Rojo (Soviéticos):** cada 1:00 se recarga el **Escáner Espía**, permitiéndote elegir una **zona circular** del mapa para revelarla durante 45 s.

## Controles
- **Clic Izquierdo / Arrastrar:** Seleccionar unidades (incluidos aviones aparcados en el Aeródromo) o colocar edificio listo
- **Clic Derecho:** Mover, atacar objetivo (los aviones despegan automáticamente; clic derecho sobre tu Aeródromo los manda a aterrizar) o cancelar cola (reembolso 100 %)
- **WASD / Flechas / Minimapa:** Mover cámara
- **Ctrl + 1 / 2 / 3:** Guardar grupos de control (`1 / 2 / 3` para seleccionarlos)
- **Espacio:** Pausa Táctica • **H:** Centrar en base • **E:** Seleccionar ejército • **X:** Detener / ordenar aterrizaje
