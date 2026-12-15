> Source: https://www.1password.dev/cli/reference/management-commands/environment/



Management commands


# environment


### <a href="#subcommands" class="anchor-link" aria-label="Navigate to header: Subcommands"></a><span id="_R_79deehld74t9_" class="min-w-0 break-words cursor-pointer">Subcommands</span>


|  | Environments | <a href="#environment-secret" class="link">Secrets</a> |
|----|----|----|
| **Create** | <a href="#environment-create" class="link"><code>environment create</code></a> | <a href="#environment-secret-create" class="link"><code>environment secret create</code></a> |
| **Get** | <a href="#environment-get" class="link"><code>environment get</code></a> | <a href="#environment-secret-get" class="link"><code>environment secret get</code></a> |
| **List** | <a href="#environment-list" class="link"><code>environment list</code></a> | <a href="#environment-secret-list" class="link"><code>environment secret list</code></a> |
| **Edit** | <a href="#environment-edit" class="link"><code>environment edit</code></a> | <a href="#environment-secret-edit" class="link"><code>environment secret edit</code></a> |
| **Delete** | <a href="#environment-delete" class="link"><code>environment delete</code></a> | <a href="#environment-secret-delete" class="link"><code>environment secret delete</code></a> |


## <a href="#environment-create" class="anchor-link" aria-label="Navigate to header: environment create"></a><span id="_R_d9deehld74t9_" class="cursor-pointer">environment create</span>


``` shiki
op environment create { <environmentName> | - } [flags]
```


### <a href="#environment-create-flags" class="anchor-link" aria-label="Navigate to header: Flags"></a><span id="_R_r9deehld74t9_" class="min-w-0 break-words cursor-pointer">Flags</span>


``` shiki
--format string   Format the output. Can be human-readable, json,
                  or csv. Can also be set with the OP_FORMAT
                  environment variable. (default "human-readable")
```


### <a href="#environment-create-examples" class="anchor-link" aria-label="Navigate to header: Examples"></a><span id="_R_v9deehld74t9_" class="min-w-0 break-words cursor-pointer">Examples</span>


``` shiki
op environment create Staging
```


``` shiki
op environment create Staging --format=json
```


``` shiki
echo '{"name": "Staging"}' | op environment create -
```


## <a href="#environment-get" class="anchor-link" aria-label="Navigate to header: environment get"></a><span id="_R_1d9deehld74t9_" class="cursor-pointer">environment get</span>


``` shiki
op environment get { <environmentID> | <environmentName> | - } [flags]
```


### <a href="#environment-get-flags" class="anchor-link" aria-label="Navigate to header: Flags"></a><span id="_R_1r9deehld74t9_" class="min-w-0 break-words cursor-pointer">Flags</span>


``` shiki
--format string   Format the output. Can be human-readable, json,
                  or csv. Can also be set with the OP_FORMAT
                  environment variable. (default "human-readable")
```


### <a href="#environment-get-examples" class="anchor-link" aria-label="Navigate to header: Examples"></a><span id="_R_1v9deehld74t9_" class="min-w-0 break-words cursor-pointer">Examples</span>


``` shiki
op environment get 6ijsqfxvdxlwjcpsx7yrzs3tka
```


``` shiki
op environment get Staging
```


``` shiki
op environment get 6ijsqfxvdxlwjcpsx7yrzs3tka --format=json
```


``` shiki
echo '{"id": "6ijsqfxvdxlwjcpsx7yrzs3tka"}' | op environment get -
```


## <a href="#environment-list" class="anchor-link" aria-label="Navigate to header: environment list"></a><span id="_R_2h9deehld74t9_" class="cursor-pointer">environment list</span>


``` shiki
op environment list [flags]
```


### <a href="#environment-list-flags" class="anchor-link" aria-label="Navigate to header: Flags"></a><span id="_R_2p9deehld74t9_" class="min-w-0 break-words cursor-pointer">Flags</span>


``` shiki
--format string   Format the output. Can be human-readable, json,
                  or csv. Can also be set with the OP_FORMAT
                  environment variable. (default "human-readable")
```


### <a href="#environment-list-examples" class="anchor-link" aria-label="Navigate to header: Examples"></a><span id="_R_2t9deehld74t9_" class="min-w-0 break-words cursor-pointer">Examples</span>


``` shiki
op environment list
```


``` shiki
op environment list --format=json
```


## <a href="#environment-edit" class="anchor-link" aria-label="Navigate to header: environment edit"></a><span id="_R_379deehld74t9_" class="cursor-pointer">environment edit</span>


``` shiki
op environment edit { <environmentID> | <environmentName> | - } [flags]
```


### <a href="#environment-edit-flags" class="anchor-link" aria-label="Navigate to header: Flags"></a><span id="_R_3l9deehld74t9_" class="min-w-0 break-words cursor-pointer">Flags</span>


``` shiki
--format string   Format the output. Can be human-readable, json,
                  or csv. Can also be set with the OP_FORMAT
                  environment variable. (default "human-readable")
--name string     Change the Environment's name.
```


