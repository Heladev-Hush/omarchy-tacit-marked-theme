# Tacit Marked

Copia de respaldo del tema **Tacit Marked** para [Omarchy](https://omarchy.org/): paleta oscura dorada sobre negro (`colors.toml`) y sus fondos de pantalla en `backgrounds/`.

## Restaurar

```bash
omarchy theme install https://github.com/Heladev-Hush/tacit-marked.git
```

Esto clona el repo en `~/.config/omarchy/themes/tacit-marked` (reemplazando la carpeta si ya existe) y aplica el tema.

Para restaurar solo los archivos sin reemplazar el directorio:

```bash
mkdir -p ~/.config/omarchy/themes/tacit-marked
curl -L https://github.com/Heladev-Hush/tacit-marked/archive/refs/heads/main.tar.gz \
  | tar -xz --strip-components=1 -C ~/.config/omarchy/themes/tacit-marked
```
