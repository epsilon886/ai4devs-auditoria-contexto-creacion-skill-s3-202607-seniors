# Entregable · Sesión 3 — Copilotos IA

- **Nombre / usuario: Pablo Samman**
- **Fecha de entrega: 19/07/2026**
- **Repo auditado en la Parte A: Microservicio CRUD de productos basado en NestJS, orientado a RPC mediante NATS, donde se persiste el catálogo en SQLite usando Prisma**

---

## 1. Hallazgos de la auditoría (Parte A)

> 3-5 cosas que el agente **no pudo inferir** del código y que tendrías que decirle explícitamente.
> Redáctalas para que otra persona las entienda sin contexto adicional. **Sin código propietario ni secretos.**

1. Si bien pudo detectar que es un microservicio que pertenece a un conjunto más grande, no pudo detectar los demás servicios, y tampoco el servicio de NATS que comunica a todos (los cuales están al mismo nivel)
2. Si bien detectó que en la estructura de carpetas está la de test, y esta tiene el ejemplo práctico que Nest agrega al crear un nuevo proyecto sin especificar el flag --skip-test, el agente no pudo identificar que no existen test para el proyecto, sino que es el ejemplo general
3. Si bien detectó que la base de datos para persistir la data utiliza SQLite y Prisma como ORM, no detectó ni analizó el schema que el proyecto tiene

---

## 2. SKILL.md de la skill creada (Parte B)

> Pega aquí el contenido completo de tu `.claude/skills/<nombre-skill>/SKILL.md`
> (o enlaza al archivo en tu repositorio sandbox).

```markdown
---
name: commit-conventional
description: Create a Git commit for code changes using a validated Conventional Commit message. Use when review working-tree changes, choose one of feat, fix, style, docs, or refactor, stage the intended files, and commit them with a concise imperative message.
---

# Commit Conventional

Create one focused commit from the current repository changes.

## Workflow

1. Inspect `git status --short`, staged changes with `git diff --cached`, and unstaged changes with `git diff`.
2. Identify the intended, coherent change. Do not include unrelated, generated, secret, or unexpected files. If the changes cannot form one clear commit, ask the user how to split or select them.
3. Select the type:
   - `feat`: add user-visible functionality.
   - `fix`: correct incorrect behavior.
   - `style`: make formatting or style-only changes.
   - `docs`: documentation only changes.
   - `refactor`: restructure code without adding functionality or fixing a bug.

   If none applies, stop and ask for direction; do not invent another type.
4. Derive an optional lowercase scope only when it is evident from the affected area. Omit it otherwise.
5. Write the message in this exact form:

   ```text
   <type>(<optional-scope>): <short description>
   ```

   Require a lowercase, imperative short description with no final period. Keep it specific and concise. Examples:

   ```text
   feat(auth): add google oauth2 login provider
   fix(products): handle missing product status
   style: format dto
   refactor(database): extract connection setup
   ```

6. Validate the message before committing:
   - Use only `feat`, `fix`, `style`, `docs` or `refactor`.
   - Use the colon and single space after the type or scope.
   - Do not capitalize the first letter of the description.
   - Do not end the description with a period.
7. Stage only the selected files with `git add <paths>`. Preserve pre-existing staged work only if it belongs to the same commit; otherwise stop and ask the user.
8. Run an applicable, non-mutating verification command when practical. Report failures accurately; do not hide them.
9. Create the commit with `git commit -m "<validated message>"`.
10. Confirm the result with `git status --short` and `git log -1 --oneline`.

Do not use `--amend`, force options, resets, or destructive Git commands unless the user explicitly requests them.
```

---

## 3. Diario de decisiones

*Skill creada:* commit-conventional, se creó con el propósito de poder realizar los commits para Git de una manera estructurada, siguiendo las convenciones estipuladas en Conventional Commits

*Decisiones de diseño tomadas:*
- Decisión 1: Que siguiera conventional commits, para estandarizar los mensajes y que sean claros
- Decisión 2: Que todo el mensaje sea en minúsculas
- Decisión 3: Que no se incluyan archivos/cambios sensibles, como secretos o keys

*Qué me resultó fácil:*
- Especificar a la IA las restricciones a tener en cuenta y también el hecho de que Conventional Commits tiene una documentación la cual seguir

*Qué me resultó ambiguo o difícil de decidir:*
- Algunas especificaciones del mensaje, además del tono del mismo y qué tan conciso debería ser

*Tiempo real invertido:*
- Aproximadamente 30 minutos, entre un poco de lectura sobre Conventional Commits, toma de decisiones, realización del prompt y el tiempo que demoró el agente para la generación del skill

*Qué probarías si tuvieras más tiempo:*
- Realizaría más pruebas con distintos tipos de commits, para ver si los mensajes generados están bien o si en algún punto falla o no realiza bien la generación del mismo

*¿Usaste IA para crear la skill?* (qué partes generaste con IA y qué partes decidiste tú)
- Sí, utilicé IA para generar la skill. Básicamente utilicé un skill de generación de skills que mi agente posee, dándole las pautas y decisiones que necesitaba para que el skill generado funcione de la manera que necesitaba

### Resultado de la prueba (Paso 8)

- ¿Se activó cuando lo esperabas? Sí, el skill se activó cuando le pedí al agente que realizara commits de cambios en el código
- ¿El resultado fue el que querías? Sí, generó los mensajes como se le fue indicado, además que supo distinguir (para los ejemplos utilizados) de manera correcta tanto el tipo como el scope

### Ejemplo de una prueba realizada

En un proyecto de prueba se agregó un archivo `.md` que contenía únicamente información de documentación. Al solicitar el commit mediante la skill, esta identificó correctamente el cambio como documentación, utilizó el tipo `docs` y generó un mensaje siguiendo el formato Conventional Commits.

mensaje generado: docs: add API integration guide for App X