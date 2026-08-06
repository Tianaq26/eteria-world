# 🏛️ Arquitectura General — Eteria World

> Cómo está organizado el proyecto a nivel de código: el patrón de estado global, la jerarquía de clases de datos, la estructura de carpetas y las convenciones que se siguen (y las que todavía están en deuda técnica). Documentación basada directamente en el código fuente de `eteria-1.0`.

---

## Índice

1. [El patrón central: DataBase1 como God Class](#1-el-patrón-central-database1-como-god-class)
2. [Jerarquía de clases de datos](#2-jerarquía-de-clases-de-datos)
3. [Guardado y carga](#3-guardado-y-carga)
4. [Estructura de carpetas](#4-estructura-de-carpetas)
5. [Convenciones de nombres](#5-convenciones-de-nombres)
6. [Mapa de sistemas por carpeta](#6-mapa-de-sistemas-por-carpeta)
7. [Deuda técnica reconocida](#7-deuda-técnica-reconocida)

---

## 1. El patrón central: DataBase1 como God Class

Todo el estado del juego —inventario, dragones del jugador, misiones, clima, progreso de guardado— vive en un único `MonoBehaviour` singleton: `DataBase1`. No es un patrón que se recomiende para un proyecto de equipo grande, pero para un desarrollo individual de este tamaño mantiene el acceso a datos compartidos simple y predecible: cualquier script en cualquier escena puede leer o modificar el estado global sin pasar referencias manualmente entre objetos.

```mermaid
graph TD
    DB[(DataBase1\nSingleton — 2200+ líneas)]

    DB -->|inventario, jades| UI[Scripts de UI\nUIp · UIi · UIT1]
    DB -->|PlayerDragons, dragonactivo| DRAGONS[Sistema de Dragones\nCMD · CD · CDS]
    DB -->|peleaActiva| COMBAT[Combate por turnos\nDVD]
    DB -->|misionActual, indices| MISSIONS[Gestor de misiones\nGDM]
    DB -->|clima, hora| WORLD[Clima y tiempo\nCCL · Tiempo]
    DB -->|volar, dragonAc| PLAYER[Player\nmovimiento2, cámara]
    DB -->|Guardar / Cargar| DISK[(persistentDataPath\nJSON)]
```

Acceso correcto desde cualquier script:

```csharp
DataBase1.Instancia.nombreCampo
```

El singleton se resuelve en `Awake()`: la primera instancia que se ejecuta se asigna a `Instancia` y sobrevive; instancias duplicadas (por ejemplo al recargar una escena que ya trae el prefab) se descartan. Esto es lo que permite que el estado del jugador persista entre escenas sin usar `DontDestroyOnLoad` de forma dispersa por el proyecto.

```csharp
void Awake()
{
    if (Instancia == null)
    {
        Instancia = this;
        // inicialización de listas, catálogos y estado por defecto
    }
    else
    {
        Destroy(gameObject);
    }
}
```

**Por qué este patrón y no inyección de dependencias / ScriptableObjects para todo:** el proyecto es desarrollo individual sin equipo que necesite límites estrictos entre módulos. El costo de un singleton grande (acoplamiento, dificultad de testear) se acepta a cambio de velocidad de iteración. Los datos que sí se comparten como assets independientes del estado de una partida (catálogos de ataques, configuración de césped) ya viven fuera de `DataBase1`, en ScriptableObjects (`SO_Ataque`, `SO_CatalogoAtaques`, `SO_GrassSettings`, `SO_GrassToolSettings`) — ver sección 6.

---

## 2. Jerarquía de clases de datos

Dentro de `DataBase1.cs` vive también la jerarquía de clases que modela cada objeto que puede existir en el inventario o en el mundo. Todas heredan de una base común:

```mermaid
classDiagram
    class ObjetoBase {
        +int id
        +string nombre
        +int cantidad
        +Sprite img
        +int rareza
    }
    class ObjetoInerte {
        +int precio
    }
    class Armas {
        +GameObject mesh1
        +int damage
        +int durabilidad
    }
    class Armaduras {
        +int parte
        +GameObject mesh1
    }
    class Pez {
        +int nivel
        +sabor
    }
    class Dragones {
        +material
        +ataques
    }
    class ObjetoConsumible
    class Comidas {
        +receta
    }
    class foodsP

    ObjetoBase <|-- ObjetoInerte
    ObjetoBase <|-- Armas
    ObjetoBase <|-- Armaduras
    ObjetoBase <|-- Pez
    ObjetoBase <|-- Dragones
    ObjetoBase <|-- ObjetoConsumible
    ObjetoConsumible <|-- Comidas
    ObjetoConsumible <|-- foodsP
```

`ObjetoBase` fija el contrato mínimo (id, nombre, cantidad, imagen, rareza) que la UI de inventario necesita para renderizar cualquier ítem sin conocer su tipo concreto — la UI itera colecciones de `ObjetoBase` y hace *casting* solo cuando necesita un campo específico (ej. `damage` de un `Armas`).

El campo `rareza` (0=común → 4=legendario) es compartido por todos los objetos y controla directamente el color de borde/insignia en la UI Toolkit del inventario.

---

## 3. Guardado y carga

El guardado usa `JsonUtility` serializando a `Application.persistentDataPath`, con clases `_Serializadas` intermedias (región `SAVE_LOAD` / `Clases_Serializadas` en `DataBase1.cs`) que traducen el estado en memoria (con referencias a `GameObject`, `Sprite`, etc., que no son serializables) a estructuras planas que sí lo son.

```
Estado en memoria (DataBase1)
    → Construir clases _Serializadas (solo tipos serializables: int, string, float, arrays)
        → JsonUtility.ToJson
            → File.WriteAllText(persistentDataPath)

Carga: proceso inverso
    File.ReadAllText → JsonUtility.FromJson → reconstruir referencias (Sprite, GameObject) desde Resources/catálogos
```

Los `Debug.Log` de diagnóstico del guardado están envueltos en `#if UNITY_EDITOR` para no aparecer en builds de producción — parte de la limpieza del **Lote A** (ver tabla de estado del refactor más abajo).

---

## 4. Estructura de carpetas

```
Assets/
├── Player/             → movimiento, cámara, vida/daño del jugador
├── Scripts/
│   ├── Importantes/     → DataBase1 (god class), Easing, StatsUt, Utilidades, EteriaLOD
│   ├── clases/          → entidades del mundo: CD, CDS, CE, CF, CCE, CT, CCL, CMD, DVD...
│   └── sistemas/        → input, misiones, tiempo, caminos, viento, mapa, localización
├── UI/ui1/              → toda la interfaz UI Toolkit: UIp, UIi, UIDVD, UIF, UIT1, UIA
├── FBX/                 → modelos 3D y sus scripts asociados (dragones, npcs, césped)
├── Timeline/             → scripts de cinemáticas (Unity Timeline + Cinemachine)
├── secundarios/          → objetos del mundo: minerales, animales, plantas, npcs
├── sonido/               → gestión de audio (SMG.cs)
├── vfxGlobal/            → VFX Graph compartidos
├── Editor/               → herramientas de editor bajo el menú "Eteria Tools" — no se compilan en build
├── EteriaWorld/          → contenido generado por región (World Builder)
├── legacy/               → scripts descontinuados, pendientes de eliminación (Lote B)
└── Mains/Librerias/      → librerías de terceros — no se modifican
```

La carpeta `EteriaWorld/` no tiene rutas hardcodeadas en el código de las herramientas de editor: las regiones se crean, renombran y eliminan durante el desarrollo, así que las herramientas resuelven la ruta en runtime con helpers (`FindAllGraphs`, `FolderOf`, `FindLayer` de `EteriaWorldGenSetup`) en lugar de asumir `Assets/EteriaWorld/<Región>/` como constante.

---

## 5. Convenciones de nombres

El proyecto usa nombres de clase abreviados para las entidades más usadas del mundo — una convención heredada de las primeras semanas de desarrollo que se mantiene por compatibilidad con escenas y prefabs ya existentes (renombrarlas es el **Lote D**, pendiente):

| Sigla | Significado |
|-------|-------------|
| `CD` | Dragón compañero activo del jugador |
| `CDS` | IA de dragón salvaje |
| `CE` | Enemigo humanoide |
| `CF` | Fogata / sistema de cocina |
| `CCE` | NPC vendedora |
| `CT` | Trigger de puerta |
| `CCL` | Clima |
| `CFM` | Gestor de fogatas |
| `CTM` | UI de tienda |
| `DVD` | Combate por turnos |
| `GDM` | Gestor de misiones |
| `CMD` | Instanciado/ensamblado del dragón del jugador |

Variables de estado del jugador se mantienen en español, coherente con el resto del proyecto (`volar`, `dragonAc`, `peleaActiva`, `InventarioAbierto`).

Reglas activas al escribir código nuevo:
- Sin `Debug.Log` de producción — solo `Debug.LogWarning` / `Debug.LogError` para diagnóstico real.
- Sin `GameObject.Find()` en código nuevo — referencias por `[SerializeField]`.
- Sin `Input` legacy — solo `UnityEngine.InputSystem` (`Gamepad.current`).
- Coroutines para lógica temporal en vez de cronómetros manuales en `Update()` cuando es posible; si una coroutine es acumulable (puede dispararse varias veces en paralelo), lleva un guard `bool` para evitar ejecuciones simultáneas.

---

## 6. Mapa de sistemas por carpeta

| Carpeta / Sistema | Responsabilidad | Datos que consume de `DataBase1` |
|---|---|---|
| `Player/` | Movimiento (`movimiento2`), cámara, vida y daño | `volar`, `dragonAc`, vida del jugador |
| `Scripts/clases/CMD·CD·CDS·DVD` | Dragones e IA de combate (ver `docs/sistemas/dragones.md`) | `PlayerDragons`, `dragonactivo`, `peleaActiva` |
| `Scripts/sistemas/misiones` | Gestor de misiones (`GDM`), lineal en el Acto I | `misionActual` |
| `Scripts/sistemas/Tiempo` / `Viento` | Ciclo día-noche y viento para vegetación reactiva | `hora`, `clima` |
| `UI/ui1/` | Inventario, tienda, HUD, pantallas de combate (UI Toolkit) | prácticamente todos los campos públicos de `DataBase1` |
| `Timeline/` | Cinemáticas (clase base `Cinematica` + Virtual Cameras priorizadas dinámicamente) | flags de progreso narrativo |
| `Editor/` | Herramientas del World Builder bajo el menú único **Eteria Tools** | — (solo editor, no se compila en build) |
| ScriptableObjects (`SO_Ataque`, `SO_CatalogoAtaques`, `SO_GrassSettings`, `SO_GrassToolSettings`) | Datos de configuración independientes de la partida — catálogos y ajustes que no cambian por jugador | ninguno — viven fuera del singleton por diseño |

---

## 7. Deuda técnica reconocida

El refactor del proyecto está planificado por lotes; se documenta aquí para que la arquitectura de este documento se lea junto con su propio roadmap de limpieza:

| Lote | Estado | Qué resuelve |
|---|---|---|
| A | ✅ Completado | `Debug.Log` de producción y `using` innecesarios eliminados |
| B | ⏳ Pendiente | Eliminar scripts legacy confirmados (ej. `movimiento.cs`, reemplazado por `movimiento2.cs`) |
| C | ⏳ Pendiente | Resolver `CCA.cs` duplicado en dos rutas — Unity no compila si ambas definen la misma clase |
| D | ⏳ Pendiente | Renombrar clases crípticas (`CD` → `DragonController`, etc.) |
| E | ⏳ Pendiente | Renombrar archivos con espacios en el nombre |
| F | ⏳ Pendiente | Limpieza interna de scripts medianos (magic numbers, campos públicos) |
| G | ⏳ Pendiente | Dividir `uiscript2.cs` (1090 líneas) |
| H | ⏳ Pendiente | Dividir `DataBase1.cs` (2200+ líneas) — riesgo alto, se deja para el final |
| I | ⏳ Pendiente | Reemplazar todo `GameObject.Find()` restante por `[SerializeField]` |

Este es el mismo patrón que un estudio adoptaría con deuda técnica heredada: no se detiene el desarrollo de features para refactorizar de golpe, se ataca por lotes priorizados por riesgo, dejando `DataBase1` (el componente más central y más usado desde cualquier escena) para el final.

---

> 📸 *Diagrama sugerido para este documento: mapa visual de escenas → prefabs → scripts que referencian `DataBase1.Instancia`, generado desde el Profiler o manualmente.*
