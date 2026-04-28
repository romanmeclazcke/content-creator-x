# Content Creator X

Skill para Codex que orquesta 3 subagentes y genera contenido de programación listo
para publicar en X, guardándolo automáticamente en disco.

## Qué hace

El flujo completo usa 3 roles:

1. `Investigador`
   Busca tendencias recientes en GitHub y noticias del ecosistema dev.
2. `Juez`
   Evalúa los temas encontrados y selecciona exactamente 3.
3. `Escritor Final`
   Convierte esos 3 temas en publicaciones terminadas.

Cuando el pedido es generar contenido final, el skill no debe responder solo con ideas:
debe crear archivos reales dentro de `posts/<YYYY-MM-DD>/`.

## Estructura del proyecto

```text
.agents/skills/content-creator/SKILL.md
.codex/agents/researcher.md
.codex/agents/judge.md
.codex/agents/final_writter.md
posts/
```

## Cómo se usa

Este proyecto está pensado para usarse desde Codex con el skill `content-creator`.

Ejemplos de pedidos:

- `Generá 3 publicaciones sobre tendencias de programación para X`
- `Investigá GitHub Trending y escribí 3 posts listos para publicar`
- `Quiero postear hoy sobre tecnología y programación`

## Flujo esperado

Para un pedido completo, el orquestador debe:

1. Ejecutar un subagente `Investigador`.
2. Esperar un `REPORTE_INVESTIGACION` en JSON.
3. Ejecutar un subagente `Juez`.
4. Pasarle exactamente el JSON del investigador.
5. Esperar un `VEREDICTO` en JSON.
6. Ejecutar un subagente `Escritor Final`.
7. Pasarle exactamente el JSON del juez.
8. Esperar `CONTENIDO_FINAL` en JSON.
9. Crear `posts/<fecha-actual>/` si no existe.
10. Escribir 3 archivos Markdown con las publicaciones terminadas.

## Salida en disco

La salida se guarda en esta forma:

```text
posts/
  YYYY-MM-DD/
    01-<slug-del-tema>.md
    02-<slug-del-tema>.md
    03-<slug-del-tema>.md
```

Cada archivo contiene como mínimo:

```md
# <tema>

Fecha: YYYY-MM-DD
Formato: tweet_unico | hilo | tweet_con_codigo
Tono: <tono>

<contenido final listo para publicar>
```

## Contrato del skill

- Debe usar exactamente 3 subagentes para el flujo completo.
- Cada fase debe devolver JSON válido.
- No debe pasar texto libre entre fases.
- Si el usuario pidió contenido final, deben existir 3 archivos `.md` en
  `posts/<fecha-actual>/`.

Si falta alguno de esos puntos, el flujo está incompleto.

## Archivos importantes

- [`.agents/skills/content-creator/SKILL.md`](.agents/skills/content-creator/SKILL.md)
  define la orquestación general.
- [`.codex/agents/researcher.md`](.codex/agents/researcher.md) define al investigador.
- [`.codex/agents/judge.md`](.codex/agents/judge.md) define al juez.
- [`.codex/agents/final_writter.md`](.codex/agents/final_writter.md) define al escritor final.

## Notas

- La carpeta `posts/` puede estar vacía al inicio.
- El skill está diseñado para trabajar con información reciente.
- La calidad final depende de que el runtime de Codex ejecute correctamente los 3
  subagentes y permita persistir archivos en el workspace.
