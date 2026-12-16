# Viaje El Resbalón: votación de casas rurales

Una web para que un grupo de 13 amigos elija casa rural para el viaje de agosto de 2027 sin perderse en un chat de cien mensajes. Cada persona entra con su nombre, mira las casas y marca con ♥ las que le gustan. Todos ven los votos de los demás al momento.

**Pruébala:** https://jongar013.github.io/viaje-elresbal-n-/

## De dónde salen las casas

Las casas las buscamos a mano entre todos en Booking, Airbnb, Escapada Rural y otras webs. Luego las pasé a una lista con el precio total para 13 personas y 6 noches, el precio por persona, si tienen piscina y parking, y el enlace a la web donde se reserva. Cuando la web solo daba un precio «desde», lo calculé y lo marqué como aproximado (≈).

La lista completa está en [`casas-2027.md`](casas-2027.md) (para leerla) y en [`casas-2027.json`](casas-2027.json) (la que usa la web).

## Qué hace

- **Votar:** pones tu nombre una vez y das ♥ a las casas que te gustan. Puedes cambiar tus votos cuando quieras.
- **Ver al grupo:** la pestaña «Favoritos del grupo» enseña las casas que tienen algún ♥, con cuántos votos lleva cada una. Se actualiza sola cuando otra persona vota.
- **Ordenar y filtrar:** por precio, de menor a mayor o al revés, o por las más votadas, y con un precio máximo.
- **Quitar casas:** con un PIN de administrador se retiran las que ya no están libres o no convencen, y se pueden recuperar.

## Cómo está hecha

- Una sola página (`index.html`) con HTML, CSS y JavaScript, sin librerías de interfaz. Publicada gratis en GitHub Pages.
- Los votos se guardan en **Supabase** y llegan en tiempo real a todos los móviles.
- **Seguridad sin cuentas:** la base de datos solo deja leer y guardar votos. La lista de casas quitadas solo la cambia quien sabe el PIN. El PIN se comprueba dentro de la base de datos y nadie puede leerlo desde la web. Todo está en [`supabase.sql`](supabase.sql).

## Montar una igual

1. Crea un proyecto gratis en supabase.com.
2. En el editor SQL pega [`supabase.sql`](supabase.sql), cambia `CAMBIA-ESTE-PIN` por tu PIN y ejecútalo.
3. En `index.html`, pon la URL y la clave pública (`anon`) de tu proyecto de Supabase.
4. Cambia `casas-2027.json` por tus casas y publica la carpeta en GitHub Pages.
