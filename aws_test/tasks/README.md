# Role: aws_test

This role verifies that the Execution Environment (EE) has the correct AWS SDKs (`boto3`, `botocore`) installed and that the provided credentials can successfully authenticate with AWS.

## Requirements
- **Collection**: `amazon.aws`
- **Python Libraries**: `boto3`, `botocore`
- **System**: Connectivity to AWS STS (Security Token Service)

## AAP Configuration
In **Automation Controller**, this role requires a credential of type:
*   **Amazon Web Services**

## Role Variables
None. This role uses environment variables injected by the AAP credential.

## Example Playbook
```yaml
- name: Verify AWS
  hosts: localhost
  roles:
    - aws_test
