# Soldmec Stock Alegra – Mercado Libre

Herramienta interna de **Soldmec Motos SAS** (Bogotá, Colombia) para conectar nuestro inventario de **Alegra** con nuestra cuenta de vendedor en **Mercado Libre Colombia**.

Es de uso interno: solo opera sobre la cuenta de Soldmec Motos y no recoge datos de otros usuarios.

## Qué hace

1. **Sincroniza el stock**
   - Cruza cada publicación de Mercado Libre, por SKU, con la referencia del producto en Alegra.
   - Ajusta la cantidad publicada al stock real, guardando una reserva para el mostrador.
   - Así evitamos ventas sin existencias y las cancelaciones que causan.
2. **Pone el SKU** a las publicaciones que no lo tienen (atributo `SELLER_SKU`), para que el cruce sea exacto.
3. **Publica productos nuevos**
   - Toma los productos del inventario de Alegra que tienen stock y todavía no están en Mercado Libre.
   - Calcula su precio a partir del precio de venta del local, más la comisión y el envío.
   - Crea la publicación.
4. **Genera un reporte** en Excel con estos datos:
   - Reputación de la cuenta.
   - Órdenes canceladas y su motivo.
   - Reclamos.
   - Diferencias de stock entre Mercado Libre y Alegra.

## Cómo funciona

```
Alegra (inventario) ──► Soldmec Stock Alegra ──► Mercado Libre (publicaciones)
                                │
                                └──► Reporte Excel (stock, cancelaciones, reclamos)
```

- Se autentica con Mercado Libre por OAuth 2.0 (authorization code + refresh token).
- APIs de Mercado Libre usadas: `/users/me`, `/users/{id}/items/search`, `/items`, `/orders/search`, `/post-purchase/v1/claims/search`.
- Ningún cambio se aplica sin confirmación. El programa muestra la lista de cambios y pide escribir **SI** antes de modificar o crear publicaciones.

## Comandos

```bash
python ml_soldmec.py auth          # autoriza la cuenta de Soldmec (una vez)
python ml_soldmec.py reporte       # solo lee y genera el reporte; no cambia nada
python ml_soldmec.py aplicar       # ajusta el stock según el reporte (pide confirmación)
python ml_soldmec.py aplicar-sku   # escribe el SKU en publicaciones sin SKU (pide confirmación)
```

## Seguridad

- Las credenciales (Client ID, Client Secret, tokens y token de Alegra) se guardan solo en un archivo `.env` local y en `ml_tokens.json`.
- Ninguno de esos archivos se publica en este repositorio.
- No se guardan datos personales de compradores.

## Contacto

Soldmec Motos SAS · Calle 68A Sur, Bogotá, Colombia
Desarrollo: Kevin Rojas ([@StevenK20](https://github.com/StevenK20))
