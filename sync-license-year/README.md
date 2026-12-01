# Sync License Year :calendar:

This action replaces the copyright year, or year range, on the first
`Copyright` line of a license file with the current year.

## :rocket: Usage

```yaml
- name: Update license year
  id: license
  uses: alchemaxinc/composite-toolbox/sync-license-year@v1.27.0
  with:
    file: 'LICENSE'
```

## :gear: Inputs

| Input  | Description              | Required | Default       |
| ------ | ------------------------ | -------- | ------------- |
| `file` | Path to the license file | :x:      | `LICENSE`     |
| `year` | Four-digit year to write | :x:      | Current (UTC) |

## :outbox_tray: Outputs

| Output    | Description                              |
| --------- | ---------------------------------------- |
| `updated` | `true` if the file changed, else `false` |
| `year`    | The year that was written                |
