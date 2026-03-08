# Export JSON
**Nickname:** ExportJSON  
**Location:** DocsHopper > Export  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABkAAAAYCAYAAAAPtVbGAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAMjSURBVEhLvVZNSBtBFJ6DJUfxVloSEALiD0jMCqJRpFDEWoigLbnk0IggSk4RxDUTKB7ECA1CCDVQaqnUCB5Ej/4krRFlRZGe2yoV0VTRBDFNVJzyDa5M1sTmog9e4M18P7s7b9+GkAeKR4SQyXtM6BMdIeQHIcSszdLSUntzc7O3vb193Gq1Dol7qNva2j42NTUNlZSUvCGESFr+tS70+c938dYkSdJ7PJ5viqKcnpycsIuLCzY6OhoWMaixfnx8zLa2tpKU0q8mk+mJiLnWzWpCOzs7d8/Pz9nV1RW7vLxk8Xic9fX1/SGEfFYTNdaxDxzwHR0du+ALWjlNoiMjI0yNnp4eVlVVxfR6PSOE3CRqs9nMuru7b7Berxd7UUErt0kgEOAkXF19fX2GuDYbGhr440SMjY1hbUXQymmyNjU1xUmJRIJfrVZYTJPJxB8nYnZ2FmuKoJXTZH1hYYGTDg4OWHl5+TYh5EOuNBqNP/f29jheURSYbApa2U1qa2u3j46OOCkcDjOdTucTSLeisLDQH41GOf7w8BCPd0fYzjSx2+0vnE7neCgUSnMGY8zlcuHKxG7JFm6n06lS2MzMTEqW5Um73f7ylgmldBIgtGMqlWJut5sZDAaYuLWqmnAD19/fz3ngIyilX+40SafTbHBwkBUXF+dlAhzw4IGPHBgYwEjJNLHZbM9dLten6enplHrrvb29+TwuCpwaExMTf7u6uoI2m+3ZLROVYbFYdnCAiKWlJRz8uwxJTaAxIpEIx8diMVZTU/NL2M5uUlBQsLmxscFJ+/v7rKys7M4Wrqio2EGrI+bn53Hn6/81wcs0NzfHSfm8jJIkcRwiFAphbU3QymmyEgwGOQkHibGhFRYT+xg/CL/fj7X8Zpc4IHGodXV1zGg0Zoijxrp46MPDw3mbUIfD8VtsR/S/LMsxcdSjVt8LddQ7HI68Rz2prq5+LMvy4urq6ikO/+zsjPl8voiIQZ1MJnlHLS8vxymli5WVlU9FjNYk6+e3qKjotcVika1Wa6ClpeWtuIe6tbX1fWNjo8dgMLzScrWf3wf5I3Hv8Q9JjL4UevYIjgAAAABJRU5ErkJggg==" alt="Export JSON Icon" width="24" height="24">

---

## Description
Serializes component metadata and Base64 icons into a single headless .json file.

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Plugin Name** | `Text` | item | Name of the plugin to document |
| **Main Description** | `Text` | item | Introductory text for the site index |
| **Output Directory** | `Text` | item | Base folder path (e.g., your local git repository path) |
| **Run Export** | `Boolean` | item | Set to true to generate the site files |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **JSON Folder** | `Text` | item | JSON folder |
| **Status** | `Text` | item | Export status message |
