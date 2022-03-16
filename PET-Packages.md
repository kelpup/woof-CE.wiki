[Here's an explanation](https://wikka.puppylinux.com/PETs?redirect=no) of what pet packages are.

Woof-CE's different distros are set up as a tree:
```
woof-CE
    - woof-distro
        - arm
        - x86
        - x86_64
            - debian
            - slackware
            - ubuntu
                - bionic64
                - focal64
                    - Packages-puppy-fossa64-official
                    - Other files that layout the details of the focal64 distro 
                - trusty64
                - xenial64
            - Packages-puppy-tahr64-official
        - Packages-puppy-noarch-official
``` 
Each of these Packages-puppy files contain a list of pet packages to be downloaded for each distro in that folder or in subfolders. For example, FrugalPup-36 is added to focal64 with the line `frugalpup-36|frugalpup|36||Setup|3280K||frugalpup-36.pet||FrugalPup - flexible frugal installer||||` in the file `woof-CE/woof-distro/Packages-puppy-noarch-official`.
