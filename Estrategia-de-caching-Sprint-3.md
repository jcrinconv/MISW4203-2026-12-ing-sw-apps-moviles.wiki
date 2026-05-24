# Estrategias de Caching - Optimización de Memoria

## 1. Continuidad desde Sprint 1

### 1.1 Estrategias de caching que continúan activas

Las estrategias implementadas en el Sprint 2 se mantienen como base del sistema de caché de la aplicación:

| Estrategia | Recurso optimizado | Mecanismo |
|------------|--------------------|-----------|
| CacheManager | Red, latencia, batería | Singleton en memoria con Cache-Aside |
| Glide | Red, memoria con imágenes, UX | LRU automático (memoria + disco) |

El patrón Cache-Aside sigue operando en todos los repositorios existentes: 

| Repositorio | Método | Dato cacheado |
|-------------|--------|---------------|
| `AlbumRepositoryImpl`| `getAlbums()` | Lista de álbumes |
| `AlbumRepositoryImpl`| `getAlbumById(id)` | Detalle de álbum por ID |
| `MusicianRepositoryImpl`| `getMusicians()` | Lista de músicos | 
| `MusicianRepositoryImpl`| `getMusicianById(id)` | Detalle de músico por ID |
| `MusicianRepositoryImpl`| `getPerformerPrizesByMusicianId(id)` | Premios por músico |
| `CollectorRepositoryImpl`| `getCollectors()` | Lista de coleccionistas |

---

## 2. Nuevas estrategias de caching - Sprint 3

### 2.1 Refactorización de CacheManager - eliminación de dependencia de Context

**Caso optimizado:** En el Sprint 2, `CacheManager` requería un `Context` como parámetro en cada llamada a `getInstance(context)`, acoplando el sistema de caché a la capa de Android y dificultando su uso en capas de datos puras.

**Optimización implementada:** `CacheManager` fue refactorizado para ser independiente del contexto. Todas las llamadas pasaron de:

```kotlin
// Sprint 2
CacheManager.getInstance(context).getAlbums()
CacheManager.getInstance(context).addAlbums(albums)
```

a: 

```kotlin
// Sprint 3
CacheManager.getInstance().getAlbums()
CacheManager.getInstance().addAlbums()
```

**Beneficio:** El `CacheManager` ahora puede ser consumido desde cualquier capa sin necesidad de propagar el `Context`, simplificando los repositorios y reduciendo el acoplamiento arquitectural.

### 2.2 Caching de detalle de coleccionista

La consulta del detalle de un coleccionista fue una funcionalidad añadida en este sprint. Siguiendo el patrón establecido por las micro-optimizaciones, el detalle de un coleccionista también es guardado en caché:

```kotlin
override suspend fun getCollectorById(id: Int): Collector {
    val potentialResp = CacheManager.getInstance().getCollectorDetail(id)
    return if (potentialResp == null) {
        Log.d("Cache decision", "get collector $id from network")
        val collector = remoteDataSource.fetchCollectorById(id)
        CacheManager.getInstance().addCollectorDetail(id, collector)
        collector
    } else {
        Log.d("Cache decision", "return collector $id from cache")
        potentialResp
    }
}
```

**Beneficio observable:** La segunda apertura del detalle de un coleccionista resuelve su información en memoria (~ms) sin llamadas a red, reduciendo la latencia percibida y el consumo de datos.

### 2.3 Caching de datos de formulario (Géneros y Sellos Discográficos)

Para el formulario de creación de un álbum, como existe la posibilidad de obtener los géneros y sellos discográficos de manera remota, se incorporó caché para almacenar sus datos. Ejemplo:

```kotlin
override suspend fun getGenres(): List<String> {
    val potentialResp = CacheManager.getInstance().getGenres()
    return if (potentialResp.isEmpty()) {
        Log.d("Cache decision", "get genres from network")
        val genres = remoteDataSource.fetchGenres()
        CacheManager.getInstance().addGenres(genres)
        genres
    } else {
        Log.d("Cache decision", "return ${potentialResp.size} genres from cache")
        potentialResp
    }
}
```

**Beneficio observable:** La segunda apertura del formulario de creación resuleve géneros y sellos en memoria (~ms) sin llamadas a red, reduciendo la latencia percibida y el consumo de datos.

