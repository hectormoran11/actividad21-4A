# Ejercicio 4B: documentación MkDocs en S3, servida por AWS Amplify y por CloudFront

## 1. Compilar la documentación

La documentación del ejercicio 4A está en el nodo-1, en `~/actividad21-4A`. La compilé allí, con el entorno virtual de Python activado:

```bash
cd ~/actividad21-4A
mkdocs build --clean
ls site/index.html site/404.html
```

El resultado queda en la carpeta `site/`. El enunciado dice que hay que dejar `site_url` vacío de momento. En mi `mkdocs.yml` no está definido, así que no me hizo falta tocar nada.

Mi AWS CLI está configurado en mi máquina virtual y no en el nodo-1, así que traje la carpeta compilada a la VM con `scp`:

```bash
rm -rf ~/site-4b
scp -i ~/claves/labsuser.pem -r admin@IP_NODO1:~/actividad21-4A/site ~/site-4b
```

La dejé en `~/site-4b`, fuera de cualquier repositorio.

## 2. Crear el bucket público

### 2.1. Crear y configurar el bucket

Le puse el nombre `iaw-actividad21-4b-hectormoran` y desmarqué **Bloquear todo el acceso público**.

En **Propiedades - Alojamiento de sitios web estáticos** lo habilité con documento de índice `index.html` y documento de error `404.html`. El punto de enlace del sitio es:

```
http://iaw-actividad21-4b-hectormoran.s3-website-us-east-1.amazonaws.com
```

### 2.2. Política de lectura pública

En **Política de bucket** pegué esta política:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "LecturaPublica",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::iaw-actividad21-4b-hectormoran/*"
  }]
}
```

Permite a cualquier usuario leer los objetos del bucket.

### 2.3. Subir la documentación

```bash
aws s3 sync ~/site-4b/ s3://iaw-actividad21-4b-hectormoran --delete
aws s3 ls s3://iaw-actividad21-4b-hectormoran/
```

`--delete` elimina del bucket lo que ya no existe en la carpeta local. El listado me devolvió `index.html` y `404.html` en la raíz del bucket, y las carpetas `assets/`, `search/` y una por cada ejercicio, sin ninguna carpeta intermedia lo cual es importante porque Amplify y CloudFront esperan los archivos en la raíz.

### 2.4. Comprobar el sitio

Abrí el punto de enlace del sitio web y comprobé lo siguiente:

| Prueba | URL | Resultado |
|--------|-----|-----------|
| Portada | `/` | [se ve con el diseño Material y la tabla de ejercicios] |
| Páginas del menú | `/ejercicio1B/`, `/ejercicio2B/`... |
| URL inexistente | `/nada` | [se ve el 404 de MkDocs, no el XML de S3] |

## 3. Parte A: el bucket alimenta a Amplify

Al intentar crear la aplicación en la consola de AWS , no pude continuar porque mi cuenta del laboratorio no tiene permisos para usar AWS Amplify. Es el mismo bloqueo de los anteriores ejercicios.

### 3.1. Pasos que no pude realizar

1. Crear la aplicación eligiendo el bucket `iaw-actividad21-4b-hectormoran` (sin prefijo) y la rama `main`.
2. Abrir `https://main.XXXX.amplifyapp.com`.
3. Volver a la política del bucket, copiar la política completa con la regla que Amplify habría añadido, y explicar qué hace cada regla.

Este último punto no se puede documentar sin haber visto la política que genera Amplify. La única política que puedo explicar es la de lectura pública de la sección 2.2.

## 4. Parte B: CloudFront delante del bucket

En la consola de AWS en CloudFront, avancé por el asistente con esta configuración:

| Ajuste | Valor |
|--------|-------|
| Plan | Free |
| Origen | `iaw-actividad21-4b-hectormoran.s3-website-us-east-1.amazonaws.com` |
| Protocolo del origen | **HTTP only** |
| Política de protocolo del visor | **Redirect HTTP to HTTPS** |
| Métodos HTTP permitidos | GET, HEAD |

Escribí el endpoint de sitio web del bucket y no elegí el bucket que sugiere el desplegable, porque el endpoint normal de S3 no sirve el `index.html` de las carpetas. El protocolo del origen es solo HTTP, porque el endpoint web de S3 no admite HTTPS.

El asistente no permite desactivar WAF, sus protecciones están incluidas en el plan. Solo ofrece el modo monitor, que cuenta las peticiones que bloquearía sin bloquear ninguna, y lo dejé marcado.

Al pulsar **Crear distribución**, no pude completarla porque mi cuenta del Learner Lab limita los servicios disponibles.

### 4.1. Pasos que no pude realizar

1. Esperar a que el estado pasara a **Implementada**.
2. Abrir `https://dXXXXXXXX.cloudfront.net`.

## 5. Actualizar en los dos sitios

Este apartado pide editar una página, recompilar, sincronizar con `aws s3 sync` y comprobar qué se ve en cada URL. No pude hacer la comparación, porque no pude crear ni la aplicación de Amplify ni la distribución de CloudFront.

Pero sí puedo explicar que es lo que habría ocurrido:

- En la URL del **endpoint de S3**, el cambio se vería al recargar, porque S3 sirve siempre el último archivo subido.
- En la URL de **CloudFront**, el cambio podría tardar en verse, porque CloudFront guarda copias de los archivos en su caché y no las renueva hasta que caducan o se invalidan.


## 6. Incidencias encontradas

**Reloj de la máquina virtual.** `aws` me devolvió `SignatureDoesNotMatch` y `RequestTimeTooSkewed`, porque otra vez la VM de VMware iba 2 horas adelantada respecto a AWS. Lo volví a corregir poniendo la hora UTC a mano.

```bash
sudo timedatectl set-ntp false
sudo date -u -s "2026-12-18 09:40:00"
```

Este error me salió en varios días distintos, porque la hora se vuelve a desfasar cada vez que reiniciaba la VM.
