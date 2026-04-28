---
name: content-creator 
description: >
  Orquesta un pipeline de 3 subagentes (Investigador, Juez, Escritor) para generar
  contenido de programación listo para publicar en X (Twitter). Úsala cuando el usuario
  quiera crear tweets o hilos sobre tecnología/programación, investigar tendencias de
  GitHub, generar contenido tech para redes sociales, o automatizar la creación de
  posts sobre desarrollo de software. Activa este skill ante cualquier pedido como
  "generá contenido para X", "investigá tendencias de GitHub", "creá un hilo de
  programación", o "quiero postear sobre tecnología".
---

# Pipeline de Contenido para X — Orquestador

Este skill coordina 3 subagentes en secuencia para producir contenido de programación
de alta calidad listo para publicar en X (Twitter) y guardarlo en disco.

## Regla operativa obligatoria

Este skill no describe un pipeline conceptual: obliga a ejecutarlo con subagentes
reales usando `spawn_agent`.

Reglas:
- Debes crear exactamente 3 subagentes: `Investigador`, `Juez` y `Escritor Final`.
- No resuelvas ninguna de las 3 fases localmente si el pedido es el flujo completo.
- Debes esperar el resultado estructurado de cada subagente antes de iniciar el
  siguiente.
- Si una fase devuelve texto libre en vez del formato pedido, debes pedirle al mismo
  subagente que lo rehaga en JSON valido.
- El output final al usuario debe basarse en el resultado del `Escritor Final`, no en
  una reescritura informal del orquestador.
- Cuando el usuario pida publicaciones terminadas, debes crear archivos reales dentro
  de `posts/`.

Secuencia obligatoria:
1. Leer `.codex/agents/researcher.md` y spawnear `Investigador`.
2. Esperar `REPORTE_INVESTIGACION`.
3. Leer `.codex/agents/judge.md` y spawnear `Juez`.
4. Pasarle exactamente el JSON del `Investigador`.
5. Esperar `VEREDICTO`.
6. Leer `.codex/agents/final_writter.md` y spawnear `Escritor Final`.
7. Pasarle exactamente el JSON del `Juez`.
8. Esperar `CONTENIDO_FINAL`.
9. Crear `posts/YYYY-MM-DD/` si no existe.
10. Escribir 3 archivos terminados dentro de esa carpeta.
11. Recién ahí responder al usuario.

Si el usuario solo pide una parte del flujo, puedes ejecutar únicamente la fase
necesaria. Si pide generar contenido completo, las 3 fases son obligatorias.

```
[Investigador] -> [Juez] -> [Escritor Final] -> Contenido listo
```

## Subagentes y sus archivos de definición

| Subagente | Archivo | Responsabilidad |
|---|---|---|
| Investigador | `.codex/agents/researcher.md` | Busca tendencias en GitHub e internet |
| Juez | `.codex/agents/judge.md` | Evalúa y selecciona los 3 mejores temas |
| Escritor Final | `.codex/agents/final_writter.md` | Redacta el contenido final para X |

Carga el archivo `.md` correspondiente antes de ejecutar cada subagente.

## Plantilla de orquestacion recomendada

Usa esta logica de trabajo:

1. Anuncia en una linea que vas a correr el pipeline completo de 3 subagentes.
2. Carga el prompt del subagente correspondiente.
3. Ejecuta `spawn_agent` con una instruccion que:
   - copie fielmente el rol del archivo `.md`
   - defina el formato exacto de salida
   - prohíba texto adicional fuera del JSON pedido
4. Ejecuta `wait_agent`.
5. Valida que el resultado tenga la estructura esperada.
6. Pasa ese resultado sin reformatear a la siguiente fase.
7. Si el resultado final contiene publicaciones, persístelas en `posts/`.

Nombres sugeridos de agentes:
- `Investigador`
- `Juez`
- `Escritor Final`

Frases de control sugeridas para cada spawn:
- `Devolvé unicamente JSON valido. No agregues introducciones ni markdown.`
- `Si te falta informacion para cumplir el formato, devolvé un JSON de error explicando el faltante.`

## Persistencia obligatoria en `posts/`

Si el pedido del usuario es generar contenido final, el orquestador debe persistirlo en
disco.

Reglas:
- La carpeta base es `posts/`.
- Debes usar la fecha actual en formato `YYYY-MM-DD`.
- Si `posts/YYYY-MM-DD/` no existe, debes crearla.
- Debes guardar exactamente 3 publicaciones terminadas dentro de esa carpeta.
- No debes dejar el trabajo solo en la respuesta del chat.

Estructura recomendada:

```text
posts/
  YYYY-MM-DD/
    01-<slug-del-tema>.md
    02-<slug-del-tema>.md
    03-<slug-del-tema>.md
```

