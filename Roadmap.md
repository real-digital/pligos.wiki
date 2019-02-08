## Schema based Value Compilation
 - schema language documentation with examples
 - command `pligos compile` which allows compiling `values.yaml` files based on the schema language
 - generate helm chart metadata: chart dependencies, config, secrets, command scripts
   - helm charts usually not only take input from {requiremnts.yaml,values.yaml} but instead also from config files, as well as secrets. Those files should be defined inside of a pligos project and copied over to the helm chart

## Deployment
 - deploy a pligos configuration to kubernetes
   - this will make `helm upgrade` or `helm install` obsolete.
 - flavor versioning
   - this would allow operators to choose, on their own time, when they want to update to a newer flavor version
 - add 'friend' / dependency management
   - other than helm, pligos will be able to differentiate between local and global dependencies. A local dependency instance is consumed by a single service instance (for instance a MySQL database), while a global dependency is potentially used by all services (for instance identity provider)
    - the plan is to write the dependency structure to the file system using helm charts and deploy from the root chart
    - also, as there is a plan to expose dependency configuration from each pligos instance, this configuration will be injected as part of the values.yaml, for configmaps to consume
 - secret management, with the file-based secret provider
    - secret management mainly means non-development keys, that are however still required for development environment (docker repository, certificates, ...)
    - the idea is to use a secret provider (which initially will be a directory) in order to push the secrets to all generated helm charts, such that each helm chart independently has all secrets necessary 
    - further down the line any database could function as a secret provider, vault being the favorable choice

## configuration
 - allow mounting configuration to the local file system
   - configuration files are often templated based on the helm environment (values.yaml). This makes the config files hard to access locally. A fuse file system, which allows mounting the rendered config files to the file system helps overcome this obstacle

## secret management
 - vault based secret management
