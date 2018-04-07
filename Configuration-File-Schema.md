Alternatively, configuration options can be read from an `abogado.json` file located in the package root directory.  

## `abogado.json` Schema

| Property     |   Type    | Description                                                                                                                     |
| :----------- | :-------: | :------------------------------------------------------------------------------------------------------------------------------ |
| `outputPath` | `string`  | Path to write a report summarizing the audit after processing is complete.                                                      |
| `policy`     | `object`  | Policy for evaluating packages. Contains names of licenses and/or packages to allow/prohibit.                                   |
| `verbose`    | `boolean` | Indicates if verbose logging should be written to the host. Includes additional details during the various steps of processing. |

|

## `policy` Schema

| Property |   Type   | Description                                                                                                               |
| :------- | :------: | :------------------------------------------------------------------------------------------------------------------------ |
| `allow`  | `object` | Rules that define allowed dependencies. Treated as a whitelist; only the specified licenses/packages are permitted.       |
| `deny`   | `object` | Rules that define prohibited dependencies. Treated as a blacklist; all but the specified licenses/packages are permitted. |

## `allow`/`deny` Schema

| Property   |    Type    | Description                                                          |
| :--------- | :--------: | :------------------------------------------------------------------- |
| `licenses` | `string[]` | List of license types. Can be literal identifiers or RegEx patterns. |
| `packages` | `string[]` | List of package names. Can be literal identifiers or RegEx patterns. |