### <a href="#environment-edit-examples" class="anchor-link" aria-label="Navigate to header: Examples"></a><span id="_R_3p9deehld74t9_" class="min-w-0 break-words cursor-pointer">Examples</span>


``` shiki
op environment edit 6ijsqfxvdxlwjcpsx7yrzs3tka --name "Staging US"
```


``` shiki
op environment edit Staging --name "Staging US"
```


``` shiki
op environment edit 6ijsqfxvdxlwjcpsx7yrzs3tka --name "Staging US" --format=json
```


``` shiki
op environment get 6ijsqfxvdxlwjcpsx7yrzs3tka --format=json | op environment edit - --name "Staging US"
```


## <a href="#environment-delete" class="anchor-link" aria-label="Navigate to header: environment delete"></a><span id="_R_4b9deehld74t9_" class="cursor-pointer">environment delete</span>


``` shiki
op environment delete { <environmentID> | <environmentName> | - } [flags]
```


### <a href="#environment-delete-examples" class="anchor-link" aria-label="Navigate to header: Examples"></a><span id="_R_4p9deehld74t9_" class="min-w-0 break-words cursor-pointer">Examples</span>


``` shiki
op environment delete 6ijsqfxvdxlwjcpsx7yrzs3tka
```


``` shiki
op environment delete Staging
```


``` shiki
op environment get 6ijsqfxvdxlwjcpsx7yrzs3tka --format=json | op environment delete -
```


## <a href="#environment-secret" class="anchor-link" aria-label="Navigate to header: environment secret"></a><span id="_R_579deehld74t9_" class="cursor-pointer">environment secret</span>


### <a href="#environment-secret-subcommands" class="anchor-link" aria-label="Navigate to header: Subcommands"></a><span id="_R_5b9deehld74t9_" class="min-w-0 break-words cursor-pointer">Subcommands</span>

- <a href="#environment-secret-create" class="link">environment secret create</a>: Create a secret in a 1Password Environment
- <a href="#environment-secret-get" class="link">environment secret get</a>: Get a secret from a 1Password Environment
- <a href="#environment-secret-list" class="link">environment secret list</a>: List the secrets in a 1Password Environment
- <a href="#environment-secret-edit" class="link">environment secret edit</a>: Edit a secret in a 1Password Environment
- <a href="#environment-secret-delete" class="link">environment secret delete</a>: Delete a secret from a 1Password Environment

## <a href="#environment-secret-create" class="anchor-link" aria-label="Navigate to header: environment secret create"></a><span id="_R_5f9deehld74t9_" class="cursor-pointer">environment secret create</span>


``` shiki
op environment secret create <secretName> [ - ] [flags]
```


### <a href="#environment-secret-create-flags" class="anchor-link" aria-label="Navigate to header: Flags"></a><span id="_R_5r9deehld74t9_" class="min-w-0 break-words cursor-pointer">Flags</span>


``` shiki
--concealed            Conceal the secret's value. (default true)
--environment string   Create the secret in this 1Password Environment,
                       specified by ID or name.
--format string        Format the output. Can be human-readable, json,
                       csv, or dotenv. Can also be set with the
                       OP_FORMAT environment variable.
                       (default "human-readable")
--reveal               Show the secret's value in the output, even when
                       concealed.
--value string         Set the secret's value.
```


### <a href="#environment-secret-create-examples" class="anchor-link" aria-label="Navigate to header: Examples"></a><span id="_R_619deehld74t9_" class="min-w-0 break-words cursor-pointer">Examples</span>


``` shiki
op environment secret create API_KEY --value <value> --environment 6ijsqfxvdxlwjcpsx7yrzs3tka
```


``` shiki
op environment secret create LOG_LEVEL --value debug --concealed=false --environment 6ijsqfxvdxlwjcpsx7yrzs3tka
```


``` shiki
echo '{"value": "<value>"}' | op environment secret create API_KEY - --environment 6ijsqfxvdxlwjcpsx7yrzs3tka --reveal
```


``` shiki
op environment secret create API_KEY --value <value> --environment 6ijsqfxvdxlwjcpsx7yrzs3tka --reveal --format=dotenv
```


## <a href="#environment-secret-get" class="anchor-link" aria-label="Navigate to header: environment secret get"></a><span id="_R_6j9deehld74t9_" class="cursor-pointer">environment secret get</span>


``` shiki
op environment secret get { <secretName> | - } [flags]
```


### <a href="#environment-secret-get-flags" class="anchor-link" aria-label="Navigate to header: Flags"></a><span id="_R_6v9deehld74t9_" class="min-w-0 break-words cursor-pointer">Flags</span>


``` shiki
--environment string   Get the secret from this 1Password Environment,
                       specified by ID or name.
--format string        Format the output. Can be human-readable, json,
                       csv, or dotenv. Can also be set with the
                       OP_FORMAT environment variable.
                       (default "human-readable")
--reveal               Show the secret's value in the output, even when
                       concealed.
```


