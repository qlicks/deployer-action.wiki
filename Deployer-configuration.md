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
  artifact_excludes_file:
    - deploy.php
    - artifacts
  shared_files:
    - {{magento_dir}}/app/etc/env.php
    - {{magento_dir}}/app/etc/config.php
  shared_dirs:
    - {{magento_dir}}/pub/media
    - {{magento_dir}}/var/log
    - {{magento_dir}}/var/report
    - {{magento_dir}}/var/export
    - {{magento_dir}}/var/session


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