> Source: https://www.1password.dev/cli/reference/commands/inject/



General commands


# inject


``` shiki
op inject [flags]
```


### <a href="#flags" class="anchor-link" aria-label="Navigate to header: Flags"></a><span id="_R_59deehld74t9_" class="min-w-0 break-words cursor-pointer">Flags</span>


``` shiki
    --file-mode filemode   Set filemode for the output file. It is ignored without the --out-file flag. (default 0600)
-f, --force                Do not prompt for confirmation.
-i, --in-file string       The filename of a template file to inject.
    --no-warning           Don't print a warning when a secret value could change the structure of the output file. Can also be set with the OP_INJECT_NO_WARNING environment variable.
-o, --out-file string      Write the injected template to a file instead of stdout.
    --strict               Exit with an error if a secret value could change the structure of the output file.
```


- Isn’t valid UTF-8
- Contains a control character, U+2028, or U+2029
- Contains a quotation mark, apostrophe, backslash, dollar sign, backtick, or less-than sign
- Starts with a left brace, left bracket, ampersand, asterisk, or exclamation mark, after any leading spaces
- Is a hyphen or question mark, or starts with one followed by a space, after any leading spaces
- Contains a colon followed by a space, or ends with a colon


- A shell command
- A connection string or URL
- An INI file that uses interpolation
- A YAML list or map in brackets or braces


### <a href="#examples" class="anchor-link" aria-label="Navigate to header: Examples"></a><span id="_R_t9deehld74t9_" class="min-w-0 break-words cursor-pointer">Examples</span>


``` shiki
echo "db_password: {{ op://app-prod/db/password }}" | op inject
db_password: fX6nWkhANeyGE27SQGhYQ
```


``` shiki
cat config.yml.tpl
db_password: {{ op://app-prod/db/password }}
```


``` shiki
op inject -i config.yml.tpl -o config.yml && cat config.yml
db_password: fX6nWkhANeyGE27SQGhYQ
```


``` shiki
echo "db_url: postgres://{{ op://lcl/db/user }}:{{ op://lcl/db/pw }}@{{ op://lcl/db/host }}:{{ op://lcl/db/port }}/{{ op://my-app-prd/db/db }}" | op inject
db_url: postgres://admin:admin@127.0.0.1:5432/my-app"
```


``` shiki
echo "db_password: op://$env/db/password" | env=prod op inject
db_password: fX6nWkhANeyGE27SQGhYQ
```


Was this page helpful?


