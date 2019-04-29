The Publish My Data platform offers a REST based API for uploading data and metadata into "draftsets" which can then be tested and published. Alongside this are some "pipeline" APIs which encapsulate the operations of table2qb and which can be used to upload Tidy data and other configuration items for processing and adding to a draftset.

The various Jenkins jobs use these APIs directly by way of a [Jenkins Shared Library](https://jenkins.io/doc/book/pipeline/shared-libraries/) we have developed:

[pmd-jenkins-library](https://git.floop.org.uk/ONS/pmd-jenkins-library)

