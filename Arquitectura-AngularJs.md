# Estructura del proyecto

A continuación se muestra la estructura general del proyecto con AngularJS

```
├── bower.json.ftl
├── gulp
│   ├── build.js.ftl
│   ├── config.js.ftl
│   ├── copy.js.ftl
│   ├── handle-errors.js.ftl
│   ├── inject.js.ftl
│   ├── serve.js.ftl
│   └── utils.js.ftl
├── gulpfile.js.ftl
├── package.json.ftl
├── src
│   ├── main
│   │   └── webapp
│   │       ├── 404.html.ftl
│   │       ├── app
│   │       │   ├── account
│   │       │   │   ├── account.state.js.ftl
│   │       │   │   ├── activate
│   │       │   │   │   ├── activate.controller.js.ftl
│   │       │   │   │   ├── activate.html.ftl
│   │       │   │   │   └── activate.state.js.ftl
│   │       │   │   ├── password
│   │       │   │   │   ├── password.controller.js.ftl
│   │       │   │   │   ├── password.html.ftl
│   │       │   │   │   ├── password.state.js.ftl
│   │       │   │   │   └── password-strength-bar.directive.js.ftl
│   │       │   │   ├── register
│   │       │   │   │   ├── register.controller.js.ftl
│   │       │   │   │   ├── register.html.ftl
│   │       │   │   │   └── register.state.js.ftl
│   │       │   │   ├── reset
│   │       │   │   │   ├── finish
│   │       │   │   │   │   ├── reset.finish.controller.js.ftl
│   │       │   │   │   │   ├── reset.finish.html.ftl
│   │       │   │   │   │   └── reset.finish.state.js.ftl
│   │       │   │   │   └── request
│   │       │   │   │       ├── reset.request.controller.js.ftl
│   │       │   │   │       ├── reset.request.html.ftl
│   │       │   │   │       └── reset.request.state.js.ftl
│   │       │   │   └── settings
│   │       │   │       ├── settings.controller.js.ftl
│   │       │   │       ├── settings.html.ftl
│   │       │   │       └── settings.state.js.ftl
│   │       │   ├── admin
│   │       │   │   ├── admin.state.js.ftl
│   │       │   │   ├── audits
│   │       │   │   │   ├── audits.controller.js.ftl
│   │       │   │   │   ├── audits.html.ftl
│   │       │   │   │   ├── audits.service.js.ftl
│   │       │   │   │   └── audits.state.js.ftl
│   │       │   │   ├── configuration
│   │       │   │   │   ├── configuration.controller.js.ftl
│   │       │   │   │   ├── configuration.html.ftl
│   │       │   │   │   ├── configuration.service.js.ftl
│   │       │   │   │   └── configuration.state.js.ftl
│   │       │   │   ├── docs
│   │       │   │   │   ├── docs.html.ftl
│   │       │   │   │   └── docs.state.js.ftl
│   │       │   │   ├── health
│   │       │   │   │   ├── health.controller.js.ftl
│   │       │   │   │   ├── health.html.ftl
│   │       │   │   │   ├── health.modal.controller.js.ftl
│   │       │   │   │   ├── health.modal.html.ftl
│   │       │   │   │   ├── health.service.js.ftl
│   │       │   │   │   └── health.state.js.ftl
│   │       │   │   ├── logs
│   │       │   │   │   ├── logs.controller.js.ftl
│   │       │   │   │   ├── logs.html.ftl
│   │       │   │   │   ├── logs.service.js.ftl
│   │       │   │   │   └── logs.state.js.ftl
│   │       │   │   ├── metrics
│   │       │   │   │   ├── metrics.controller.js.ftl
│   │       │   │   │   ├── metrics.html.ftl
│   │       │   │   │   ├── metrics.modal.controller.js.ftl
│   │       │   │   │   ├── metrics.modal.html.ftl
│   │       │   │   │   ├── metrics.service.js.ftl
│   │       │   │   │   └── metrics.state.js.ftl
│   │       │   │   └── user-management
│   │       │   │       ├── user-management.controller.js.ftl
│   │       │   │       ├── user-management-delete-dialog.controller.js.ftl
│   │       │   │       ├── user-management-delete-dialog.html.ftl
│   │       │   │       ├── user-management-detail.controller.js.ftl
│   │       │   │       ├── user-management-detail.html.ftl
│   │       │   │       ├── user-management-dialog.controller.js.ftl
│   │       │   │       ├── user-management-dialog.html.ftl
│   │       │   │       ├── user-management.html.ftl
│   │       │   │       └── user-management.state.js.ftl
│   │       │   ├── app.constants.js.ftl
│   │       │   ├── app.module.js.ftl
│   │       │   ├── app.state.js.ftl
│   │       │   ├── blocks
│   │       │   │   ├── config
│   │       │   │   │   ├── alert.config.js.ftl
│   │       │   │   │   ├── compile.config.js.ftl
│   │       │   │   │   ├── http.config.js.ftl
│   │       │   │   │   ├── localstorage.config.js.ftl
│   │       │   │   │   ├── translation.config.js.ftl
│   │       │   │   │   ├── translation-storage.provider.js.ftl
│   │       │   │   │   ├── uib-pager.config.js.ftl
│   │       │   │   │   └── uib-pagination.config.js.ftl
│   │       │   │   ├── handlers
│   │       │   │   │   ├── state.handler.js.ftl
│   │       │   │   │   └── translation.handler.js.ftl
│   │       │   │   └── interceptor
│   │       │   │       ├── auth-expired.interceptor.js.ftl
│   │       │   │       ├── auth.interceptor.js.ftl
│   │       │   │       ├── errorhandler.interceptor.js.ftl
│   │       │   │       └── notification.interceptor.js.ftl
│   │       │   ├── components
│   │       │   │   ├── alert
│   │       │   │   │   ├── alert.directive.js.ftl
│   │       │   │   │   ├── alert-error.directive.js.ftl
│   │       │   │   │   └── alert.service.js.ftl
│   │       │   │   ├── form
│   │       │   │   │   ├── maxbytes.directive.js.ftl
│   │       │   │   │   ├── minbytes.directive.js.ftl
│   │       │   │   │   ├── pagination.constants.js.ftl
│   │       │   │   │   └── show-validation.directive.js.ftl
│   │       │   │   ├── language
│   │       │   │   │   ├── language.constants.js.ftl
│   │       │   │   │   ├── language.controller.js.ftl
│   │       │   │   │   ├── language.filter.js.ftl
│   │       │   │   │   └── language.service.js.ftl
│   │       │   │   ├── login
│   │       │   │   │   ├── login.controller.js.ftl
│   │       │   │   │   ├── login.html.ftl
│   │       │   │   │   └── login.service.js.ftl
│   │       │   │   └── util
│   │       │   │       ├── base64.service.js.ftl
│   │       │   │       ├── capitalize.filter.js.ftl
│   │       │   │       ├── data-util.service.js.ftl
│   │       │   │       ├── date-util.service.js.ftl
│   │       │   │       ├── error.constants.js.ftl
│   │       │   │       ├── jhi-item-count.directive.js.ftl
│   │       │   │       ├── pagination-util.service.js.ftl
│   │       │   │       ├── parse-links.service.js.ftl
│   │       │   │       ├── sort-by.directive.js.ftl
│   │       │   │       ├── sort.directive.js.ftl
│   │       │   │       ├── truncate-characters.filter.js.ftl
│   │       │   │       └── truncate-words.filter.js.ftl
│   │       │   ├── entities
│   │       │   │   └── entity.state.js.ftl
│   │       │   ├── home
│   │       │   │   ├── home.controller.js.ftl
│   │       │   │   ├── home.html.ftl
│   │       │   │   └── home.state.js.ftl
│   │       │   ├── layouts
│   │       │   │   ├── error
│   │       │   │   │   ├── accessdenied.html.ftl
│   │       │   │   │   ├── error.html
│   │       │   │   │   └── error.state.js.ftl
│   │       │   │   └── navbar
│   │       │   │       ├── active-menu.directive.js.ftl
│   │       │   │       ├── navbar.controller.js.ftl
│   │       │   │       └── navbar.html.ftl
│   │       │   └── services
│   │       │       ├── auth
│   │       │       │   ├── account.service.js.ftl
│   │       │       │   ├── activate.service.js.ftl
│   │       │       │   ├── auth.jwt.service.js.ftl
│   │       │       │   ├── auth.service.js.ftl
│   │       │       │   ├── has-any-authority.directive.js.ftl
│   │       │       │   ├── has-authority.directive.js.ftl
│   │       │       │   ├── password-reset-finish.service.js.ftl
│   │       │       │   ├── password-reset-init.service.js.ftl
│   │       │       │   ├── password.service.js.ftl
│   │       │       │   ├── principal.service.js.ftl
│   │       │       │   └── register.service.js.ftl
│   │       │       ├── profiles
│   │       │       │   ├── page-ribbon.directive.js.ftl
│   │       │       │   └── profile.service.js.ftl
│   │       │       └── user
│   │       │           └── user.service.js.ftl
│   │       ├── content
│   │       │   ├── css
│   │       │   │   ├── documentation.css.ftl
│   │       │   │   └── main.css.ftl
│   │       │   └── images
│   │       │       ├── app2x.png
│   │       │       ├── app.png
│   │       │       └── logo-app.png
│   │       ├── favicon.ico
│   │       ├── i18n
│   │       │   ├── angular-locale_en.js.ftl
│   │       │   ├── angular-locale_es.js.ftl
│   │       │   ├── en
│   │       │   │   ├── activate.json.ftl
│   │       │   │   ├── audits.json.ftl
│   │       │   │   ├── configuration.json.ftl
│   │       │   │   ├── error.json.ftl
│   │       │   │   ├── gateway.json.ftl
│   │       │   │   ├── global.json.ftl
│   │       │   │   ├── health.json.ftl
│   │       │   │   ├── home.json.ftl
│   │       │   │   ├── login.json.ftl
│   │       │   │   ├── logs.json.ftl
│   │       │   │   ├── metrics.json.ftl
│   │       │   │   ├── password.json.ftl
│   │       │   │   ├── register.json.ftl
│   │       │   │   ├── reset.json.ftl
│   │       │   │   ├── sessions.json.ftl
│   │       │   │   ├── settings.json.ftl
│   │       │   │   └── user-management.json.ftl
│   │       │   └── es
│   │       │       ├── activate.json.ftl
│   │       │       ├── audits.json.ftl
│   │       │       ├── configuration.json.ftl
│   │       │       ├── error.json.ftl
│   │       │       ├── gateway.json.ftl
│   │       │       ├── global.json.ftl
│   │       │       ├── health.json.ftl
│   │       │       ├── home.json.ftl
│   │       │       ├── login.json.ftl
│   │       │       ├── logs.json.ftl
│   │       │       ├── metrics.json.ftl
│   │       │       ├── password.json.ftl
│   │       │       ├── register.json.ftl
│   │       │       ├── reset.json.ftl
│   │       │       ├── sessions.json.ftl
│   │       │       ├── settings.json.ftl
│   │       │       └── user-management.json.ftl
│   │       ├── index.html.ftl
│   │       ├── manifest.webapp.ftl
│   │       ├── robots.txt.ftl
│   │       └── swagger-ui
│   │           ├── images
│   │           │   └── throbber.gif.ftl
│   │           └── index.html.ftl
│   └── test
│       └── javascript
│           ├── karma.conf.js.ftl
│           └── spec
│               ├── app
│               │   ├── account
│               │   │   ├── activate
│               │   │   │   └── activate.controller.spec.js.ftl
│               │   │   ├── password
│               │   │   │   ├── password.controller.spec.js.ftl
│               │   │   │   └── password-strength-bar.directive.spec.js.ftl
│               │   │   ├── register
│               │   │   │   └── register.controller.spec.js.ftl
│               │   │   ├── reset
│               │   │   │   ├── finish
│               │   │   │   │   └── reset.finish.controller.spec.js.ftl
│               │   │   │   └── request
│               │   │   │       └── reset.request.controller.spec.js.ftl
│               │   │   └── settings
│               │   │       └── settings.controller.spec.js.ftl
│               │   ├── admin
│               │   │   └── health
│               │   │       └── health.controller.spec.js.ftl
│               │   ├── components
│               │   │   └── login
│               │   │       └── login.controller.spec.js.ftl
│               │   └── services
│               │       └── auth
│               │           └── auth.services.spec.js.ftl
│               └── helpers
│                   ├── httpBackend.js.ftl
│                   └── module.js.ftl
└── yarn.lock.ftl

67 directories, 196 files
```