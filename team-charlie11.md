# TEAMCHARLI-11: Implementation Research

## Overview

This spike breaks down the remaining Golden Path work into implementation
tickets based on the agreed architecture and project requirements.

The main areas covered are:

- Developer onboarding and repository provisioning
- CI/CD and GitOps integration
- Onboarding reliability and failure recovery
- API, SQS and worker integration
- End-to-end processing verification

The research also establishes dependencies, priorities and implementation
order.

All estimates are proposed and subject to team refinement and capacity
checks. No implementation is included in this spike.

## References

- [Project requirements](https://github.com/codercohq/golden-path)
- [Architecture decisions](https://github.com/yassinsuleiman/golden-path/blob/main/decisions.md)

## Developer onboarding

The proposed front door uses GitHub Actions with the `workflow_dispatch`
trigger, allowing developers to request a new service without manually
creating repositories or configuring pipelines.

### Inputs

- Service name
- Programming language (Python or Go)
- Service type (web service or queue worker)
- Owning team
- Service description

Inputs must be validated before any resources are created.

### Generated outputs

Each successful onboarding request should produce a GitHub repository
containing:

- Starter application code
- Dockerfile
- Versioned reusable CI workflow references
- Service-specific configuration

Templates should follow a consistent repository structure across all
supported languages and service types.

### Work breakdown

| Ticket | Responsibility |
| --- | --- |
| ONB-01 | Validate service onboarding inputs |
| ONB-02 | Create standardised service templates |
| ONB-03 | Automate repository provisioning |
| ONB-04 | Connect the components through GitHub Actions |

Input validation and template creation are separated from repository
provisioning so that each component can be developed and tested
independently.

The onboarding workflow brings these components together without
duplicating their functionality.

### Technical references

- [GitHub Actions workflow inputs](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#onworkflow_dispatchinputs)
- [GitHub REST API for repositories](https://docs.github.com/en/rest/repos/repos)
- [Reusable workflows](https://docs.github.com/en/actions/sharing-automations/reusing-workflows)

## CI/CD and GitOps integration

Once a service repository has been provisioned, the reusable CI workflow
should build, scan and publish its container image to Amazon ECR.

Following a successful build, the pipeline updates the development
configuration in the GitOps repository using the published image digest.
Argo CD discovers the service configuration and reconciles the deployment.

### Deployment flow

Service repository → GitHub Actions → Amazon ECR → GitOps repository → Argo CD → EKS

Failed builds or security checks must not trigger deployment updates.

### Production promotion

Production deployments should use the same image digest that was
verified in development. The image should not be rebuilt during
promotion.

Production configuration changes must follow the agreed approval process.

### Work breakdown

| Ticket | Responsibility |
| --- | --- |
| INT-01 | Integrate onboarded services with reusable CI workflows |
| INT-02 | Automate the handoff from CI to GitOps |
| INT-03 | Implement image promotion from development to production |

These tickets separate image publication, deployment configuration
and production promotion.

The integration depends on the reusable CI workflows, ECR, shared
Helm chart, GitOps repository structure and Argo CD ApplicationSets
being available.

### Verification

- Generated repositories successfully trigger the CI pipeline.
- Container images pass the required security checks.
- Images are published to ECR.
- Argo CD deploys the expected image digest.
- Production uses the same image digest verified in development.

### Technical references

- [Reusable GitHub Actions workflows](https://docs.github.com/en/actions/sharing-automations/reusing-workflows)
- [Argo CD CI automation](https://argo-cd.readthedocs.io/en/stable/user-guide/ci_automation/)
- [Argo CD ApplicationSet Git generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Git/)
- [Kubernetes container images and digests](https://kubernetes.io/docs/concepts/containers/images/)

## Onboarding reliability and failure recovery

The onboarding workflow involves multiple operations across GitHub,
AWS and the deployment platform. A failure at any stage should not
require the entire process to start again.

Amazon S3 is the proposed storage mechanism for onboarding request
state and completed steps.

### Checkpointing

Each onboarding request should have a unique identifier and a
persistent record of its progress.

The checkpoint should record:

- Request identifier and service metadata
- Completed onboarding steps
- Current request status
- Failure details
- References to provisioned resources

The workflow should update the checkpoint as each operation completes.

### Idempotency and recovery

Repeating an onboarding request must not create duplicate repositories
or deployment configurations.

Before executing an operation, the workflow should check whether it
has already completed successfully.

Failed requests should resume from the appropriate incomplete step.
Concurrent execution of the same request should also be prevented.

### Status reporting

Developers should be able to determine whether their onboarding
request is in progress, completed or failed.

Failure information should provide enough detail to identify the
failed operation and support troubleshooting.

### Work breakdown

| Ticket | Responsibility |
| --- | --- |
| INT-04 | Implement checkpointing, status reporting and failure recovery |

These capabilities are grouped into one ticket because they rely on
the same persistent request state and workflow execution logic.

### Verification

- Simulate a failure during repository provisioning.
- Retry the request and verify recovery.
- Confirm completed operations are not unnecessarily repeated.
- Confirm duplicate resources are not created.
- Verify reported statuses reflect actual workflow progress.

### Technical references

- [Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
- [Amazon S3 conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html)
- [GitHub Actions concurrency](https://docs.github.com/en/actions/using-jobs/using-concurrency)

## API, SQS and worker integration

The API and worker communicate asynchronously through Amazon SQS.
The API publishes click events to the queue, allowing the worker
to process them independently of the original request.

### Processing flow

API → SQS → Worker → Processing result

The API and worker should use environment-specific queue
configuration to maintain separation between development and
production.

Both services should authenticate through EKS Pod Identity,
with permissions restricted to their respective SQS operations.

The API requires permission to publish messages, while the worker
requires permission to receive and delete messages following
successful processing.

### Failure handling

Messages should only be deleted after successful processing.

Failed messages should become available for retry following the
visibility timeout. Messages that exceed the configured retry
limit should be moved to a dead-letter queue where configured.

The worker should account for duplicate message delivery.

### Work breakdown

| Ticket | Responsibility |
| --- | --- |
| SQS-01 | Integrate the API and worker with SQS |
| SQS-02 | Automate end-to-end processing verification |

API publication and worker consumption are grouped into one
ticket because they form a single messaging integration.

End-to-end verification is separated because it provides a
repeatable test of the complete processing flow.

### Verification

- Trigger a click event through the API.
- Confirm the event reaches the correct SQS queue.
- Confirm the worker receives and processes the event.
- Verify the expected processing result.
- Confirm successful messages are removed from the queue.
- Verify retry and failure behaviour.
- Confirm the test fails if processing exceeds the defined timeout.

Verification should be repeatable without manual AWS console checks.

### Technical references

- [Amazon SQS standard queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html)
- [SQS visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
- [SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)

## Implementation backlog

| Ticket | Responsibility | Priority | Points |
| --- | --- | --- | --- |
| ONB-01 | Service request validation | High | 4 |
| ONB-02 | Standardised service templates | High | 3 |
| ONB-03 | Automated repository provisioning | High | 5 |
| ONB-04 | Developer onboarding workflow | High | 3 |
| INT-01 | Onboarding to CI/CD integration | High | 3 |
| INT-02 | CI to GitOps handoff | High | 3 |
| INT-03 | Development to production promotion | Medium | 3 |
| INT-04 | Checkpointing and failure recovery | High | 5 |
| SQS-01 | API and worker integration with SQS | High | 5 |
| SQS-02 | End-to-end processing verification | High | 3 |

### Implementation order

- ONB-01 and ONB-02 → ONB-03 → ONB-04
- ONB-04 → INT-01 → INT-02
- INT-02 → INT-03
- INT-02 → INT-04
- SQS-01 → SQS-02

The SQS workstream can progress in parallel with developer onboarding
and CI/CD integration, subject to infrastructure readiness.

Priorities and blocking relationships are recorded in Plane.
Each ticket contains its own acceptance criteria, dependencies
and proposed estimate.

Related tasks have been grouped together to avoid unnecessary
ticket fragmentation.

## Outcome

The research and work breakdown have produced 10 implementation
tickets covering the remaining work identified within this spike.

The tickets are ready for team refinement and capacity checks
before being allocated to a sprint.

No implementation work was undertaken as part of this spike.