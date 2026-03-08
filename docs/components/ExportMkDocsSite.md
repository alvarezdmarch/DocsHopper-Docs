# Export MkDocs Site
**Nickname:** ExportMkDocs  
**Location:** DocsHopper > Export  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAALZSURBVEhLvZVdSFphGMdfQxhypgxG0UWEF0EYJkWDIDgXJV3aSS/8ys5F0WHkhRCVRuzKGxHySoJdbg7lDKYulN3sysGGNAbBYNCCtCQSmR9NVmHzGe+hI+f1Y3gx94dHjv/3eZ6fvuf9QOg/iEIIRXoUuDd6hBD6ghDS/ePAPXFv4eND07+Sj46OPkUIPWjyu5GCoigMwD1bAPLh4eGPLMv+SKfT9fHx8WOEUKibkMvlb2dmZr57vd5jhmHetACmpqZsTqfz88nJCYgKhUKgVCoBIdQxZDIZaLVa2Nvbg7u7O6HObreHWwATExOfgsHgdaP7vSwWS0tTMfr7+8FqtcLm5iZR0xZgtVpfchxXKhQKRHKlUgGdTkc07uvrg+npaUilUpDL5WBra4uoaQuw2WyhcrkMDMPUiWwASCaTN4ODg3GEkE+tVr/3eDyl29tbYez8/Lw7gN1uf4UHeZ6vBwIBogDL5XJ9m5+fTx0dHd1IfQzY3t6WWh0BYTFhZWUF8vk8UXR5eQksy5YIEwDOzs7A7XYTnsPh+DsAz/vi4iJRhLW/v38di8V+Sr1sNgsej0dqtQcsLS1FpEnRaBT8fr/UEmQ2m0v4XYnqGrC8vMwTWQCwtrYmTI1UeJVxHFcUv2cyGdjZ2SFyOgFeE1kAcHV1BSaTiZgSrGAw+Csej1fxc9eA2dnZZ4lEolKvk6v04OCg5vP5aoQJAEaj8Rq/q9PTU9jd3W34+EcZDIYXLQD8oNFoaJqmazzPgxTEcZywoaTCq2x1dbUBuLi4wFP6e25uLqBUKh+3BdyrrFAogKZpiEQiAqharbZdVXi/LCwswOTkJAwNDeFdXpb06QwQjwQRFA6HIZFIgNfrbTQvFouwvr4OAwMD0mOkK8Dz5qOYoqh3er0+p9Vqa4eHh7CxsVEZGxv7en9rSXNxraiOgI5SqVRPRkZG8EX0sHmsjQhAT6/Mnl/6PdUfstuSr/rskO0AAAAASUVORK5CYII=" alt="Export MkDocs Site Icon" width="24" height="24">

---

## Description
Extracts component metadata and generates a fully configured MkDocs static website.

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Plugin Name** | `Text` | item | Name of the plugin to document |
| **Main Description** | `Text` | item | Introductory text for the site index |
| **Output Directory** | `Text` | item | Base folder path (e.g., your local git repository path) |
| **Custom Config** | `Text` | item | Optional custom MkDocs configuration YAML |
| **Run Export** | `Boolean` | item | Set to true to generate the site files |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **MkDocs Folder** | `Text` | item | MkDocs folder |
| **Status** | `Text` | item | Export status message |
