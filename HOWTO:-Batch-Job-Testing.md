## Steps

* Build a war file using the [feature/batch-import overlay](https://github.com/sbgrid/sbgrid-dataverse/tree/feature/batch-import) and deploy to glassfish (***Caution***: grab the branch linked to here, not the default branch)

* Automated tests:

    * Run the [integration tests](https://github.com/sbgrid/sbgrid-dataverse/blob/feature/batch-import/mod-sbgrid/src/test/java/edu/harvard/iq/dataverse/api/filesystem/FileRecordJobIT.java): `mvn test -Dtest=FileRecordJobIT  -DfailIfNoTests=false`

* Manual tests:

    * Create a new dataverse and dataset. 

    * Use the new dataset id (e.g., MVKMO8) to manually create a directory under /usr/local/glassfish4/glassfish/domains/domain1/files/10.5072/FK2 since it isn't created by Dataverse until files are added.

    * Move your test dataset files into the dataverse data directory, within the new dataset folder (e.g., /usr/local/glassfish4/glassfish/domains/domain1/files/10.5072/FK2/MVKMO8)

    * Execute an import job using the API: `curl -X GET --header 'Accept: application/json' --header 'X-Dataverse-key: my-key' 'http://localhost:8080/api/import/datasets/files/10.5072/FK2/MVKMO8?mode=MERGE'
`

    * You should see a response like this:
        ```json
        {
          "status": "OK",
          "data": {
            "executionId": 208,
            "message": "FileSystemImportJob in progress"
          }
        }
        ```

    * You can poll the job status with this URL: http://localhost:8080/api/batch/job/208

    * Check your dataverse user notifications for status and review the dataset landing page for results

