# get_range_status

## What It Does

Executes `ludus range list` command through the CLI wrapper (which is an alias for `ludus range status` in the Ludus CLI). Builds command arguments by adding `--user <username>` when specified for admin operations, then uses secure command execution through `executeCommand('range', args)`. Handles connection routing automatically: uses WireGuard VPN for regular user operations and SSH tunnel for admin operations or when WireGuard unavailable. Parses CLI output to extract VM states, deployment progress, configuration details, and error conditions. Returns structured data including range ID, VM information with individual states, deployment timestamps, and any failure details from the Ludus server.

## How the LLM Uses It

The LLM uses this tool to:
- Check current deployment status before operations
- Monitor deployment progress during range creation
- Diagnose deployment issues and failures
- Provide status updates to users
- Determine if ranges are ready for use or need attention

Key behaviors:
- Always checks status before destructive operations
- Interprets VM states and deployment conditions
- Identifies failed deployments and suggests troubleshooting
- Reports on range readiness and connectivity
- Handles both user and admin status queries

## Natural Language Triggers

**Status check requests:**
- "What's the status of my range?"
- "How is my deployment going?"
- "Is my range ready to use?"

**Deployment monitoring:**
- "Check if my SCCM lab is done deploying"
- "Show me the current state of my VMs"
- "Is the deployment still running?"

**Troubleshooting queries:**
- "Why did my deployment fail?"
- "Which VMs are having problems?"
- "What's wrong with my range?"

**Admin operations:**
- "Check the status of TestUser's range"
- "What's the deployment status for user Bob?"
- "Show me all range statuses" 