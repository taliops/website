# Deployment Setup

This repository uses GitHub Actions to automatically deploy `index.html` to the hosting environment via SSH whenever changes are pushed to the `main` branch.

## Prerequisites

You need to configure the following GitHub Secrets in your repository settings:

### Required GitHub Secrets

Navigate to: `Settings` → `Secrets and variables` → `Actions` → `New repository secret`

Add the following secrets:

1. **SSH_PRIVATE_KEY**
   - Your SSH private key for authentication
   - Generate a new SSH key pair if needed:
     ```bash
     ssh-keygen -t ed25519 -C "github-deploy" -f ~/.ssh/github_deploy
     ```
   - Add the public key (`github_deploy.pub`) to the server's `~/.ssh/authorized_keys`
   - Copy the private key content:
     ```bash
     cat ~/.ssh/github_deploy
     ```
   - Paste the entire private key (including `-----BEGIN` and `-----END` lines) as the secret value

2. **SSH_HOST**
   - Value: `gbg.taliops.com`

3. **SSH_USERNAME**
   - Value: `odt`

4. **SSH_PORT**
   - Value: `22`

5. **SSH_PATH**
   - Value: `/mnt/nfs/vol/data/www`

## Deployment Process

1. When you push to the `main` branch, GitHub Actions will automatically:
   - Checkout the repository code
   - Set up SSH authentication using the private key
   - Copy `index.html` to the server at `/mnt/nfs/vol/data/www/`
   - Clean up the SSH key from the runner

2. You can monitor deployment status in the "Actions" tab of your GitHub repository

## Manual Deployment

If you need to deploy manually:

```bash
scp -P 22 index.html odt@gbg.taliops.com:/mnt/nfs/vol/data/www/
```

## Troubleshooting

- **Authentication fails**: Ensure the SSH public key is added to the server's `~/.ssh/authorized_keys` for user `odt`
- **Permission denied**: Check that the `odt` user has write permissions to `/mnt/nfs/vol/data/www`
- **Host key verification failed**: The workflow automatically adds the host key, but you can manually add it if needed

## Testing the SSH Connection

Test your SSH connection locally before setting up the secrets:

```bash
ssh -p 22 odt@gbg.taliops.com "ls -la /mnt/nfs/vol/data/www"
```
