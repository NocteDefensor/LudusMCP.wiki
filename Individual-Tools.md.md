# Individual Tools

This section documents each tool available in the Ludus MCP Server. Tools are organized by category for easy reference.

## Range Configuration Tools

### [write_range_config](tools/write_range_config.md)
Create and save range configuration files from YAML content.

### [read_range_config](tools/read_range_config.md)
Read configuration files from local filesystem or remote URLs.

### [validate_range_config](tools/validate_range_config.md)
Validate range configurations against official Ludus schemas.

### [list_range_configs](tools/list_range_configs.md)
List and analyze available configuration templates.

## Range Operations

### [set_range_config](tools/set_range_config.md)
Apply a configuration to Ludus server for deployment.

### [get_range_config](tools/get_range_config.md)
Retrieve current configuration from Ludus server.

### [deploy_range](tools/deploy_range.md)
Deploy configured ranges to Ludus infrastructure.

### [destroy_range](tools/destroy_range.md)
Remove deployed ranges and clean up resources.

### [get_range_status](tools/get_range_status.md)
Check deployment status and health of ranges.

## User Management

### [list_user_ranges](tools/list_user_ranges.md)
List ranges for specific users or all users.

### [get_user_ranges](tools/get_user_ranges.md)
Get detailed information about user ranges.

### [list_users](tools/list_users.md)
List all users on the Ludus server.

## Schema and Documentation

### [ludus_read_role_collection_schema](tools/ludus_read_role_collection_schema.md)
Read role and collection schemas for configuration building.

### [ludus_list_role_collection_schemas](tools/ludus_list_role_collection_schemas.md)
List available schema files and their metadata.

### [ludus_roles_docs_read](tools/ludus_roles_docs_read.md)
Access documentation for Ludus roles and collections.

### [ludus_networking_docs_read](tools/ludus_networking_docs_read.md)
Read networking configuration documentation.

### [ludus_environment_guides_search](tools/ludus_environment_guides_search.md)
Search environment-specific setup guides.

## System Tools

### [ludus_cli_execute](tools/ludus_cli_execute.md)
Execute raw Ludus CLI commands with safety checks.

### [ludus_help](tools/ludus_help.md)
Get help information for Ludus CLI commands.

### [ludus_power](tools/ludus_power.md)
Manage VM power states (start, stop, reboot).

### [ludus_range_planner](tools/ludus_range_planner.md)
Get intelligent planning assistance for range creation.

## Credential Management

### [get_credential_from_user](tools/get_credential_from_user.md)
Retrieve stored credentials from system keyring.

### [insert_creds_range_config](tools/insert_creds_range_config.md)
Insert credentials into range configurations.

## Testing and Validation

### [ludus_range_config_check_against_plan](tools/ludus_range_config_check_against_plan.md)
Validate configurations against planning requirements.

### [ludus_read_range_config_schema](tools/ludus_read_range_config_schema.md)
Read the official range configuration schema.

## Tool Categories

**Configuration Management**
Tools for creating, reading, and managing range configuration files.

**Range Operations**
Tools for deploying, monitoring, and destroying ranges on Ludus servers.

**Information and Documentation**
Tools for accessing schemas, documentation, and help information.

**System Integration**
Tools for direct CLI access and system-level operations.

**Security and Credentials**
Tools for managing authentication and credential injection.

## Usage Patterns

**Configuration Workflow**
1. Use schema tools to understand available roles
2. Create configurations with write tools
3. Validate before deployment
4. Deploy and monitor status

**Operational Workflow**
1. Check current status
2. Set configurations
3. Deploy ranges
4. Monitor and manage

**Research Workflow**
1. List available schemas and templates
2. Read documentation for specific roles
3. Plan configuration requirements
4. Build and test configurations

Each tool page includes detailed usage examples, parameter descriptions, and common use cases. 