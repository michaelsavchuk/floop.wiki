These are the macros created by floop. They can be found under the included `FLOOP_README` script.

## Macros you can edit if you want
| Name                         | Default Value | Description                                                                              |                                       |
|------------------------------|---------------|------------------------------------------------------------------------------------------|---------------------------------------|
| `FLOOP_DEFAULT_BACK`         | 1             | Default Overshoot for the `eases.back_*` [[eases                                         | Included Enum]] if no value was given |
| `FLOOP_DEFAULT_P_MULTIPLIER` | 0.3           | Default period multiplier (multiplied by the duration) for the `eases.elastic_*` [[eases | Included Enum]] if no value was given |

## Macros you shouldn't edit
| Name                | Current Value | Description                                                                                                                 |                  |
|---------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------|------------------|
| `FLOOP_ALL`         | `""`          | key used internally for the list of tweens, as well as a special replacement for 'key' arguments for functions that use it. |                  |
| `FLOOP_TOTAL_EASES` | 31            | Total number of eases in the [[eases enum                                                                                   | Included Enum]]. |
