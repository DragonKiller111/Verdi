# Verdi · sitio en www.verdigt.com

Sitio estático (GitHub Pages). Archivos: `index.html` (acceso), `estudiante.html` (inicio), `modulos.html`, `retos.html`, `clasificacion.html`, `perfil.html`, `profesor.html`, `CNAME`, `.nojekyll`, `404.html`.

## Publicar
Sube estos archivos a la raíz de la rama `main` del repositorio y en *Settings → Pages* elige *Deploy from a branch → main / (root)* con dominio `www.verdigt.com` y *Enforce HTTPS*.

## Cuentas
- Profesor/demo: `VERDI_DEMO126`
- Estudiantes: `VERDI_ESTUDIANTE1` … `VERDI_ESTUDIANTE5`, contraseña `testdeverdi321`

## Progreso: dónde se guarda
Por defecto, **en el navegador de cada estudiante** (localStorage). Así, el profesor solo vería a los estudiantes que usaron su mismo navegador. Para que el progreso viaje en línea y el panel muestre a todos, conecta una base de datos gratuita de Supabase (5 minutos):

1. Crea un proyecto en supabase.com. En *SQL Editor* ejecuta:
```sql
create table progreso (
  usuario text primary key,
  datos jsonb not null,
  actualizado timestamptz default now()
);
alter table progreso enable row level security;
create policy "leer" on progreso for select using (true);
create policy "insertar" on progreso for insert with check (true);
create policy "actualizar" on progreso for update using (true) with check (true);
```
2. En *Project Settings → API* copia la **Project URL** y la clave **anon public**.
3. En `estudiante.html` y `profesor.html` busca `V.REMOTE = { url: '', key: ''` y pega ahí ambos valores (también en `index.html`, que comparte el mismo código). 

## Contraseñas de estudiantes
La primera vez, cada estudiante debe cambiar su contraseña inicial (la escribe dos veces). El profesor la ve en el panel: clic en el estudiante → *Contraseña → Ver*, y puede *Restablecer* a la inicial. Para que esto funcione entre computadoras hace falta Supabase; sin él, solo en el mismo navegador.

## Seguridad (importante)
Para que el profesor pueda ver las contraseñas, estas se guardan **en texto legible** (no cifradas) y cualquiera con la clave pública de Supabase podría leerlas. Aconseja a los niños no reutilizar contraseñas de otros sitios.

Las contraseñas se verifican en el navegador (hash PBKDF2). Sirve para un salón de clases, **no es seguridad real**: quien lea el código puede entrar o editar datos, y la clave anon de Supabase es pública. No guardes datos personales sensibles. Para seguridad real hace falta un servidor con autenticación.

## Reiniciar progreso
El panel ya no tiene botón para reiniciar. Un reinicio general de todos los estudiantes se hace cambiando `V.EPOCH` en el código.

## Nombre
Cuando el estudiante crea su contraseña puede cambiar su nombre (en su perfil); el profesor ve el nombre nuevo.

## Clasificación y premio semanal
Sección "Clasificación" en la plataforma: ranking semanal y de todo el tiempo. Quien gana más XP en una semana (lunes a domingo) es el campeón y, durante la semana siguiente, lleva una corona dorada (en la tabla y arriba), marco dorado en su perfil y el título de campeón. Entre computadoras funciona con Supabase; sin él solo se comparan los estudiantes que usan el mismo navegador.

## Módulos bloqueados
Todos los módulos empiezan bloqueados. En el panel del profesor, la tarjeta "Módulos abiertos para toda la clase" los abre o cierra para todos; en el detalle de cada estudiante se pueden abrir solo para él/ella. Entre computadoras funciona con Supabase (se guarda en la fila `cfg:unlock`); sin él solo aplica en el mismo navegador. La cuenta demo de profesor ve todo abierto. Es un control de aula en el navegador, no seguridad real.

## Sesión
La sesión se cierra sola al cerrar la pestaña o el navegador (se guarda en sessionStorage). Recargar la página o moverse entre estudiante/profesor en la misma pestaña no la cierra.


## Orden de las unidades
Dentro de cada módulo las unidades se abren en orden: la unidad 2 se habilita cuando el estudiante completa la 1 (sus 20 lecciones y el cofre), y así sucesivamente. La cuenta demo de profesor las ve todas abiertas.
