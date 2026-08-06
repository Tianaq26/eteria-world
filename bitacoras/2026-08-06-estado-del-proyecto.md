# 📅 06 agosto 2026 — Estado del proyecto y hoja de ruta

> Primera entrada de la bitácora técnica. Resume dónde está el proyecto ahora mismo, cruzando el estado real del código con la planificación narrativa y de sistemas llevada en Notion. Sirve como punto de referencia para futuras entradas: todo lo que aquí aparece como "pendiente" debería ir apareciendo resuelto (o revisado) en bitácoras posteriores.

---

## Resumen ejecutivo

- **Acto I — terminado.** Es el tutorial jugable en Valkar: presentación, primer dragón, ataque de Drakmor, muerte de Arturo, prisión de luz de Sabrina. El conjunto de herramientas técnicas necesarias para producirlo ya está resuelto; lo que queda es contenido (assets por región, bugs semi-críticos conocidos).
- **Acto II — en escritura activa.** Es el mundo abierto real del juego. La estructura narrativa de **Nyru** y **Cartago** ya está completamente detallada fase por fase en Notion (con huecos puntuales marcados `<por definir>`); **Shihima** todavía es solo un esqueleto construido por analogía con las otras dos regiones — su narrativa no está escrita.
- **Reconocimiento oficial:** 🥇 Medalla de Oro Nacional en **Infomatrix Costa Rica**, con representación de Costa Rica en **Infomatrix Iberoamérica (México, junio 2026)**.
- **Prioridad técnica inmediata:** sistema de **generación procedural de terreno**, para poder producir el resto de regiones a un ritmo razonable sin modelarlas a mano capa por capa.

---

## 1. Estado narrativo (fuente: Notion)

### Acto I — cerrado
El libro de historia y el timeline de misiones del Acto I están alineados y completos: introducción, recados iniciales, elección del primer dragón en el Santuario, ataque de Drakmor sobre Valkar, muerte de Arturo, y el cierre nuevo (no estaba en la versión original en formato libro): Sabrina crea una prisión de luz alrededor de Valkar con el Dragón de la Vida y la Luz, queda atrapada dentro conteniendo al **Dragón del Alma**, y entrega a Sebastián la misión de reunir tres ejércitos y tres dragones legendarios.

### Acto II — mundo abierto, en construcción
Estructura general: reunir **3 ejércitos + 3 dragones legendarios** en la ruta **Nyru → Cartago → Shihima** (Valkar bloqueada por asedio, Drakmor bloqueada por un velo oscuro).

| Región | Estado narrativo | Dragón legendario | Personaje de alianza |
|---|---|---|---|
| Nyru | ✅ Completa, 10 fases detalladas | Azuarys (agua) | Selena |
| Cartago | ✅ Completa, 7 fases detalladas (con 2 conflictos de canon por resolver) | Talamanca (tierra) | Carlos Sibaja / Comandante Ash |
| Shihima | ⏳ Esqueleto sin narrativa — solo personajes y localizaciones sueltas | Yamata no Orochi (candidato, sin confirmar) | Princesa Saray (rol sin definir) |

**Huecos de canon abiertos que bloquean producción** (de mayor a menor impacto):
1. Shihima entera sin escribir — bloquea toda la región 3.
2. Dragones legendarios de Valkar + el par Luz/Oscuridad — bloquea el cierre del Acto II y todo el Acto III.
3. Acto III completo — sin escribir.
4. Cartago: decidir si **David** (libro) y **Don Ramón Soto** (página de región) son el mismo personaje, y si **Carlos Sibaja** y **Comandante Ash** se unifican en un solo representante de la alianza.
5. Nombres pendientes en Nyru (rancho, capitán, playa, islas, cordillera) y varios objetivos jugables `<por definir>` en Cartago fase 5.

### Acto III
Sin escribir. Los ganchos ya identificados: recuperar Valkar (Las Vías Cortadas), el dragón de la Oscuridad y su ejército de espectros, el arco de Sabrina contra el Heraldo de Drakmor, y el desenlace general.

---

## 2. Estado técnico — pendientes activos (fuente: Notion, tablero de Pendientes)

Agrupados por área, en el orden aproximado en que se están abordando:

**Mundo y generación**
- Sistema de generación procedural de terreno (relieve, césped, ríos, caminos, densidad de montañas — parametrizable por región). Es el ítem de mayor prioridad: condiciona la velocidad de producción de todas las regiones que faltan.
- Sistema de mapa por niveles de zoom + niebla de descubrimiento progresivo (se despeja al ayudar a un rancho).
- Sistema de bloqueo de zonas por niebla — domo oscuro de shader para Drakmor, niebla densa con *splitline* para Valkar al inicio.

**Combate y dragones**
- VFX y animaciones nuevas de dragones.
- Nuevos ataques y nuevas especies de dragones.
- Estructura de clases de dragones (base + subclases, legendarios como caso especial).
- Estado alterado de "Corrupción" en combate + consumible que lo cura (depende de si la mecánica de la flor de Selena se confirma como canon).
- Combate con fases y 2v1 (jefe + jinete) — el sistema actual de `DVD.cs` no lo soporta todavía.
- Combate abierto con aliados NPC — hoy solo existe 1v1 por turnos.

**Sistemas de mundo**
- Sistema de hangar como punto variable (no solo un lugar fijo — también en ranchos).
- Sistema de comida nuevo con bonos por efecto (velocidad de vuelo, sprint, etc.).
- IA y optimización de NPCs + atlas de texturas para GPU instancing.
- Sistema de mariposas y pájaros (máquina de estados, generación aleatoria, huida del jugador).
- Sistema de soldados patrullando caminos de Valkar en grupos.

**Narrativa → mecánica**
- Sigilo (conos de visión, detección, fallo de misión) — requerido por Nyru fase 7a.
- Escolta con condición de fallo — requerido por Nyru fase 7b.
- Rastreo por pistas en el mundo — requerido por Nyru fase 7c.
- Misiones paralelas (el gestor de misiones actual, `GDM`, es lineal de índice único) — requerido en cuanto arranca el Acto II.
- Acompañante NPC con agenda oculta que sabotea objetivos — requerido por Cartago.
- Rito de purificación reutilizable entre las 3 regiones.

**Cinemáticas**
- Cinemática de Sabrina (Acto I) y cinemática de cierre del Acto I.
- Guion, dirección de arte y plan de producción de "El Origen de Eteria" ya está escrito y aprobado (2026-07-31) — pendiente de producción técnica (9 estampas estilo pergamino, parallax, ~2:40).

---

## 3. Reconocimientos

- 🥇 **Medalla de Oro Nacional — Infomatrix Costa Rica**
- 🌎 **Representación de Costa Rica en Infomatrix Iberoamérica, México — junio 2026**
- 🏫 Representación del colegio en Expotécnica Regional

---

## 4. Próxima entrada de bitácora

Debería cubrir, en cuanto estén resueltos: avance del sistema de generación procedural (primer prototipo funcional), y cualquier decisión de canon tomada sobre los huecos narrativos de la sección 1 — ambos son los bloqueadores actuales de mayor impacto para seguir produciendo contenido del Acto II.
