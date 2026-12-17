# Ejercicio 2B: blog Lagrange con AWS Amplify y GitHub (CI/CD)

## 1. Preparar el repositorio

### 1.1. Configuración específica para Amplify

En GitHub Pages el sitio del 2A está en `https://hectormoran11.github.io/actividad21-2A/`, así que mi `_config.yml` tiene `baseurl: "/actividad21-2A"`. En Amplify el sitio está en la raíz del dominio, así que `baseurl` tiene que ser vacío.

El enunciado indica cambiarlo directamente en `_config.yml`, pero así habría roto el sitio de GitHub Pages al volver a compilarlo. Para no perder esa configuración, no modifiqué `_config.yml`. Creé un archivo aparte que pisa solo esas claves:

```bash
cd ~/actividad21-2A
cat > _config.aws.yml << 'EOF'
# Configuración para AWS Amplify: el sitio está en la raíz del dominio
baseurl: ""
url: ""
EOF
```

La `url` la completaría cuando Amplify me diera el dominio.

### 1.2. Excluir `vendor/` de la compilación

Amplify instala las gemas en `vendor/bundle`, y Jekyll no debe procesar esa carpeta como contenido del sitio. La añadí a la lista `exclude` de `_config.yml`:

```yaml
exclude:
  - docs
  - vendor
  - Gemfile
  - Gemfile.lock
```

### 1.3. Crear `amplify.yml`

Creé `amplify.yml` en la raíz del repositorio con el contenido del enunciado y una única diferencia: la orden de compilación usa los dos archivos de configuración, para que se aplique `baseurl: ""`.

```yaml
version: 1
frontend:
  phases:
    preBuild:
      commands:
        - ruby -v
        - gem install bundler
        - bundle config set path 'vendor/bundle'
        - bundle install
    build:
      commands:
        - JEKYLL_ENV=production bundle exec jekyll build --config _config.yml,_config.aws.yml
  artifacts:
    baseDirectory: _site
    files:
      - '**/*'
  cache:
    paths:
      - 'vendor/**/*'
```

### 1.4. Comprobar la compilación en local

Como no pude probarlo en Amplify, simulé su compilación en mi máquina. Usé una carpeta temporal para no tocar `docs/`:

```bash
JEKYLL_ENV=production bundle exec jekyll build --config _config.yml,_config.aws.yml -d /tmp/prueba-aws
grep -oE '(href|src)="[^"]*"' /tmp/prueba-aws/index.html | head -4
```

La salida fue:

```
href="/assets/css/main.css"
href="/assets/css/syntax.css"
href="/feed.xml"
href="/rss-feed.xml"
```

Las rutas no llevan el prefijo `/actividad21-2A`, que es lo que necesita un sitio alojado en la raíz del dominio. Esto me confirmó que `_config.aws.yml` funciona.

### 1.5. Subir los cambios

```bash
git add -A
git commit -m "Preparar el repositorio para AWS Amplify"
git push
```

Esto no afecta a GitHub Pages, que sigue en la carpeta `docs/`.

## 2. Crear la aplicación en Amplify

Al intentar crear la aplicación en la consola de AWS, no pude continuar ya que no teniamos permisos de aws

### 2.1. Pasos que no pude hacer

Quedaron pendientes, por depender de Amplify:

1. Crear la app conectando GitHub y la rama `main`.
2. Comprobar que Amplify leía mi `amplify.yml` y que el directorio de salida era `_site`.
3. Seguir las fases Provision, Build y Deploy en el log.
4. Abrir `https://main.XXXX.amplifyapp.com`, actualizar la `url` de `_config.aws.yml`, hacer `push` y verificar que el despliegue se lanzaba solo.

El repositorio ya está preparado: si se habilita el acceso, solo habría que seguir esos pasos y poner la URL de Amplify en `_config.aws.yml`.

## 3. Incidencias encontradas

**Rutas del tema dependientes de GitHub Pages.** Al arrancar el sitio en local, la página salía sin estilos y la terminal mostraba `ERROR '/assets/css/main.css' not found`. El tema Lagrange construía las rutas con `{{ site.github.url }}`, una variable que solo existe si está instalada la gema `github-pages`. Mi `Gemfile` no la incluye, así que salía vacía y las rutas quedaban sin el prefijo `/actividad21-2A`. La sustituí por `{{ site.baseurl }}` en las plantillas, el contenido y el feed:

```bash
grep -rl "site.github.url" _layouts _includes | xargs sed -i 's/{{ site\.github\.url }}/{{ site.baseurl }}/g'
```

Gracias a ello, el mismo código funciona en GitHub Pages (con `baseurl: "/actividad21-2A"`) y funcionaría en Amplify (con `baseurl: ""`).

## 4. Conclusiones

- Con Amplify, el repositorio debe incluir un `amplify.yml` que indique cómo compilar y qué carpeta publicar.
- Un archivo de configuración aparte (`_config.aws.yml`) me permite publicar el mismo repositorio en dos sitios con distinto `baseurl`, sin romper ninguno.
- Aprendí que un tema escrito para GitHub Pages puede depender de variables que solo ese entorno define, y que conviene sustituirlas por `site.baseurl` para que el sitio sea portable.
- Aunque no pude completar el despliegue, la compilación local con `_config.aws.yml` demuestra que la configuración es correcta.
