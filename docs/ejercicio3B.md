# Ejercicio 3B: sitio de tema libre en AWS Amplify sin Git

## 1. Preparar el sitio

### 1.1. Configuración específica para Amplify

El sitio del 3A es una cafetería ficticia (Café del Muelle) hecha con el tema Serif de Jekyll y publicada en Netlify (`https://actividad21-3a-hector.netlify.app`). En Amplify el sitio estaría en la raíz del dominio, así que `baseurl` tiene que ser vacío. Mi `_config.yml` ya tiene `baseurl: ''`, pero la `url` apunta a Netlify.

Para no perder la configuración de Netlify, no modifiqué `_config.yml`. Creé un archivo aparte que pisa solo esas claves:

```bash
cd ~/actividad21-3A
cat > _config.aws.yml << 'EOF'
# Configuración para AWS Amplify: el sitio está en la raíz del dominio
baseurl: ""
url: ""
EOF
```

La `url` la completaría cuando Amplify me diera el dominio.

### 1.2. Construir el sitio

Cuando se pasan varios archivos de configuración, el último pisa a los anteriores:

```bash
rm -rf _site
bundle exec jekyll build --config _config.yml,_config.aws.yml
ls _site/index.html _site/404.html
```

### 1.3. Comprimir `_site` en un ZIP

Amplify no compila nada en este modo, publica lo que se sube. Por eso el ZIP debe contener el contenido de `_site`, con `index.html` en la raíz del archivo y no dentro de una carpeta. Creé el ZIP fuera del repositorio, para que no acabara en Git ni dentro de `_site`:

```bash
cd _site
zip -r ~/sitio.zip .
cd ..
unzip -l ~/sitio.zip | head -8
```

El punto final de `zip -r ~/sitio.zip .` es lo que hace que se comprima el contenido y no la carpeta. En el listado, `index.html` aparece sin ninguna carpeta delante.

## 2. Crear la aplicación en Amplify

Al intentar crear la aplicación en la consola de AWS no pude porque mi cuenta del laboratorio no tiene permisos para usar AWS Amplify. El mismo bloqueo que en el ejercicio 2B.

### 2.1. Pasos que no pude realizar

Quedaron pendientes, por depender de Amplify:

1. Crear la aplicación con la opción "Implementar sin Git", con el nombre de rama (entorno) `staging`.
2. Arrastrar `sitio.zip`, guardar e implementar, y abrir `https://staging.XXXX.amplifyapp.com`.
3. Cambiar algo, regenerar el ZIP y subirlo con "Implementar actualizaciones" en la misma rama.

El sitio ya está preparado: si se habilita el acceso, solo habría que seguir esos pasos con el `sitio.zip` y poner la URL de Amplify en `_config.aws.yml`.

## 3. Incidencias encontradas

**Versión de Ruby distinta en Netlify.** Al desplegar este mismo sitio en el 3A, el build de Netlify falló `cannot load such file -- bigdecimal`. Netlify usa Ruby 3.4 y `bigdecimal` ya no viene incluida y la gema `liquid` de Jekyll la necesita. En mi máquina, con Ruby 3.3, sí estaba. Lo arreglé añadiéndola al `Gemfile`:

```bash
bundle add bigdecimal
```

El ZIP se genera en mi máquina, pero cualquier compilación en otra plataforma tiene que tener esa gema.

**Archivo `netlify.toml` del tema.** El tema traía un `netlify.toml` con la orden `jekyll build`, que mandaba sobre la configuración que yo escribía en la web de Netlify. Lo modifiqué para que usara `bundle exec jekyll build`.

## 4. Conclusiones

- En el modo "sin Git", Amplify solo publica archivos ya compilados, así que toda la compilación debe hacerse antes, en local.
- Un archivo de configuración aparte (`_config.aws.yml`) me permite publicar el mismo repositorio en varios sitios con distinta `url`, sin romper ninguno.
- El ZIP debe tener `index.html` en la raíz del archivo, lo que se consigue comprimiendo el contenido de `_site` y no la carpeta.
- Aunque no pude completar el despliegue, la compilación local y el ZIP demuestran que el sitio está listo para subirse.
