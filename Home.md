This is going to eventually be filled with a guide and explanation for conventions for branch naming etc...


# gitcode-main branch
The intention of this branch is to stay up to date with the `main` branches of the components from gitcode (compiler, runtime,...). The submodules on the HEAD of this branch should be referencing recent compatible tags from each component `main` branch from gitcode (and 'third_party' dependencies).
There is a cronjob that keeps this up to date in early morning, and lunch time, on every weekday. At the same time, the `main` branches of the forks of the components in this github org are updated from the `main` branches of the corresponding gitcode repos.