### <a href="#environment-secret-get-examples" class="anchor-link" aria-label="Navigate to header: Examples"></a><span id="_R_739deehld74t9_" class="min-w-0 break-words cursor-pointer">Examples</span>


``` shiki
op environment secret get API_KEY --environment 6ijsqfxvdxlwjcpsx7yrzs3tka
```


``` shiki
op environment secret get API_KEY --environment Staging
```


``` shiki
op environment secret get API_KEY --environment 6ijsqfxvdxlwjcpsx7yrzs3tka --reveal
```


``` shiki
op environment secret get API_KEY --environment 6ijsqfxvdxlwjcpsx7yrzs3tka --reveal --format=dotenv
```


``` shiki
echo '{"name": "API_KEY"}' | op environment secret get --environment 6ijsqfxvdxlwjcpsx7yrzs3tka -
```


## <a href="#environment-secret-list" class="anchor-link" aria-label="Navigate to header: environment secret list"></a><span id="_R_7p9deehld74t9_" class="cursor-pointer">environment secret list</span>


``` shiki
op environment secret list { <environmentID> | <environmentName> | - } [flags]
```


### <a href="#environment-secret-list-flags" class="anchor-link" aria-label="Navigate to header: Flags"></a><span id="_R_879deehld74t9_" class="min-w-0 break-words cursor-pointer">Flags</span>


``` shiki
--format string   Format the output. Can be human-readable, json, csv,
                  or dotenv. Can also be set with the OP_FORMAT
                  environment variable. (default "human-readable")
--reveal          Show the secrets' values in the output, even when
                  concealed.
```


### <a href="#environment-secret-list-examples" class="anchor-link" aria-label="Navigate to header: Examples"></a><span id="_R_8b9deehld74t9_" class="min-w-0 break-words cursor-pointer">Examples</span>


``` shiki
op environment secret list 6ijsqfxvdxlwjcpsx7yrzs3tka
```


``` shiki
op environment secret list 6ijsqfxvdxlwjcpsx7yrzs3tka --reveal
```


``` shiki
op environment secret list 6ijsqfxvdxlwjcpsx7yrzs3tka --reveal --format=dotenv
```


``` shiki
op environment get 6ijsqfxvdxlwjcpsx7yrzs3tka --format=json | op environment secret list -
```


## <a href="#environment-secret-edit" class="anchor-link" aria-label="Navigate to header: environment secret edit"></a><span id="_R_8t9deehld74t9_" class="cursor-pointer">environment secret edit</span>


``` shiki
op environment secret edit <secretName> [ - ] [flags]
```


### <a href="#environment-secret-edit-flags" class="anchor-link" aria-label="Navigate to header: Flags"></a><span id="_R_999deehld74t9_" class="min-w-0 break-words cursor-pointer">Flags</span>


``` shiki
--concealed            Conceal the secret's value. (default true)
--environment string   Edit the secret in this 1Password Environment,
                       specified by ID or name.
--format string        Format the output. Can be human-readable, json,
                       csv, or dotenv. Can also be set with the
                       OP_FORMAT environment variable.
                       (default "human-readable")
--name string          Rename the secret to this name.
--reveal               Show the secret's value in the output, even when
                       concealed.
--value string         Set the secret's value.
```


### <a href="#environment-secret-edit-examples" class="anchor-link" aria-label="Navigate to header: Examples"></a><span id="_R_9f9deehld74t9_" class="min-w-0 break-words cursor-pointer">Examples</span>


``` shiki
op environment secret edit API_KEY --name SERVICE_API_KEY --environment 6ijsqfxvdxlwjcpsx7yrzs3tka
```


``` shiki
echo '{"value": "<newValue>"}' | op environment secret edit API_KEY - --environment 6ijsqfxvdxlwjcpsx7yrzs3tka --reveal
```


``` shiki
op environment secret edit LOG_LEVEL --name APP_LOG_LEVEL --value debug --concealed=false --environment 6ijsqfxvdxlwjcpsx7yrzs3tka
```


## <a href="#environment-secret-delete" class="anchor-link" aria-label="Navigate to header: environment secret delete"></a><span id="_R_9t9deehld74t9_" class="cursor-pointer">environment secret delete</span>


``` shiki
op environment secret delete <secretName> [flags]
```


### <a href="#environment-secret-delete-flags" class="anchor-link" aria-label="Navigate to header: Flags"></a><span id="_R_a99deehld74t9_" class="min-w-0 break-words cursor-pointer">Flags</span>


``` shiki
--environment string   Delete the secret from this 1Password
                       Environment, specified by ID or name.
```


### <a href="#environment-secret-delete-examples" class="anchor-link" aria-label="Navigate to header: Examples"></a><span id="_R_ad9deehld74t9_" class="min-w-0 break-words cursor-pointer">Examples</span>


``` shiki
op environment secret delete API_TOKEN --environment 6ijsqfxvdxlwjcpsx7yrzs3tka
```


``` shiki
op environment secret delete API_TOKEN --environment Staging
```


Was this page helpful?


