
The following is a heavily annotated [Jenkinsfile](Jenkinsfile) as used to run a transformation pipeline.

Pipelines by their nature are largely boiler-plate and reused with minimal changes - as such **we create pipelines like the following via templates** Therefore the below is intended as a high level example of "what's going on" rather than an example that will require coding.

Code comments are included and are always `//lines that start with two forward slashes`.

```json
pipeline {
    agent {
        label 'master'
    }
    triggers {
        // Trgger 1: This pipeline is triggered by the successful run of the reference pipeline
        upstream(upstreamProjects: '../Reference/ref_migration',
                 threshold: hudson.model.Result.SUCCESS)
    }
    stages {
        // Stage 1: This stage is concerned with cleaning any previous data from the box
        stage('Clean') {
            steps {
                // 1.1 This shell command force remove any lingering previous output from the 'out' directory.
                sh 'rm -rf out'
            }
        }
        // Stage 2: This stage is concerned with running the transformation scripts
        stage('Transform') {
            agent {
                // 2.1 We select the agent (in this case a docker container) our transformation tools will run on/in.
                docker {
                    image 'cloudfluff/databaker'
                    reuseNode true
                }
            }
            steps {
                // 2.2 Run the transformation scripts and output the result to the 'out' directory.
                sh "jupyter-nbconvert --output-dir=out --ExecutePreprocessor.timeout=None --execute 'Long-term international migration 2.07 Age and Sex.ipynb'"
            }
        }
        // Stage 3: This stage is concerned with validating the output
        stage('Test') {
            agent {
                docker {
                    // 3.1 We select the agent (agin, this is a docker container) our validation tool will run on/in.
                    image 'cloudfluff/csvlint'
                    reuseNode true
                }
            }
            steps {
                script {
                    // 3.2 We execute a shell command to run the 'csvlint' tool with schema.json as an argument
                    ansiColor('xterm') {
                        sh "csvlint -s schema.json"
                    }
                }
            }
        }
        // Stage 4: Update the dataset as it's respresented on the PMD platform
        stage('Upload draftset') {
            steps {
                script {
                    // 4.1 Gather all .csv giles in the 'out' directory and upload the next/updated version of the dataset
                    def csvs = []
                    for (def file : findFiles(glob: 'out/*.csv')) {
                        csvs.add("out/${file.name}")
                    }
                    jobDraft.replace()
                    uploadTidy(csvs,
                               'https://github.com/ONS-OpenData/ref_migration/raw/master/columns.csv')

                }
            }
        }
        // Stage 5: Publish this new version of the dataset
        stage('Publish') {
            steps {
              // 5.1 Run the publish command
                script {
                    jobDraft.publish()
                }
            }
        }
    }
    post {
        // Post 1: Finish and test
        // 1.2 Always update the project managment tool (in this case trello)
        always {
            script {
                archiveArtifacts 'out/*'
                updateCard "5b47235e6ad9c32efa8e2bfa"
            }
        }
        // 1.2 Run tests if the job was successful
        success {
            build job: '../GDP-tests', wait: false
        }
    }
}
```

The following is the UI representation of the results of running the above pipeline.

![jenkings stages UI image](https://github.com/ONS-OpenData/gss-data-docs/blob/master/resources/jenkinsUIStages.png)

Each row contains a job number (i.e #91 - the 91st time this pipeline was tun) and the date it was run.

The columns show the stages and tasks as defined above.

The `green` colouring indicates a task ran successfully. A failure would be indicated by a `red` box. In either case you can select the box to view logs.
