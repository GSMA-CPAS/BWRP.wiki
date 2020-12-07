## Persistent Volume usage in Atomic Setup.

Current deployment is using a single PV for all containers deployed.
Going further to production and using cloud kubernetes services we will go to using multiple PVs.

Diagram is explaining current containers access to different directories in PV, and possible future separation to multiple PVs usage.


![pods-PV-access](https://user-images.githubusercontent.com/48250340/101345331-8fdc7280-388f-11eb-990c-13068f95eefd.jpg)
