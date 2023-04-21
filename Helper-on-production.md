In chisato we have 3 microservices that we need to maintain and find some issues that's why we use a both external and internal tool for using in monitoring, collect log on error and find some error from the production

# Grafana Loki integration

In all of our codebase the codebase has a support for Grafana Loki (I use my self-hosted Grafana) to store all of the log from all 3 microservices to one place. The configuration already support the tag on logging message before sending to Loki. You can enable this in the project's environment file (`.env` or `appsettings.json`). Here's how the log showing in Loki.

![image](https://user-images.githubusercontent.com/68165621/233735801-56ef6fb3-8fcd-49d8-ac61-ea33b7c6e24c.png)

# Sentry integration

Sentry is the application performance monitoring and error tracking. We have an integration with Sentry on the codebase to catch up some error and catch some performance on the application on all microservice. You can enable the integration in the project's environment file (`.env` or `appsettings.json`) as always.
