# Sync License Year :calendar:

This action replaces the copyright year, or year range, in a license file with
the current year. By default it matches `Copyright (c) <year>`, in any case for
`c`, with or without `(c)` or `©`. Use `pattern` to match other text.

## :rocket: Usage

```yaml
- name: Update license year
  id: license
  uses: alchemaxinc/composite-toolbox/sync-license-year@v1.28.1
  with:
    file: 'LICENSE'
```

Match custom text. The first capture group is the part that gets replaced:

```yaml
- uses: alchemaxinc/composite-toolbox/sync-license-year@v1.28.1
  with:
    file: 'NOTICE'
    pattern: '^Copyright \(C\) (\d{4}) Alchemax'
```

## :gear: Inputs

| Input     | Description                                                   | Required | Default                      |
| --------- | ------------------------------------------------------------- | -------- | ---------------------------- |
| `file`    | Path to the license file                                      | :x:      | `LICENSE`                    |
| `pattern` | Perl regex. Its first capture group holds the year to replace | :x:      | `Copyright (c) <year>` match |
| `year`    | Four-digit year to write                                      | :x:      | Current (UTC)                |

## :outbox_tray: Outputs

| Output    | Description                              |
| --------- | ---------------------------------------- |
| `updated` | `true` if the file changed, else `false` |
| `year`    | The year that was written                |
