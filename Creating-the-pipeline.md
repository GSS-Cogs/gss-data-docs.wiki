
Jenkins is an open source automation tool. It has the ability to automate processes by stringing multiple tasks together into a pipeline. This pipeline can be triggered by a variety of events.

At a very high level, you can consider jenkins `a thing that can run any command that you yourself could run on a machine`. You can also use containers and virtal machine to effectively define "the machine" those commands run on.

This means that a pipeline should be considered as just an ordered list of commands with Jenkins being the thing that runs this list of commands.

Our Jenkins Pipelines are broken down into the following primary sections.

| Section       | Purpose                                  |
| -------------------------- | ----------------------------------------- |
| Triggers      | Define the events that will trigger the pipeline to run. |
| Stages        | Details the individual tasks that will run once the pipeline is triggered.  |
| Post          | Details tasks to run after the pipeline, *regardless of success or failure*. |

**Please note** - the stages are high level umbrellas intended to define the purpose of a section of pipline. Each stage is typically broken down into individual `tasks` (running a single command would be a typical example `task`).

These pipelines are defined with a [json](json) structured [JenkinsFile](JenkinsFile), for a high level explanation see [The Reference Pipeline](The-Reference=Pipeline) and [The Transformation Pipeline](The-Transformation-Pipeline).

For more detailed information please see [Tutorial 4: Jenkins](Tutorial-4:Jenkins).