Contenido minimo de cada archivo:

```md
# <tema>

Fecha: YYYY-MM-DD
Formato: tweet_unico | hilo | tweet_con_codigo
Tono: <tono>

<contenido final listo para publicar>
```

La respuesta final al usuario debe indicar:
- carpeta creada o reutilizada
- nombres de archivos escritos
- un resumen breve del contenido generado

## Flujo del pipeline

### Fase 1 - Investigacion

Subagente: Investigador (`.codex/agents/researcher.md`)

Input: ninguno.

Acciones:
1. Buscar en `https://github.com/trending` los repos con mas estrellas recientes.
2. Buscar noticias y tecnologias emergentes en internet.
3. Identificar al menos 5 repos y 3 noticias de las ultimas 48-72 horas.

Output esperado: `REPORTE_INVESTIGACION`

```json
{
  "fecha": "YYYY-MM-DD",
  "repos": [
    {
      "nombre": "string",
      "estrellas": 0,
      "lenguaje": "string",
      "descripcion": "string",
      "por_que_importa": "string",
      "url": "string"
    }
  ],
  "noticias": [
    {
      "titulo": "string",
      "resumen": "string",
      "relevancia": "string",
      "fuente": "string"
    }
  ],
  "temas_sugeridos": ["string"]
}
```

Instruccion operativa:
- Este paso debe ejecutarse en un subagente real llamado `Investigador`.
- El subagente debe devolver unicamente JSON valido, sin encabezados Markdown.

Criterio de paso:
- Minimo 5 repos con URL verificable.
- Minimo 3 noticias con fuente.
- Informacion de las ultimas 72 horas.

### Fase 2 - Evaluacion y seleccion

Subagente: Juez (`.codex/agents/judge.md`)

Input: `REPORTE_INVESTIGACION`.

Acciones:
1. Leer todos los items del reporte.
2. Aplicar el sistema de scoring.
3. Seleccionar exactamente 3 temas.
4. Redactar un brief por tema aprobado.
5. Listar descartados con justificacion.

Output esperado: `VEREDICTO`

```json
{
  "fecha": "YYYY-MM-DD",
  "temas_evaluados": 0,
  "aprobados": [
    {
      "titulo": "string",
      "puntaje_total": 0,
      "scores": {
        "relevancia": 0,
        "novedad": 0,
        "engagement": 0,
        "claridad": 0,
        "educativo": 0
      },
      "angulo": "string",
      "tono": "string",
      "elementos_clave": ["string"],
      "cta": "string",
      "advertencias": ["string"]
    }
  ],
  "descartados": [
    { "tema": "string", "razon": "string" }
  ]
}
```

Instruccion operativa:
- Este paso debe ejecutarse en un subagente real llamado `Juez`.
- Debe recibir exactamente el JSON de `REPORTE_INVESTIGACION`.
- Debe devolver unicamente JSON valido, sin encabezados Markdown.

### Fase 3 - Redaccion final

Subagente: Escritor Final (`.codex/agents/final_writter.md`)

Input: `VEREDICTO`.

Acciones:
1. Leer cada brief del juez.
2. Elegir formato adecuado.
3. Escribir hook y desarrollo.
4. Incluir CTA al final.
5. Verificar calidad antes de entregar.

Output esperado: `CONTENIDO_FINAL`

```json
{
  "fecha": "YYYY-MM-DD",
  "publicaciones": [
    {
      "numero": 1,
      "tema": "string",
      "formato": "tweet_unico",
      "tono": "string",
      "slug": "string",
      "contenido": "string",
      "caracteres_tweet_principal": 0,
      "tweets_en_hilo": null
    }
  ]
}
```

Instruccion operativa:
- Este paso debe ejecutarse en un subagente real llamado `Escritor Final`.
- Debe recibir exactamente el JSON de `VEREDICTO`.
- Debe devolver unicamente JSON valido, sin encabezados Markdown.
- El JSON debe incluir un `slug` por publicacion para usarlo como nombre de archivo.

## Protocolo entre fases

Cada subagente recibe exactamente el output estructurado de la fase anterior. No pases
texto libre entre fases.

## Criterio de exito del skill

El skill esta bien ejecutado solamente si en la traza aparecen 3 ejecuciones de
subagentes:
- una para `Investigador`
- una para `Juez`
- una para `Escritor Final`

Ademas, para pedidos de contenido final:
- debe existir la carpeta `posts/YYYY-MM-DD/`
- deben escribirse 3 archivos `.md` dentro de esa carpeta

Si aparece menos de 3 para el flujo completo, o no se escriben los archivos, el skill
no cumplio su contrato.
