Example configuration

`name: CD`

`on:`
  `workflow_dispatch:`
    `inputs:`
      `stage:`
         `description: 'Deploy to production or STAGE'`
         `required: true`
         `default: 'STAGE'`

`env:`
  `COMPOSER_AUTH: ${{ secrets.AUTH }}`
  `SLACK_WEBHOOK_URL:  ${{ secrets.SLACK_WEBHOOK }}`
  `SSH_PRIVATE_KEY: ${{ secrets.SSH_KEY }}`

`jobs:`
  `build:`
    `runs-on: self-hosted`
    `steps:`
      `- id: Checkout`
        `uses: actions/checkout@v2`
        `with:`
          `fetch-depth: 0`
      `- name: Build`
        `uses: qlicks/deployer-action@v1`
        `with:`
            `task: build`
            `target: build`
            `slack_channel: '#qlicks-deploy-alerts'`


      `- uses: actions/upload-artifact@v2`
        `with:`
            `name: artifacts`
            `path: artifacts/**`

            
  `deploy:`
    `runs-on: self-hosted`
    `needs: build`
    `steps:`
      `- id: Checkout`
        `uses: actions/checkout@v2`
        `with:`
          `fetch-depth: 0`
      `- uses: actions/download-artifact@v2`
        `with:`
            `name: artifacts`
            `path: artifacts/`
            
      `- name: Deploy`
        `uses: qlicks/deployer-action@v1`
        `with:`
            `task: deploy-artifact`
            `target: ${{ github.event.inputs.stage }}`
            `slack_channel: '#qlicks-deploy-alerts'`