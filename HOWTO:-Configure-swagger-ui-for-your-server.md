## Steps

1. Modify the url variable in [index.html](https://github.com/sbgrid/sbgrid-dataverse/blob/feature/swagger-ui/mod-sbgrid/src/main/webapp/apidocs/index.html) around line 42: `url = "http://localhost:8080/apidocs/swagger.yaml";`

2. Modify the host and schema variables in [swagger.yaml](https://github.com/sbgrid/sbgrid-dataverse/blob/feature/swagger-ui/mod-sbgrid/src/main/webapp/apidocs/swagger.yaml) around line 5:

    ```yaml
    host: localhost:8080
    schemes:
      - http
    ```