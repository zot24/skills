> Source: https://www.1password.dev/cli/manage-environments/



Manage Environments


# Manage Environments and secrets


## <a href="#requirements" class="anchor-link" aria-label="Navigate to header: Requirements"></a><span id="_R_59deehld74t9_" class="min-w-0 break-words cursor-pointer">Requirements</span>


- <a href="https://1password.com/pricing/password-manager" class="link" target="_blank" rel="noreferrer">Sign up for 1Password</a>
- <a href="/cli/get-started#step-1-install-1password-cli" class="link">Install 1Password CLI</a> version `2.43.0` or later
- Sign in to 1Password CLI with the <a href="/cli/get-started#step-2-turn-on-the-1password-desktop-app-integration" class="link">1Password desktop app integration</a>, or <a href="/service-accounts/use-with-1password-cli#get-started" class="link">authenticate with a service account</a>


## <a href="#manage-environments" class="anchor-link" aria-label="Navigate to header: Manage Environments"></a><span id="_R_d9deehld74t9_" class="cursor-pointer">Manage Environments</span>


### <a href="#create-an-environment" class="anchor-link" aria-label="Navigate to header: Create an Environment"></a><span id="_R_h9deehld74t9_" class="cursor-pointer">Create an Environment</span>


``` shiki
op environment create Staging
```


### <a href="#get-an-environment" class="anchor-link" aria-label="Navigate to header: Get an Environment"></a><span id="_R_p9deehld74t9_" class="cursor-pointer">Get an Environment</span>


``` shiki
op environment get 6ijsqfxvdxlwjcpsx7yrzs3tka
```


### <a href="#list-environments" class="anchor-link" aria-label="Navigate to header: List Environments"></a><span id="_R_119deehld74t9_" class="cursor-pointer">List Environments</span>


``` shiki
op environment list
```


### <a href="#edit-an-environment" class="anchor-link" aria-label="Navigate to header: Edit an Environment"></a><span id="_R_179deehld74t9_" class="cursor-pointer">Edit an Environment</span>


``` shiki
op environment edit 6ijsqfxvdxlwjcpsx7yrzs3tka --name "Staging US"
```


### <a href="#delete-an-environment" class="anchor-link" aria-label="Navigate to header: Delete an Environment"></a><span id="_R_1d9deehld74t9_" class="cursor-pointer">Delete an Environment</span>


``` shiki
op environment delete 6ijsqfxvdxlwjcpsx7yrzs3tka
```


## <a href="#manage-secrets" class="anchor-link" aria-label="Navigate to header: Manage secrets"></a><span id="_R_1n9deehld74t9_" class="cursor-pointer">Manage secrets</span>


### <a href="#create-a-secret" class="anchor-link" aria-label="Navigate to header: Create a secret"></a><span id="_R_1t9deehld74t9_" class="cursor-pointer">Create a secret</span>


``` shiki
op environment secret create DB_HOST --value db.internal.example.com --concealed=false --environment blgexucrwfr2dtsxe2q4uu7dp4
```


``` shiki
echo '{"value": "<value>"}' | op environment secret create API_KEY - --environment blgexucrwfr2dtsxe2q4uu7dp4
```


### <a href="#get-a-secret" class="anchor-link" aria-label="Navigate to header: Get a secret"></a><span id="_R_299deehld74t9_" class="cursor-pointer">Get a secret</span>


``` shiki
op environment secret get API_KEY --environment blgexucrwfr2dtsxe2q4uu7dp4 --reveal
```


### <a href="#list-secrets" class="anchor-link" aria-label="Navigate to header: List secrets"></a><span id="_R_2f9deehld74t9_" class="cursor-pointer">List secrets</span>


``` shiki
op environment secret list blgexucrwfr2dtsxe2q4uu7dp4 --reveal --format=dotenv
```


### <a href="#edit-a-secret" class="anchor-link" aria-label="Navigate to header: Edit a secret"></a><span id="_R_2l9deehld74t9_" class="cursor-pointer">Edit a secret</span>


``` shiki
op environment secret edit API_KEY --name SERVICE_API_KEY --environment blgexucrwfr2dtsxe2q4uu7dp4
```


``` shiki
echo '{"value": "<newValue>"}' | op environment secret edit SERVICE_API_KEY - --environment blgexucrwfr2dtsxe2q4uu7dp4
```


### <a href="#delete-a-secret" class="anchor-link" aria-label="Navigate to header: Delete a secret"></a><span id="_R_319deehld74t9_" class="cursor-pointer">Delete a secret</span>


``` shiki
op environment secret delete SERVICE_API_KEY --environment blgexucrwfr2dtsxe2q4uu7dp4
```


## <a href="#learn-more" class="anchor-link" aria-label="Navigate to header: Learn more"></a><span id="_R_399deehld74t9_" class="cursor-pointer">Learn more</span>

- <a href="/cli/reference/management-commands/environment" class="link"><code>op environment</code> reference documentation</a>
- <a href="/cli/rotate-environment-secret" class="link">Rotate a secret in an Environment</a>
- <a href="/environments/programmatic-access" class="link">Programmatically access 1Password Environments</a>
- <a href="/sdks/environments" class="link">Manage Environments and secrets using 1Password SDKs</a>
- <a href="/environments" class="link">1Password Environments</a>


Was this page helpful?


