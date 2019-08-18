# Component plugins

## Iframe

The `iframe` plugin allows you to put some iframes on your dashboard. It doesn't require any `externalconfiguration`. However, it expects some data, which can be either:

| Property name | Description | Example |
|---|---|---|
| url | The url of the desired page | `url: https://www.google.fr` |
| src | The content of your iframe | `src: '<script src="https://widgets.coingecko.com/coingecko-coin-ticker-widget.js"></script><coingecko-coin-ticker-widget currency="usd" coin-id="bitcoin"></coingecko-coin-ticker-widget>'` |
| proxy | Indicates if the iframe should be proxyfied. **Optional** | `proxy: true`
| basic-auth-user | The user for a basic authentication. Only works when the proxy is enabled. **Optional** | `basic-auth-user: admin` |
| basic-auth-password | The password related to the user for the basic authentication. Only works when the proxy is enabled. **Optional** | `basic-auth-password: @dmin` 

Example:

```
 - type: iframe
        title: 'Google inside an iframe, pretty cool no?'
        width: 2
        height: 1
        column: 1
        row: 2
        data:
          url: 'https://www.google.fr'
          proxy: true
```


## Jenkins

The `jenkins` plugin allow you to display some data about your views and jobs. It requires an external configuration on order to retrieve those data.
This is the expected configuration:

```
externalconfig:
  jenkins:
    baseUrl: https://jenkins.demo.fr
    user: demo
    password: demo
```

| Property name | Description | Required |
|---|---|---|
| baseUrl | The base url of your jenkins instance | **Required** |
| user | The user used to access to your jenkins instance. Must be a valid user. | **Required** |
| password | The user's password used to access to your jenkins instance. Must be valid | **Required** |

The plugin has 2 views. You need to choose the one you want to render:

| View name | Description | Rendered example |
|---|---|---|
| view | This is used to render a Jenkins 'view' | ![Jenkins view example](https://i.postimg.cc/SxdsJQzV/jenkins-view.png) |
| job | This is used to render a Jenkins 'job' | ![Jenkins job example](https://i.postimg.cc/QN7dcJTF/jenkins-job.png) |

As you can saw on the screenshots, the plugins handles well the multi-pipeline job :) 

The plugins has the following data variables:

| Property name | Description | Required |
|---|---|---|
| name | The name of the jenkins resource (job or view). Jenkins is case sensitive, so be careful! | **Required** |

Example:

```
      - type: jenkins
        view: view
        title: Jenkins Godasher view
        width: 1
        height: 2
        column: 0
        row: 1
        data:
          name: godasher-view
```