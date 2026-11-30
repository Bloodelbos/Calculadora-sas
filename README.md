# Calculadora de nómina SAS 2027 · TSE

Calcula el sueldo bruto y neto del personal de centros sanitarios del Servicio Andaluz de Salud con la subida del **4,5 %** de 2027 (Real Decreto-ley 37/2026), indicando el **IRPF** de cada persona.

- Todos los puestos del Anexo I de la Resolución 0002/2026 de la Dirección General de Personal del SAS.
- Trienios de varios grupos o categorías, carrera profesional, otros complementos y C.R.P.
- Seguridad Social 2026 y 2027 (incluido el MEI).
- Funciona en móvil y se puede instalar como app, también sin conexión.

Resultado orientativo: no sustituye a la nómina oficial.

## Publicarla con GitHub Pages

1. En GitHub, crea un repositorio nuevo y público (por ejemplo `calculadora-sas`).
2. Pulsa **Add file → Upload files** y arrastra **todos** los archivos de esta carpeta, incluido `.nojekyll`. Pulsa **Commit changes**.
3. Ve a **Settings → Pages**. En *Source* elige **Deploy from a branch**, rama **main**, carpeta **/ (root)** y pulsa **Save**.
4. Al cabo de 1 o 2 minutos estará en `https://TU-USUARIO.github.io/calculadora-sas/`.

## Instalarla como app

- **Android / Chrome / Edge:** abre la dirección → menú ⋮ → **Instalar aplicación**.
- **iPhone / iPad (Safari):** botón Compartir → **Añadir a pantalla de inicio**.
- **Ordenador (Chrome / Edge):** icono de instalar en la barra de direcciones.

## Actualizar las cuantías

Cuando se publiquen nuevas tablas, sube un nuevo `index.html` y cambia el número de versión en la primera línea de `sw.js` (`nomina-sas-2027-v3` → `v4`) para que los móviles que ya la tienen instalada descarguen la nueva versión.
