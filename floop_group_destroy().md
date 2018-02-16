## floop_group_destroy(id)
Destroy a floop group.

### Arguments
| Name | Type |       Required      | Description    |
|------|------|:-------------------:|----------------|
| id   | real |  :heavy_check_mark:️ | Floop group id |

### Returns
None

### Usage Example
Create a floop_group and then destroy it.
```gml
var fg = floop_group_create();

floop_group_destroy(fg);
```