### 2.4 Invalidación de caché en operaciones de escritura

**Caso optimizado:** En el Sprint 2, el caché no se invalidaba al crear o modificar datos, lo que podía ocasionar que la app mostrar información obsoleta tras una operación de escritura exitosa.

**Optimización implementada:** Se incorporó invalidación selectiva del caché en las operaciones de mutación de `AlbumRepositoryImpl`:

| Operación | Caché invalidado | Motivo |
|-----------|------------------|--------|
| `createAlbum()` | `clearAlbums()` | La lista de álbumes cambió, debe refrescarse |
| `addTrack()` | `clearAlbumDetail()` | El detalle del álbum cambió, debe refrescarse |

```kotlin
override suspend fun createAlbum(album: AlbumRequest): Album {
    val result = remoteDataSource.createAlbum(album)
    // Clear albums cache to force refresh
    CacheManager.getInstance().clearAlbums()
    return result
}

override suspend fun addTrack(albumId: Int, track: TrackRequest): Track {
    val result = remoteDataSource.addTrack(albumId, track)
    // Clear album detail cache to force refresh
    CacheManager.getInstance().clearAlbumDetail(albumId)
    return result
}
```

**Beneficio:** Garantiza consistencia entre los datos mostrados en UI y el estado real del backend después de cualquier operación de escritura, evitando que el usuario vea datos obsoletos.

---

## 3. Diagrama de arquitectura de caching actualizado

```
┌──────────────────────────────────────────────────────────┐
│ UI Layer                                                 │
│  AlbumListFragment · AlbumDetailFragment                 │
│  AlbumCreateFragment · TrackAssociateFragment            │
│  MusicianListFragment · MusicianDetailFragment           │
│  CollectorListFragment                                   │
└───────────────────────────┬──────────────────────────────┘
                            │ observa LiveData
                            ▼
┌──────────────────────────────────────────────────────────┐
│ ViewModels                                               │
│  AlbumViewModel · AlbumDetailViewModel                   │
│  AlbumCreateViewModel · TrackAssociateViewModel          │
│  MusicianViewModel · MusicianDetailViewModel             │
│  CollectorViewModel                                      │
└───────────────────────────┬──────────────────────────────┘
                            │ suspend fun
                            ▼
┌──────────────────────────────────────────────────────────┐
│ Repository Layer (lógica Cache-Aside + Invalidación)     │
│  AlbumRepositoryImpl                                     │
│  MusicianRepositoryImpl                                  │
│  CollectorRepositoryImpl                                 │
└──────────┬──────────────────────────┬────────────────────┘
           │                          │
     Cache Hit                  Cache Miss / Escritura
           │                          │
           ▼                          ▼
┌─────────────────────┐   ┌─────────────────────────┐
│ CacheManager        │   │ RemoteDataSource        │
│ (Singleton)         │   │  → Retrofit + OkHttp3   │
│ sin Context ← NUEVO │   │  → Backend API          │
│                     │   └────────────┬────────────┘
│ albums: List        │                │
│ musicians: List     │◄───────────────┘
│ collectors: List    │   guarda en caché
│ albumDetails: Map   │
│ musicianDetails: Map│
│ performerPrizes: Map│
│ genres: List     ← NUEVO Sprint 3
│ recordLabels: List ← NUEVO Sprint 3
│                     │
│ clearAlbums()    ← NUEVO: invalidación
│ clearAlbumDetail()← NUEVO: invalidación
└─────────────────────┘

┌──────────────────────────────────────────────────────────┐
│ Glide (paralelo, en UI Layer)                            │
│                                                          │
│  ImageView.load(url)                                     │
│       ↓                                                  │
│  Memory LRU → Disk Cache → Network (OkHttp3)             │
│       ↓           ↓              ↓                       │
│    instant     ~10-50ms      ~500-1500ms                 │
└──────────────────────────────────────────────────────────┘
```

---

## 4. Resumen por pantalla actualizado

