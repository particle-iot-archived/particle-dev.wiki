# Particle Desktop IDE AKA Dev

## Packages and provided features/services

### [`particle-dev`](https://github.com/spark/particle-dev)

Main package currently containing most of the logic. In the future will be refactored into multiple smaller packages to separate concerns.

#### Provides

* `openPane`
* `isProject`
* `getProjectDir`

### [`particle-dev-profiles`](https://github.com/spark/particle-dev-profiles)

Authentication and config package. Allows sharing configs with the CLI.
Provided methods are described in [API docs](http://spark.github.io/particle-dev-profiles/).

### [`particle-dev-cloud-variables`](https://github.com/spark/particle-dev-cloud-variables)

### [`particle-dev-cloud-functions`](https://github.com/spark/particle-dev-cloud-functions)