# Rodaje en Equipo — páginas de retorno de Stripe

Sitio estático para las páginas de retorno del Stripe Checkout en modo de prueba.

## Archivos
- `index.html`: página principal informativa.
- `success.html`: página de retorno tras completar Checkout.
- `cancel.html`: página de retorno tras cancelar Checkout.

Estas páginas no procesan ni verifican pagos. La confirmación real del plan debe proceder del webhook de Stripe en Supabase. Tras volver a la aplicación, comprueba que el webhook haya sincronizado la suscripción.

## Publicación en GitHub Pages
1. En GitHub, abre **Settings → Pages**.
2. En **Build and deployment**, elige **Deploy from a branch**.
3. Selecciona la rama `main` y la carpeta `/(root)`, y guarda.
4. Cuando el sitio se publique, añade `pagos.jcarminio.com` en **Custom domain** y guarda.
5. Después configura en IONOS el registro CNAME siguiendo el destino indicado por GitHub. No modifiques los registros MX, SPF, DKIM ni DMARC del correo.

## URLs de retorno para Supabase Edge Functions
- Success: `https://pagos.jcarminio.com/success.html`
- Cancel: `https://pagos.jcarminio.com/cancel.html`

Configura esas URLs en `STRIPE_SUCCESS_URL` y `STRIPE_CANCEL_URL` cuando el dominio ya sirva el sitio con HTTPS.
