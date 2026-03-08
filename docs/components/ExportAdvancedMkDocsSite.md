# Export Advanced MkDocs Site
**Nickname:** AdvExportMkDocs  
**Location:** DocsHopper > Export  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABkAAAAZCAYAAADE6YVjAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAPrSURBVEhLrVZbSCNXGD4rFl+jBkIrUh8KBV8sVBT7oJFoEkW8gGCqvvhSTa3gQ6MhaCJJTExKJIKOG2NevNZIEV1B8KEQGUWQ1pWI1jXrJdtuvVYTLZrNJn85Z83sZJIVWfvBlzn5/pn/O/+5zBmE/gfMzMx8Mz4+/j3mwsLCl9w4xicIoaePYVtb21+Hh4ewtbUFCoXiOSeO86MkhJAXIST+WKrV6vVwOAw+nw+MRuM0K4bz4vzkZ4tbnkAgyODz+Z9y9XgwGo2/AgD4/X6w2+0/IYT4d8R5Y00SEhJ+yM3N/d1sNvsKCwt3EEIKhNCP91GpVHoilSgUilcmk+lQKBTaY0xSU1M/k0gkYwaDIXB7e4s7Buvr65CWlgYIoSi2traC0+lkODc3R+4PBAIwPT1NODU1FcZsb2/fY0yysrJ+cTgcAXI3Cx0dHZCYmBhlYrVaubfFAFeG2dPT84Ixyc/Pp2pray9xyWyEQiEoKCj4YCW41w+uRCgUDh4dHUFVVdXbKBcA2N3dhYyMDD9C6BUmn8//p6GhIXh9fU3iOp2OXPHELy8vk3ZxcbEtZk6wCQ7abLa3DoeD7UFAUdTr9PR0cWlp6RxN0++y30Gv15MrNllbWyPtuCYikegpDuJxrKmpISuFDaxnZ2f7Ir1n48EmRUVFtshDx8fHeNjeZ7nD6upqWK1WX3J1rVYLXq8Xtre37zcRi8V29oPDw8N46NgSgVwu929sbLxha2azGdxuN+zs7MDV1RXR4ppIpdIoEwyZTAYXFxdRGl5t5eXll8FgkNFUKhUsLi7C6Ogo7O3tES2uSUlJScxsn56eQmVlZczeWVlZCWk0GmbYIqvr4ODgfhORSGTHveRiZGTkzeDg4A1Xb2xs9LvdblLOg00yMzO/qqurW6FpOsZJJpOFzs/PozTcobKysjAeNrYJft1TFPV3Xl5ec4zJu9cjepKSkvKHVCoFmqaZhGdnZ1BRUcH8N5lMgPcSRVFgsVhgaGiI6CcnJ9Dd3R2yWCyvrVar12AwBHU63TOuCQaNXx3JyckgkUhgaWmJJBgbG4O+vj7SnpycZAy5wPuJ3dZqtb990CRCHo8HYrEYXC4X1NfXk8XQ29sLm5ubDD0eD0l6c3MTpWNqNBp8UsaYfMs9L/CZIhAIRkUi0Z85OTm3AwMD/8rlck9TU9PPzc3NDqVSeY57vb+/D52dna7Z2dkyzOrqau/ExER2PJP78CQpKekLHo/3OVvU6/XPcSV44p1O53esUNTEP+qM7+rqehmpxGAwWFkx5ox/9NeKSqU6i5i0tLS4OHHytfJo9Pf3a8xm8zOTyTQ/Pz//NTf+HxY7wAOL4Ia3AAAAAElFTkSuQmCC" alt="Export Advanced MkDocs Site Icon" width="24" height="24">

---

## Description
Extracts component metadata and generates a customized MkDocs static website.

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Plugin Name** | `Text` | item | Name of the plugin |
| **Main Description** | `Text` | item | Introductory text |
| **Output Directory** | `Text` | item | Base folder path |
| **Custom Config** | `Text` | item | Optional custom MkDocs YAML |
| **Homepage Sections** | `Generic Data` | list | List of custom sections from the HomeSec component |
| **Run Export** | `Boolean` | item | Set to true to generate |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **MkDocs Folder** | `Text` | item | MkDocs folder path |
| **Status** | `Text` | item | Export status message |