| Pantalla | Caché de datos | Caché de imágenes | Beneficio observable |
|----------|----------------|-------------------|---------------------|
| Lista de álbumes | `getAlbums()` → lista en memoria | Portadas via Glide | Segunda visita instantánea, scroll fluido |
| Detalle de álbum | `getAlbumDetail(id)` → mapa por ID | Portada grande via Glide | Revisitar mismo álbum sin espera | 
| Crear álbum | `getGenres()` + `getRecordLabels()` → listas en memoria | - | Formulario abre sin llamadas a red en segunda apertura | 
| | `clearAlbums()` tras éxito | - | Listado de álbumes siempre refleja el álbum añadido | 
| Asociar canción | `clearAlbumDetail()` tras éxito | - | Detalle del álbum siempre refleja tracks actualizados | Lista de músicos | `getMusicians()` → lista en memoria | Fotos via Glide | Navegación sin recarga |
| Detalle de músico | `getMusicianById(id)` + `getPerformerPrizes(id)` | Foto via Glide | Premios y datos cargados al instante |
| Lista de coleccionistas | `getCollectors()` → lista en memoria | - | Datos disponibles sin red |
| Detalle de coleccionista | `getCollectorById(id)` → mapa por ID | Fotos de artistas y portadas de álbumes via Glide | Revisitar mismo coleccionista sin espera |

---

## 5. Correlación con Perfilamiento

Referencia: `Perfilamiento y resultados Sprint 3.xlsx`

Las micro-optimizaciones implementadas se correlacionan directamente con cambios observables en las métricas de memoria y concurrencia obtenidas durante el perfilamiento:

- **Gestión de hilos y concurrencia:** Las optimizaciones relacionadas con RecyclerView, DiffUtil y caching de Retrofit ayudan a reducir trabajo redundante en el UI Thread y estabilizar parcialmente la cantidad de hilos en varias HUs, especialmente en Android 13. En Android 15 y 16 el comportamiento es más variable debido a los mecanismos internos de scheduling y distribución automática de tareas presentes en versiones recientes del sistema operativo.

- **Consumo de memoria:** La reutilización de objetos pesados como SimpleDateFormat, junto con la reducción de recreaciones innecesarias de vistas y servicios Retrofit, contribuye a disminuir el uso de memoria en varias historias de usuario. Sin embargo, DiffUtil y RecyclerView requieren estructuras auxiliares para calcular diferencias y reciclar vistas, por lo que algunas HUs presentan incrementos moderados de RAM, particularmente en Android 15 y 16.

- **Renderizado y trabajo de UI:** La eliminación de overdraw innecesario, la optimización de vector drawables y la migración desde inflado manual de vistas hacia RecyclerView reducen operaciones redundantes de renderizado y recreación de layouts. Aunque el impacto es más visible en dispositivos con Android 13, estas mejoras contribuyen a estabilizar el comportamiento general de la interfaz en todos los dispositivos evaluados.

Las micro-optimizaciones actúan como una estrategia de reducción de trabajo redundante al intercambiar un pequeño costo adicional de memoria auxiliar por una mejor reutilización de recursos, menor recreación de vistas y una gestión más eficiente de operaciones repetitivas de UI y red.

---

## 6. Conclusión

En el Sprint 3 se extiende la estrategia de caching del Sprint 2 en tres dimensiones:

1. **Refactorización estructural:** `CacheManager` eliminó su dependencia de `Context`, mejorando la arquitectura y testeabilidad.
2. **Cobertura de nuevos datos:** El detalle de un coleccionista, los géneros y los sellos discográficos se cachean, completando la cobertura para todos los flujos de lectura incluyendo el de creación.
3. **Consistencia tras escritura:** La invalidación selectiva de caché garantiza que los datos mostrados en UI reflejen siempre el estado real del backend.

| Estrategia | Recurso optimizado | Mecanismo |
|------------|--------------------|-----------|
| CacheManager | Red, latencia, batería | Singleton en memoria con Cache-Aside + Invalidación |
| Glide | Red, memoria de imágenes, UX | LRU automático (memoria + disco) | 
| Micro-optimizaciones | CPU, GPU, memoria | Caching de instancias, reducción de jerarquía, limpieza de recursos | 

---

**Tecnologías:** Glide 5.0.7 · OkHttp3 5.3.2 · Retrofit2 3.0.0 · Kotlin Coroutines