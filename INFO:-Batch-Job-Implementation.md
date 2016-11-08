# Overview
[JSR 352: Batch Applications for the Java Platform](https://jcp.org/en/jsr/detail?id=352)


JSR 352 is part of the Java EE 7 platform and defines the programming model for batch applications plus a runtime to run and manage batch jobs.


GlassFish 4.0 is the reference implementation (RI) for the Java EE 7 specification and contains the RI for JSR 352. The source code for this RI (JBatch) can be found on github.

# Job specification XML
The file system import batch job is described in an XML file located at: src/main/resources/META-INF/batch-jobs/FileSystemImportJob.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<job id="FileSystemImportJob" xmlns="http://xmlns.jcp.org/xml/ns/javaee" version="1.0">

    <properties>
        <property name="job-dataDir" value="/usr/local/glassfish4/glassfish/domains/domain1/files/"/>
        <property name="job-logDir" value="/usr/local/glassfish4/glassfish/domains/domain1/logs/batch-jobs/"/>
    </properties>

    <listeners>
        <listener ref="fileRecordJobListener">
            <properties>
                <property name="logDir" value="#{jobProperties['job-logDir']}"/>
            </properties>
        </listener>
    </listeners>

    <step id="import-files" next="import-checksums">
        <listeners>
            <listener ref="fileRecordJobListener"/>
        </listeners>
        <chunk>
            <reader ref="fileRecordReader">
                <properties>
                    <property name="dataDir" value="#{jobProperties['job-dataDir']}"/>
                    <property name="excludes" value="*.DS_Store, *.sha, *.cached"/>
                </properties>
            </reader>
            <processor ref="fileRecordProcessor"/>
            <writer ref="fileRecordWriter"/>
        </chunk>
    </step>

    <step id="import-checksums">
        <chunk>
            <reader ref="checksumReader">
                <properties>
                    <property name="dataDir" value="#{jobProperties['job-dataDir']}"/>
                    <property name="checksumManifest" value="files.sha"/>
                    <property name="checksumType" value="SHA1"/>
                </properties>
            </reader>
            <processor ref="checksumProcessor"/>
            <writer ref="checksumWriter"/>
        </chunk>
    </step>

</job>
```

# Job source code

Code implementing the file system and checksum import jobs is located at: [edu.harvard.iq.dataverse.batch.jobs.importer](https://github.com/sbgrid/sbgrid-dataverse/tree/feature/batch-import/mod-sbgrid/src/main/java/edu/harvard/iq/dataverse/batch/jobs/importer) package.


Code used to create json representations of the batch execution log are located at: [edu.harvard.iq.dataverse.batch.entities](https://github.com/sbgrid/sbgrid-dataverse/tree/feature/batch-import/mod-sbgrid/src/main/java/edu/harvard/iq/dataverse/batch/entities).


Code used to create an API to list and execute import jobs is located at: [edu.harvard.iq.dataverse.batch.api](https://github.com/sbgrid/sbgrid-dataverse/tree/feature/batch-import/mod-sbgrid/src/main/java/edu/harvard/iq/dataverse/batch/api).


Integration tests are located at: [edu.harvard.iq.dataverse.filesystem.FileRecordJobIT](https://github.com/sbgrid/sbgrid-dataverse/blob/feature/batch-import/mod-sbgrid/src/test/java/edu/harvard/iq/dataverse/api/filesystem/FileRecordJobIT.java)

# Starting a job from code

```java
// set the required properties
Properties props = new Properties();
props.setProperty("datasetId", dataset.getGlobalId());
// create a job operator
JobOperator jo = BatchRuntime.getJobOperator();
// run a job (using an id in a job xml file) and return the job execution ID
long jid = jo.start("FileSystemImportJob", props);
```
# Starting a job from the API

```
http://localhost:8080/api/import/dataset/files?datasetId=doi%3A10.5072%2FFK2%2FBJOYZV&key=mykey
```

# Monitoring jobs

## User notifications

Depositing users are notified in Dataverse about the status of their dataset imports after checksum validation has been called by the DCM implementation).

Example:





