---

### 2. Azure Test Role README
**File:** `roles/azure_test/README.md`

```markdown
# Role: azure_test

This role verifies that the Execution Environment (EE) has the Azure SDK for Python installed and that the Service Principal has permissions to list resources.

## Requirements
- **Collection**: `azure.azcollection`
- **Python Libraries**: `ansible[azure]` (includes `azure-mgmt-resource`)
- **System**: Connectivity to `://azure.com`

## AAP Configuration
In **Automation Controller**, this role requires a credential of type:
*   **Microsoft Azure Resource Manager**

## Role Variables
None. This role uses environment variables (`AZURE_CLIENT_ID`, etc.) injected by the AAP credential.

## Example Playbook
```yaml
- name: Verify Azure
  hosts: localhost
  roles:
    - azure_test