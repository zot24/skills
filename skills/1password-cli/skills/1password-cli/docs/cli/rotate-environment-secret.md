> Source: https://www.1password.dev/cli/rotate-environment-secret/



Manage Environments


# Rotate a secret in an Environment


## <a href="#requirements" class="anchor-link" aria-label="Navigate to header: Requirements"></a><span id="_R_59deehld74t9_" class="min-w-0 break-words cursor-pointer">Requirements</span>


- <a href="https://1password.com/pricing/password-manager" class="link" target="_blank" rel="noreferrer">Sign up for 1Password</a>
- <a href="/cli/get-started#step-1-install-1password-cli" class="link">Install 1Password CLI</a> version `2.43.0` or later
- An <a href="/environments#create-an-environment" class="link">Environment</a> that contains the <a href="/environments#add-secrets-to-an-environment" class="link">secret</a> you want to rotate

## <a href="#step-1-create-a-service-account-with-write-access-to-the-environment" class="anchor-link" aria-label="Navigate to header: Step 1: Create a service account with write access to the Environment"></a><span id="_R_b9deehld74t9_" class="cursor-pointer">Step 1: Create a service account with write access to the Environment</span>


1.  Use the <a href="https://start.1password.com/developer-tools/infrastructure-secrets/serviceaccount/?source=dev-portal" class="link" target="_blank" rel="noreferrer">service account creation wizard</a> on 1Password.com.
2.  Give your service account a name. For example, `Secret Rotation Service Account`.
3.  Choose the `Production` Environment and give the service account write access. This can’t be changed later.
4.  Select **Create Account**, then select **Save in 1Password** to save the service account token in your 1Password account.

## <a href="#step-2-export-your-service-account-token" class="anchor-link" aria-label="Navigate to header: Step 2: Export your service account token"></a><span id="_R_j9deehld74t9_" class="cursor-pointer">Step 2: Export your service account token</span>


- <div id="bash%2C-zsh%2C-sh">

  <div class="flex text-sm items-center gap-1.5 leading-6 font-semibold whitespace-nowrap pt-3 pb-2.5 -mb-px max-w-max border-b text-primary dark:text-primary-light border-current" component-part="tab-button" active="true" testid="tab-Bash, Zsh, sh">

  Bash, Zsh, sh

  </div>

  </div>

- <div id="fish">

  <div class="flex text-sm items-center gap-1.5 leading-6 font-semibold whitespace-nowrap pt-3 pb-2.5 -mb-px max-w-max border-b text-gray-900 border-transparent hover:border-gray-300 dark:text-gray-200 dark:hover:border-gray-700" component-part="tab-button" active="false" testid="tab-fish">

  fish

  </div>

  </div>

- <div id="powershell">

  <div class="flex text-sm items-center gap-1.5 leading-6 font-semibold whitespace-nowrap pt-3 pb-2.5 -mb-px max-w-max border-b text-gray-900 border-transparent hover:border-gray-300 dark:text-gray-200 dark:hover:border-gray-700" component-part="tab-button" active="false" testid="tab-PowerShell">

  PowerShell

  </div>

  </div>


``` shiki
export OP_SERVICE_ACCOUNT_TOKEN=<your-token>
```


``` shiki
set -x OP_SERVICE_ACCOUNT_TOKEN <your-token>
```


``` shiki
$Env:OP_SERVICE_ACCOUNT_TOKEN = <your-token>
```


## <a href="#step-3-write-the-rotation-script" class="anchor-link" aria-label="Navigate to header: Step 3: Write the rotation script"></a><span id="_R_p9deehld74t9_" class="cursor-pointer">Step 3: Write the rotation script</span>


``` shiki
#!/usr/bin/env bash
set -euo pipefail

ENVIRONMENT_ID="blgexucrwfr2dtsxe2q4uu7dp4"  # Replace with your Environment's ID
SECRET_NAME="API_KEY"

update_provider() {
  # TODO: Replace with the API call that sets the new credential at your provider.
  :
}

# Generate a new value
NEW_VALUE="$(openssl rand -base64 32)"

# Update the credential at your provider
update_provider "$NEW_VALUE"

# Store the new value in the Environment
printf '{"value": "%s"}' "$NEW_VALUE" | op environment secret edit "$SECRET_NAME" - --environment "$ENVIRONMENT_ID" > /dev/null

echo "Rotated $SECRET_NAME in Environment $ENVIRONMENT_ID"
```


``` shiki
op environment secret get API_KEY --environment blgexucrwfr2dtsxe2q4uu7dp4
```


## <a href="#step-4-run-the-script-on-a-schedule" class="anchor-link" aria-label="Navigate to header: Step 4: Run the script on a schedule"></a><span id="_R_179deehld74t9_" class="cursor-pointer">Step 4: Run the script on a schedule</span>


``` shiki
0 2 * * * OP_SERVICE_ACCOUNT_TOKEN=<your-token> /path/to/rotate.sh
```


## <a href="#learn-more" class="anchor-link" aria-label="Navigate to header: Learn more"></a><span id="_R_1d9deehld74t9_" class="cursor-pointer">Learn more</span>

- <a href="/cli/manage-environments" class="link">Manage Environments and secrets</a>
- <a href="/cli/reference/management-commands/environment" class="link"><code>op environment</code> reference documentation</a>
- <a href="/sdks/tutorials/rotate-environment-secret" class="link">Tutorial: Rotate a secret in a 1Password Environment on a schedule</a> with 1Password SDKs
- <a href="/environments/programmatic-access" class="link">Programmatically access 1Password Environments</a>
- <a href="/get-started/secure-deployment" class="link">Workflow: Secure your deployments</a>


Was this page helpful?


