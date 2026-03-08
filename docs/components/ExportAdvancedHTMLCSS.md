# Export Advanced HTML/CSS
**Nickname:** AdvExportHTML/CSS  
**Location:** DocsHopper > Export  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABkAAAAZCAYAAADE6YVjAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAPjSURBVEhLrVZdSCNXFL4WpBVZpOKDDwYhL33SB9unPoloRdlHH2wM1QgKmWQMSCcTEowxauI/wooWRBHiD0nKSlyLIFjYIlZqbX1wM6CJPyP7oLutqKjEmJxy7nam4yRuXdwPvtyZe+493z055947hHwEzM/Pfz0zM8Mgl5aWvlDbEZmEkB8eQ6vV+vrw8BDC4TBwHLelsqN/8ikhRCSEfPN/zMnJacA2Oztbr+x3Op1/JpNJODs7A6/XG1TY0C/6pz9hdXgqZDQ2NnbV19fTcTqd7lVDQ4NdMnq93p8BAM7Pz2F8fLxfMQ/HpxX5lhDyvYK2urq6rWg0ejs4OHiEfdgKghCrra39nRDC22y2iBRJW1vbksLXvSKrhBBAZmVlQXNzM52McLvdtN9qtUIwGKQMBAKwsLBA7bFYjL4Hg8EE0u/3J3me37tXRKPRQEdHB8TjcepAKTI6Oir3qYERKZ97enp20oqUlJTA9PT0nckInuepCMdxciTID43kk6qqqtdra2uyY1zN5eUl2O32m8LCwmNCyFFBQcExz/Mx7Ef73NwcHYuJ5zjuAgvlX38pOck2mUwLoij+Fy8A1n7cbDb/SAh5Isf6Dk/MZvNzQRDifr9fFlleXk4ajUYc/1mKCMuyc9LKEIlEAiYmJqC0tPQXlXMlMsrKylaHhoZkkY2NDdqaTKbpFBG32/0cB6LI6ekpMAwDeXl5mINnas8qPLNYLCCKIgiCQEUQ6O+9Ili2mZmZNMkPEamuroampibo7u6Gi4uLh4lglbhcLtBqtQ8SaWlpwVyAz+eDvb29+0UYhvHhplPWeSgUgsrKyt8U1aJGRkVFxa8DAwN0/MHBARVBPyzL+lJEsDUajf5IJJKQVd5NvLVYLD8VFRV9rvSu1WpzWJYN7e7uJiYnJ2WR9fV1rC6/0q9ShK6svLz8aGVlRRbByK6ursDpdMr7RKPRHOO+wX60K0VaW1v/ft8+kbBaXFyMp+mdvw6BZxYWA+58LG+JU1NT1H5ycoLJjw8PD4tIj8cT7+zsfJFWBB3l5+eDw+GAm5sbWUQ6u9IdORLUZ5fb7d68VwSJZWwwGOi+QUgi/f39sL29LTMSiVD79fX1nX5ke3s73pQpIur7hNfpdH/s7OzEpftkbGzszebm5q3D4YgyDDNls9n+wlXv7+/jffIyFAo9RdbU1Iizs7NfpRNJhwyDweDS6/Wv8EWv14fxXUpwV1fXFkaCiQ8EAs2KeXcS/6A7Pjc39zvlXS/R5XJFpUg8Hs9wujv+0V8rdrv9rSTCsuxLlZ1+rTwaIyMj7X19fS96e3sXFxcXv1Tb/wFyJNxsi/31pAAAAABJRU5ErkJggg==" alt="Export Advanced HTML/CSS Icon" width="24" height="24">

---

## Description
Extracts component metadata and generates a customized HTML/CSS static website.

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Plugin Name** | `Text` | item | Name of the plugin |
| **Main Description** | `Text` | item | Introductory text |
| **Output Directory** | `Text` | item | Base folder path |
| **Custom CSS** | `Text` | item | Optional custom CSS string |
| **Homepage Sections** | `Generic Data` | list | List of custom sections from the HomeSec component |
| **Run Export** | `Boolean` | item | Set to true to generate |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **HTML/CSS Folder** | `Text` | item | HTML/CSS folder |
| **Status** | `Text` | item | Export status message |
