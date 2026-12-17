# Huoxia-ES — assets

Retratos, caras y GIFs (animaciones de respiración y expresiones) que usan los layouts **huoxia** y **huoxia-rose** de **Herdr** (`herdr-app`): `herdr-app/assets/huoxia/` (`girls/`, `boys/`, `faces/`).

Van junto con [HexaRevenant/huoxia-es](https://github.com/HexaRevenant/huoxia-es), que trae el código (layouts, temas, fondos, mods `huoxia-*` y `huoxia-rose-*`, voz), la traducción y el instalador.

## Instalación

Clona los dos repos, uno al lado del otro, y copia los assets encima de `huoxia-es`:

```sh
git clone https://github.com/HexaRevenant/huoxia-es
git clone https://github.com/HexaRevenant/huoxia-es-assets
cp -R huoxia-es-assets/herdr-app/. huoxia-es/herdr-app/
cd huoxia-es && sh install.sh
```

O directo sobre la app, después de instalar la capa de `huoxia-es`:

```sh
cp -R herdr-app/. ~/.config/herdr-app/
```

Luego, en Herdr:

```sh
herdr-app do layout.switch --name huoxia        # original en español
herdr-app do layout.switch --name huoxia-rose   # variante rosa (+18)
herdr-app status                                 # sin errores del layout
```

## Aviso

El arte de `huoxia-rose` es generado localmente (Animagine XL, RealVisXL, vídeo Wan 2.2) y es **contenido sugerente / +18**. Trabajo fan, no oficial, no comercial: no vender ni usar comercialmente este material.

## Créditos

- 《活俠傳》 (*Legend of Mortal*) © 原始鳥熊 / Obb Studio; arte de personajes tomado de LoM-wiki (derechos de sus autores).
- Layout y mods originales: [KaivinC/herdr-huoxia](https://github.com/KaivinC/herdr-huoxia) (MIT).
- Traducción al español, variante `huoxia-rose` y animaciones: Ignacio Salas.
