# Ejercicio 1B: blog Jekyll en un bucket de Amazon S3

## 1. Preparar el sitio

### 1.1. Configuración específica para S3

En GitHub Pages el sitio está en `https://usuario.github.io/repo/`, así que `baseurl` es `/actividad21-1A`. En S3 el sitio está en la raíz, así que `baseurl` tiene que ser vacío.

Para no perder la configuración de GitHub Pages, no modifiqué `_config.yml`. Creé una copia con las claves cambiadas:

```bash
cd ~/actividad21-1A
cp _config.yml _config.s3.yml
nano _config.s3.yml
```

En `_config.s3.yml` dejé estas dos claves:

```yaml
baseurl: ""
url: "http://iaw-actividad21-1b-hectormoran.s3-website-us-east-1.amazonaws.com"
```

### 1.2. Construir el sitio

Cuando se pasan varios archivos de configuración, el último pisa a los anteriores, así que construí el sitio con ambos:

```bash
rm -rf _site
bundle exec jekyll build --config _config.yml,_config.s3.yml
```

Después comprobé que existían `_site/index.html` y `_site/404.html`, y que la hoja de estilos se enlazaba como `/assets/main.css`, sin el prefijo `/actividad21-1A`.

## 2. Crear y configurar el bucket (consola web)

### 2.1. Crear el bucket

Entré en la consola de AWS → **S3** → **Crear bucket**.
Elegí la región **us-east-1** y el tipo **Uso general**.
Puse el nombre `iaw-actividad21-1b-hectormoran`.

### 2.2. Desactivar el bloqueo de acceso público

En **Permisos - Bloquear acceso público:**
Desmarqué **Bloquear *todo* el acceso público**,
guardé los cambios y confirmé el aviso.

Sin este paso, S3 rechaza cualquier política que conceda lectura pública.

### 2.3. Activar el alojamiento de sitios web estáticos

En **Propiedades - Alojamiento de sitios web estáticos** configuré:

| Campo | Valor |
|-------|-------|
| Alojamiento de sitios web estáticos | Habilitar |
| Tipo de alojamiento | Alojar un sitio web estático |
| Documento de índice | `index.html` |
| Documento de error | `404.html` |

Al guardar apareció el punto de enlace del sitio web:

```
http://iaw-actividad21-1b-hectormoran.s3-website-us-east-1.amazonaws.com
```

### 2.4. Política del bucket

En **Permisos - Política de bucket** pegué esta política:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "LecturaPublica",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::iaw-actividad21-1b-hectormoran/*"
  }]
}
```

Cada línea hace lo siguiente:

- `Effect: Allow`: permite la acción.
- `Principal: "*"`: se aplica a cualquier usuario, incluso anónimo.
- `Action: s3:GetObject`: solo permite leer (descargar) objetos. No permite listar, escribir ni borrar.
- `Resource: ...bucket/*`: se aplica a todos los objetos del bucket. El `/*` es imprescindible, sin él la política no afecta a los archivos.

## 3. Primera subida: AWS CLI

El bucket recién creado estaba vacío. Al abrir la URL del sitio, S3 devolvió `404 Not Found` con `NoSuchKey` para `index.html`. Esto me confirmó que el alojamiento web, el acceso público y la política estaban bien, y que solo faltaban los archivos.

Subí el **contenido** de `_site` a la raíz del bucket:

```bash
cd ~/actividad21-1A
aws s3 sync _site/ s3://iaw-actividad21-1b-hectormoran --delete
aws s3 ls s3://iaw-actividad21-1b-hectormoran/
```

La opción `--delete` elimina del bucket lo que ya no existe en `_site`, asi que el bucket queda igual que mi carpeta.

### 3.1. Incidencias encontradas

**Reloj de la máquina virtual.** `aws sts get-caller-identity` me devolvió `SignatureDoesNotMatch ... Signature not yet current`. La VM de VMware iba 2 horas adelantada comparada a AWS, y AWS rechaza las peticiones con más de 15 minutos de diferencia. La sincronización automática con chrony no funcionó, porque los servidores no eran alcanzables desde mi red, así que fijé la hora UTC a mano:

```bash
sudo systemctl stop chrony
sudo timedatectl set-ntp false
sudo date -u -s "2026-12-11 10:38:00"
```

**Credenciales caducadas.** Con el reloj corregido, el error cambió a `InvalidClientTokenId`. Renové las credenciales desde AWS Details y las volví a pegar en `~/.aws/credentials`.

## 4. Segunda subida: cambio y sincronización

Hice un cambio visible en un post, recompilé y sincronicé:

- **Archivo modificado:** `_posts/2026-11-20-cronica-victoria-infantil.md`

```bash
rm -rf _site
bundle exec jekyll build --config _config.yml,_config.s3.yml
aws s3 sync _site/ s3://iaw-actividad21-1b-hectormoran --delete
```

`sync` compara los archivos y solo sube los que han cambiado, por lo que en la salida aparecieron únicamente las líneas `upload:` de los archivos modificados. Tras recargar con `Ctrl + F5`, vi el cambio en el sitio.

## 5. Conclusiones

- Con S3 tuve que configurar a mano lo que otras plataformas hacen solas: acceso público, política, y documentos de índice y de error.
- Aprendí que el endpoint web de S3 solo admite **HTTP**, no HTTPS.
- Comprobé que `baseurl` debe ser `""` cuando el sitio está en la raíz del dominio; con el valor de GitHub Pages, las hojas de estilo y las imágenes no cargarían.
- `aws s3 sync --delete` me resultó el método más cómodo para actualizar el sitio tras cada cambio.
- En el Learner Lab las credenciales caducan y la hora de mi máquina tiene que ser correcta para que AWS acepte las peticiones.
