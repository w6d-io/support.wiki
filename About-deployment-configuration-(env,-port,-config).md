# Deployment configuration

You can configure your environment variables as well as the port your server
is listening on by adding a `wildcard.yaml` file at the root of your repository :

```yaml
listen_port: 4242
env_vars:
  MY_ENVIRONMENT_VARIABLE: "awesome"
  MY_OTHER_VARIABLE: true
  YET_ANOTHER_VARIABLE: 42
```
