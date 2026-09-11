The very first requirement you will need to do is have the original source files for the gateway api as some of the applications rely on folder linking back to the source directory in the workflow. You will need a parent folder to contain everything. Something like ARK CLOUD DEDICATED STORAGE API - No OverFlow

## Directory Structure
```
ARK CLOUD DEDICATED STORAGE API - No OverFlow
├── ark-cloud-storage-no-overflow
├── clouddbGO
├── clouddbGoLauncher
├── clouddbRemapPlayer
└── clouddbSEA
```

clouddbGO and clouddbSEA have their /prisma, /scripts, and /src files all symlinked back to the parent source file folders in ark-cloud-storage-no-overflow. clouddbGoLauncher and clouddbRemapPlayer are their own separate thing and have no symlinking in them. 

You will find the build instructions and source files in their respective repositories below

[Staging Repo for the GoLauncher](https://github.com/bushome/clouddbGO)

[Standalone SQLite GoLauncher - clouddbGoLauncher](https://github.com/bushome/clouddbGoLauncher)

[Standalone MySQL/MariaDB ExE - clouddbSEA ](https://github.com/bushome/clouddbSEA)

[Cloud DB Remap Player Tool - clouddbRemapPlayer](https://github.com/bushome/clouddbRemapPlayer)









