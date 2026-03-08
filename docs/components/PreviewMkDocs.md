# Preview MkDocs
**Nickname:** PreviewDocs  
**Location:** DocsHopper > Preview  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABkAAAAZCAYAAADE6YVjAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAOySURBVEhLtZZNSGNXFMf/Wu1IrMGA4sLvKqISEEQEERdVkPoNiotG6ygvvicJWQgFYYRYdSO4cBsEobvgzoVoGmNa2lK6qRQrRcWRRl1U68cQI84Y4ynnju81741OM0L/cJK88849v9xz77nvAU/TpwDmAPwMYBPAPgA/gC8BfGIMZqUC8CRo3wB4mZSURE1NTTQ9PU1er5cWFxdpZGSEioqKCMANgB/jxnB+PANwAKD5P+w5gKO6ujoKBoN0d3dHS0tLNDg4SLOzs3R0dETRaJRmZmbIZDIx7FeOv88vPv4wTs9sNtcA+Oj+shrAX4qiUCwWE4CNjQ3iGXV0dFBNTQ01NjbS7e2tuLe/v09VVVUMugaQzQl0EIvF8nVzc/O2x+O5tlqt3wGYAfBalmWRQDWXyyVKxtDj42NOSLu7u9r909NTKiwsZL9Pg5SXl9f19PT4vF5vlINYc3NzlJaWJhJkZ2drZWLjElksFgoEAjQ+Pi7ibm5utPtTU1M80zsAn2sQq9W6x3WNFwe3trYKCFtqaqoAsz8cDlN7e7vwZWRk0OrqqvBvb29Td3c3x78G8KduTXp7e3/o6up6paMQiVKUlZVpIDZefI/HQxcXF6JcDORS2e12SklJEeuRmZnpul+GfyF2u/3blZWVq4mJiVsjaGFhIZaenv43gEPeMWaz+Q3voOTkZLH4DObv2tpamp+fp83NTcrPz+94BzI8POznhJIkRQ8ODowc/pe/lZSUfGaz2X4JhUJi0XiW6+vrYgOcnZ1psVtbWw9DZFle44DLy0tRa6POz8+pvr4+rG6KeA0NDemuH4UoihJQg5aXl8ntdusGsiYnJyN+v//a6E8YIsvyenwg9wU3lVGdnZ2vIpGIzpcwxOFwBOMDOVFbW1u8S4jBTqfzIt73IZDvdZFE5PP5uNGiRr/b7Y4EAgGtbAlDJEnSzUSVw+F4s7e3Z3QT99TV1ZX4nTCkoaHh+ejo6O/GrudELS0tMZ2TiBisKIrw80ms6uTkhP/Yy6ysrLJ3IG+PRzwrKCgI9ff30+HhoTZwbW2NxsbGtGtV7ON7DGFoX18fFRcXc8Nm3Od7EML6iTs4Ly9PDAqFQiKh0+kUR4dR3IiVlZWUk5OjHjs8XtX7Iarl5uaSzWajnZ0dcViq4m6XJEl9GsZbQpAvAHxlsLHS0tKV6urq8MDAwLXL5TquqKgIAnjxQCyPV/Uo5H362GQyVT32svCAdJBEnvFPMc4rIB/ytvIUE28r/7v+Aa3cUhVrGHVYAAAAAElFTkSuQmCC" alt="Preview MkDocs Icon" width="24" height="24">

---

## Description
Launches a local MkDocs server, opens your browser, and provides an option to install dependencies.

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **MkDocs Folder** | `Text` | item | The root directory of your MkDocs site (where mkdocs.yml is located) |
| **Launch Server** | `Boolean` | item | Set to true to start the server and open the browser |
| **Install MkDocs** | `Boolean` | item | Run this if 'mkdocs' is not recognized. Installs mkdocs-material via pip. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Status** | `Text` | item | Connection status or errors |
