You can follow this file as an example https://gist.github.com/kporras07/16563a679e4df91b2f0bc2bf9930d2f3

Some notes:

* /admin/config/development/performance config should totally be set as production settings
* Overrides to /admin/config/development/performance should be handled using config split or settings.local.php
* services.development.yml should be invoked if necessary from settings.local.php
