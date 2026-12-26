# Tacit Marked

> Un tema oscuro para [Omarchy](https://omarchy.org/): **dorado envejecido sobre carbón y negro puro**, con un splash de arranque en negro absoluto y logo dorado.

![Vista previa de Tacit Marked en Omarchy](preview.png)

*Captura real del escritorio con Tacit Marked aplicado: `fastfetch` en la terminal, barra flotante, dock y fondo `1-tacit-marked.jpg`.*

## Paleta

`mode = "dark"` · acento `#d4a84a` · texto `#e6dcc6` · fondo `#0f0f0d`

![Paleta completa de Tacit Marked](palette.png)

| Rol | Hex | Uso |
| --- | --- | --- |
| `accent` | `#d4a84a` | Acentos, selección activa y elementos destacados |
| `foreground` | `#e6dcc6` | Texto principal (crema cálido) |
| `background` | `#0f0f0d` | Fondo de ventanas y terminal |
| `dark_background` | `#0a0a08` | Barras y superficies secundarias |
| `lighter_background` | `#1a1916` | Superficies elevadas |
| `selection` | `#2a2418` | Selección de texto |
| `muted` | `#3a3428` | Bordes y elementos discretos |
| `splash_background` | `#000000` | Negro absoluto en login/boot |

Los 29 colores completos (incluyendo la familia `bright_*` y los del splash) están en [`colors.toml`](colors.toml).

## Fondos de pantalla

Tres fondos incluidos en `backgrounds/`, generados con IA por el autor y listos para cycling con `omarchy theme bg next`:

| [`1-tacit-marked.jpg`](backgrounds/1-tacit-marked.jpg) | [`2-vqzdd8.jpg`](backgrounds/2-vqzdd8.jpg) | [`3-nmogly.jpg`](backgrounds/3-nmogly.jpg) |
| :---: | :---: | :---: |
| <img src="backgrounds/1-tacit-marked.jpg" width="280" alt="Fondo 1"> | <img src="backgrounds/2-vqzdd8.jpg" width="280" alt="Fondo 2"> | <img src="backgrounds/3-nmogly.jpg" width="280" alt="Fondo 3"> |

## Instalar

```bash
omarchy theme install https://github.com/Heladev-Hush/omarchy-tacit-marked-theme.git
```

Esto clona el repo en `~/.config/omarchy/themes/tacit-marked` (reemplazando esa carpeta si ya existe) y aplica el tema.

### Restaurar sin borrar el directorio actual

```bash
mkdir -p ~/.config/omarchy/themes/tacit-marked
curl -L https://github.com/Heladev-Hush/omarchy-tacit-marked-theme/archive/refs/heads/main.tar.gz \
  | tar -xz --strip-components=1 -C ~/.config/omarchy/themes/tacit-marked
omarchy theme set tacit-marked
```

## Personalizar

- Edita [`colors.toml`](colors.toml) y vuelve a aplicar con `omarchy theme set tacit-marked`; Omarchy regenera los archivos de cada app a partir de la paleta.
- Añade más fondos en `~/.config/omarchy/backgrounds/tacit-marked/` (no se mezclan con los del repo, se suman).

## Estructura

```text
.
├── README.md              # Presentación e instrucciones
├── LICENSE                # Licencia MIT
├── colors.toml            # Paleta completa (base, bright_*, splash_*)
├── backgrounds/           # 3 fondos de pantalla generados con IA
├── preview.png            # Vista previa del tema
└── palette.png            # Gráfico de la paleta
```

## Licencia

[MIT](LICENSE) — incluye la paleta, los fondos y las imágenes de vista previa.
Omarchy instala este repo como `tacit-marked` automáticamente (el prefijo `omarchy-` y el sufijo `-theme` se eliminan al clonarlo).
