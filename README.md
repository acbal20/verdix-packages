# Repositorio de paquetes VERDIX

Sitio listo para GitHub Pages. Contenido:

- `apt/` · paquetes `.deb` para Ubuntu/Debian y su índice APT.
- `termux/` · paquetes `.deb` adaptados a Termux (prefijo `$PREFIX`,
  dependencia `python`) y su índice APT.

Instalación completa: `INSTALACION.md` del proyecto.

NO editar a mano: se regenera con

```bash
python3 empaquetado/construir.py --formato todos --repositorio
```

Cada corrida reconstruye el pool desde los `.deb` reales y regenera los
índices: no se conservan entradas obsoletas (causa histórica de errores
`apt install vdx` → `vdx:amd64`).
