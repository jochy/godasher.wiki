# Component plugins

## Iframe

The `iframe` plugin allows you to put some iframes on your dashboard. It doesn't require any `externalconfiguration`. However, it expects some data, which can be either:

| Property name | Description | Example |
|---|---|---|
| url | The url of the desired page | `url: https://www.google.fr` |
| src | The content of your iframe | `src: '<script src="https://widgets.coingecko.com/coingecko-coin-ticker-widget.js"></script><coingecko-coin-ticker-widget currency="usd" coin-id="bitcoin"></coingecko-coin-ticker-widget>'` |
| proxy | Indicates if the iframe should be proxyfied. Optional | `proxy: true`
| basic-auth-user | The user for a basic authentication. Only works when the proxy is enabled. Optional | `basic-auth-user: admin` |
| basic-auth-password | The password related to the user for the basic authentication. Only works when the proxy is enabled. Optional | `basic-auth-password: @dmin` 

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
| baseUrl | The base url of your jenkins instance | Required |
| user | The user used to access to your jenkins instance. Must be a valid user. | Required |
| password | The user's password used to access to your jenkins instance. Must be valid | Required |

After setting your credentials, you can add a Jenkins view component. The component description should be like this:
```
      - type: jenkins
        view: view
        title: Jenkins Testouze view
        width: 1
        height: 2
        column: 0
        row: 1
        data:
          name: testouze
```

The plugin has 2 views:

| View name | Description | Rendered example |
|---|---|---|
| view | This is used to render a Jenkins 'view' | ![Jenkins view example](https://i.postimg.cc/SxdsJQzV/jenkins-view.png) |
| job | This is used to render a Jenkins 'job' | ![Jenkins job example](https://i.postimg.cc/QN7dcJTF/jenkins-job.png) |

As you can saw on the screenshots, the plugins handles well the multi-pipeline job :) 

In order to retrieve the right Jenkins resource, you need to name the object you desire. You must do it using the data property named `name`: 
```
        data:
          name: testouze
```

The above exemple will retrieve the view/job name `testouze` on Jenkins and will render it on your dashboard.