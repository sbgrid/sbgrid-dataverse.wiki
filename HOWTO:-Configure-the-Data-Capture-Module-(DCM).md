# 1. Dataverse (big D)

## DataCaptureModuleUrl

Using the admin API, you will need to set the DCM base URL for the service that responds to upload/download requests.

### Example: 
```
curl 'http://localhost:8080/api/admin/settings/:DataCaptureModuleUrl?key=mykey' -X PUT -d 'https://datacapture.example.org' -H 'Content-Type: application/json'
```

Response:
```json
{
    "status": "OK",
    "data": {
        ":DataCaptureModuleUrl": "https://datacapture.example.org"
    }
}
```

### Note:

Set the DataCaptureModuleUrl to “mock” to test the APIs without an implementation.

### TODO:

The following configurations are hardcoded (see: [DataCaptureModuleServiceBean](https://github.com/sbgrid/sbgrid-dataverse/blob/feature/dcm-api/mod-sbgrid/src/main/java/edu/harvard/iq/dataverse/datacapturemodule/DataCaptureModuleServiceBean.java)) and should be made configurable:

* UploadRequestPath (e.g., “/ur.py”)
* ScriptRequestPath (e.g., “/sr.py?datasetIdentifier=” + dataset ID)

## FileSystemImportJob.xml

Set the properties for job-dataDir, job-logDir and any step properties (see: [src/main/resources/META-INF/batch-jobs/FileSystemImportJob.xml](https://github.com/sbgrid/sbgrid-dataverse/blob/feature/batch-import/mod-sbgrid/src/main/resources/META-INF/batch-jobs/FileSystemImportJob.xml)).

### Example:
```xml
<properties>
   <property name="job-dataDir" value="/usr/local/glassfish4/glassfish/domains/domain1/files/"/>
   <property name="job-logDir" value="/usr/local/glassfish4/glassfish/domains/domain1/logs/batch-jobs/"/>
</properties>
```

### Where do I find this file so I can modify it?

This file is deployed to the glassfish web application directory (e.g., glassfish/domains/domain1/applications/dataverse) within the WEB-INF/classes directory:

```
WEB-INF/classes/META-INF/batch-jobs/FileSystemImportJob.xml
```

You will need to restart the webapp for changes to take effect.

# 2. dataverse (small d)

## FileUploadMechanisms

Using the API, you will need to set the list of supported upload protocols by specifying a colon separated list.

Enumerated mechanisms:

* GUI (default)
* SWORD
* DROPBOX
* RSYNC
* GLOBUS
* ASPERA

### Example:

```
curl 'http://localhost:8080/api/dataverses/test1/uploadmechanisms' -X POST -d 'GUI:RSYNC' -H 'Content-type: application/json' -H 'X-Dataverse-key: mykey'
```

### Response:

```json
{ 
    "status": "OK", 
    "data": ["GUI","RSYNC"] 
}
```

 