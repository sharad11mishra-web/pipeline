# pipeline
create a pipeline
from aws_cdk import core as cdk
from aws_cdk import aws_codepipeline as codepipeline
from aws_cdk import aws_codepipeline_actions as cpactions
from aws_cdk import aws_codebuild as codebuild
from aws_cdk import aws_iam as iam

class MyPipelineStack(cdk.Stack):
    def __init__(self, scope: cdk.Construct, id: str, **kwargs):
        super().__init__(scope, id, **kwargs)

        # Create Artifact for source and build output
        source_output = codepipeline.Artifact()
        build_output = codepipeline.Artifact()

        # CodeBuild project
        build_project = codebuild.PipelineProject(
            self, "MyBuildProject"
        )

        # The pipeline itself
        pipeline = codepipeline.Pipeline(
            self, "MyPipeline",
            pipeline_name="MySamplePipeline"
        )

        # Source: GitHub action (update with your GitHub details and a valid OAuth token)
        pipeline.add_stage(
            stage_name="Source",
            actions=[
                cpactions.GitHubSourceAction(
                    action_name="GitHub_Source",
                    owner="your_github_username",        # Change this
                    repo="your_repository_name",         # Change this
                    branch="main",                       # Or your branch
                    oauth_token=cdk.SecretValue.secrets_manager("my-github-token"),  # Store token in Secrets Manager
                    output=source_output
                )
            ]
        )

        # Build stage
        pipeline.add_stage(
            stage_name="Build",
            actions=[
                cpactions.CodeBuildAction(
                    action_name="CodeBuild",
                    project=build_project,
                    input=source_output,
                    outputs=[build_output]
                )
            ]
        )


app = cdk.App()
MyPipelineStack(app, "MyPipelineStack")
app.synth()
