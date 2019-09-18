The permissions system for SaltyCrackersBot (SCB) attempts to be simple, however whether it succeeds is an exercise left up to the reader.

## Configuration
### Custom Permission Levels

Custom permission levels can be added to SCB through the configuration JSON file, as objectss in a top level array titled "permissions". Permission hierarchy is determined based on positions within the array, with 0 being the highest and generally used for Administrator roles. 

| Object Entry | Type | Description |
| - | - | - |
| Name | String | Name of permission, e.g.: `Moderator`. Does not need to match the name of the role(s) |
| Role | Array | List of roles that have that permission level |

**Example**:

```javascript
"permissions" : [
        {
            "name" : "Administrator",
            "role" : ["623464209132552193"]
        },
        {
            "name" : "Moderator",
            "role" : ["623464284793470986"]
        },
        {
            "name" : "Regular",
            "role" : ["623464425562832917"]
        }
]
```

### Magic Permissions
SCB also has some built-in permission levels for certain situations where a role isn't necessary to identify the user, such as a `Server Owner`, or someone without roles.

| Level | Index | Description |
| - | - | - |
| Server Owner | -2 | Owner of the server the bot is on. |
| Everyone     | 100 | Used for commands that should be accessible to anyone |

