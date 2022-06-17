All configurations must be placed in file hosts.yml at .github folder, this configuration hardcoded and non chancheble at now

In example below showed default configuration variables, for default usage you can not add this, simple example will be placed at bottom of documentation

hosts.yml
```yaml
import: recipe/common.php

config:
  bin/composer: /usr/local/bin/composer2 
  bin/php: /usr/local/bin/php74 
  artifact_path: artifacts
  artifact_file: artifact.tar.gz
  slack_channel: #some_channel
  keep_releases: 5
  keep_db_backups: 1
  magerun_params: --skip-root-check --root-dir={{release_path}}
  stage_magerun_params: --skip-root-check --root-dir={{release_path}} --strip="@dotmailer @log @quotes @sales @trade @customers"
  magerun_stage_strip: @stripped @dotmailer @log @quotes @sales @trade @customers
  db_backup_folder: /var/db_backups/
  stage_base_url: https://{{hostname}}:8443/
  protected: false
  static_deploy_options: --jobs=4 -f
  cache_enabled_caches: all
  default_timeout: 1200
  magento_environment: D
  artifact_excludes_file:
    - deploy.php
    - artifacts
  shared_files:
    - {{magento_dir}}/app/etc/env.php
    - {{magento_dir}}/app/etc/config.php
  shared_dirs:
    - /pub/media
    - /var/log
    - /var/report
    - /var/export
    - /var/session
  add_shared_dirs:
    - /var/test
  add_shared_files:
    - /var/test.txt


hosts:
  production:
    labels: 
       stage: 
         - master
         - production
      hostname: example.com
      remote_user: username
      deploy_path: /var/www/
      port: 339
      ssh_multiplexing: false
      ssh_arguments: 
         - '-o UserKnownHostsFile=/dev/null'
         - '-o StrictHostKeyChecking=no'
  
  stage:
      labels: 
         stage: STAGE
      hostname: example.com
      remote_user: username
      deploy_path: /var/www/
      port: 339
      ssh_multiplexing: false
      ssh_arguments: 
         - '-o UserKnownHostsFile=/dev/null'
         - '-o StrictHostKeyChecking=no'
  tasks:
    deploy:
      - deploy:prepare
      - deploy:vendors
      - deploy:publish

    deploy:vendors:
      script: 'cd {{release_path}} && echo {{bin/composer}} {{composer_options}} 2>&1'
```

`Config` section describe options:

  `magento_environment` - magento enviroment configuration, can be T(test), D(Development), A(STAGE), P(Production)

  `bin/composer` - composer version used for build. By default /usr/local/bin/composer can be changed to /usr/local/bin/composer2

  `slack_channel` - slack channel to inform steps

  `bin/php` - path to php on server where will be deployed, by default system default php version

  `artifact_path` - Where will be stored artifacts

  `artifact_file` - Artifacts file name

  `keep_releases` - How much artifacts need keep on server

  `keep_db_backups` - How much database backups need keep. 0 - disable backups

  `magerun_params` - magerun2 default options

  `stage_magerun_params` - parameters for magerun db:dump for creating stepped database without customer data etc

  `db_backup_folder` - Where will be stored db backups

  `stage_base_url` - basic url for stage 

  `protected` - protection for deployment, if true you can not deploy to whole project server, if protection enabled only on host then you can not deploy on this host or enviroment

  `static_deploy_options` - options for static content deploy

  `cache_enabled_caches` - what cache type must be enabled

  `default_timeout` - default timeout for composer install

  `shared_files` - array of shared file soverride default

  `shared_dirs` - array of shared folders override default

  `add_shared_dirs` - array of shared folders will be added (not ovverided, default will be saved)

  `add_shared_files` - array of shared file will be added (not ovverided, default will be saved)
  
  `stage_base_url` - url what will be set in database for stage environment, not work if set in production host environment, can be global or server depending 


hosts section, define host specific configuration, all configuration from config can be overided in host configuration

```yaml
  production: #alias for host
    labels: #selectors what will be used in target 
       stage: 
         - master
         - production
      hostname: example.com  #server hopstname
      remote_user: username  #ssh user
      deploy_path: /var/www/ #base path 
      port: 339  #SSH server port
```
In task section can be ovverided default task sets or combined any tasks

All tasks described on page Tasks

Simple example

```yaml
config:
  bin/composer: /usr/local/bin/composer2

hosts:
  production:
      labels: 
         stage: 
           - master
           - production
      hostname: example.com
      remote_user: app
      deploy_path: ~/production
      port: 22
      ssh_multiplexing: false
      ssh_arguments: 
         - '-o UserKnownHostsFile=/dev/null'
         - '-o StrictHostKeyChecking=no'
  
  stage:
      labels: 
         stage: STAGE
      hostname: example.com
      stage_base_url: stage.example.com
      remote_user: app
      deploy_path: ~/stage
      port: 22
      ssh_multiplexing: false
      ssh_arguments: 
         - '-o UserKnownHostsFile=/dev/null'
         - '-o StrictHostKeyChecking=no'
```

