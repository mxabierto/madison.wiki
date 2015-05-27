[Tepatitlán](https://github.com/mxabierto/tepatitlan) es un importador de CSV a una instancia de Madison.

En la carpeta `datos/` están CSVs de la base de COFEMER, con más de 1,500 Propuestas de Mejora Regulatoria (PMR), de trámites (propuestos por dependencias, y propuestos por COFEMER) y de regulaciones.

Para instalar:

```
✗ bundle install
```

Para configurar:

```
✗ cp config/env.example.yml config/env.yml
```

Para insertar en la base de datos:

```
✗ bundle exec ruby run.rb -i
```

Para remover los PMR de COFEMER:

```
✗ bundle exec ruby run.rb -d
```

