# Custom MKDocs
**Nickname:** CustomMkDocs  
**Location:** DocsHopper > Customize  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABkAAAAZCAYAAADE6YVjAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAM9SURBVEhLtZZdSBRRFMfPsubO3NG1BUHMDxRFVBYC6cUHpRIW/AgfRCEVU2edpRErIVjUWCPBHn3KfNlne+tBEU2ziN58CZLKdRX8QFBBwo9M/Dhxxr3bzuyObKR/OLBz7jn/39wL98wCXIFsknRXZCwgMPaU564BwMhlhcVieSMw8bcoMdRCFOs1MACsAoDrfyMhMeGZwMQFm832lkMEJgY45Fvkdkl2u/0WAFiNeTMxxqpFiR2FjBcFJrwSmHiWKIq1tK6DOByO5y6X68fIyMih0+n8AAB0rheGNcHqF5h4Ej4iiSGTpCWLxRIM+Z9DCgsLS+vq6iZHR0ePz87OkDQ0NERnigBgGlarNWzMIznFjg6HYyD08n8hTqczuL6+rplzEayqqirK+CKA/XoKDr8exqysrHtRkPr6+k+1tbU/dRRE3NzcxIKCgiiAzWZDliRFAcbHx3F+fj42xO12T01MTBz09/efGEF+v/9UkqRtAFijSE9P/yUlJ0UBxsbGtHpTSEdHxzsqkGX5eHV11chBt9v9JS8v70757fLvZBgJICAHkEwhiqJMU8He3h7W1NRE+mva2dnB0tLS3Z7eHnwxMKDbgcvl0tWaQjwezwwvonP1+Xy6RlJ7e/vh3NwcBhYXcfDlYPiI2tradHWmEEVR3kcWKoqCy8vLkSl8qKq4v7+PBKLdTE1Nafm4IaqqzkYWkll1dXX4eWNjA29kZuCjJ4+xoaFhl98l0r9APuoqEXFychL7+vqO6ff29jYeHBxoeZ/Ptz8zM3PI6+KGyLKs2wmXqqpHwWDQmEa6UxwaN6SsrOxBd3f3V+OtJ6PKyspTXRIRCezxeLR8a2trOL+1tUUvtpSamloQBTkfj2DLzs5eaW5uxrW1tXDj9PQ0er3e8DMX5WiNIARtamrC3NxcurDJIb+YENJnGhuZmZla08rKimbY2dmJgUDAyMGKigosLi7GtLQ0PnKon+tiCI+MjAxsbGzEhYUFbVhy0UyTZRlzcnKMcy0uyH3j9wIAvPn5+RMlJSW7LS0th11dXZtFRUWzANAbo5b6uUwhFymRMXYTAJKMCybSQS7lGx8jyFeDXOq/lRhB/levP9nYnD1b9qX+AAAAAElFTkSuQmCC" alt="Custom MKDocs Icon" width="24" height="24">

---

## Description
Generates custom YAML configuration settings for the MkDocs Material theme.

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Theme Scheme** | `Text` | item | Use 'default' for Light mode, or 'slate' for Dark mode |
| **Primary Color** | `Text` | item | Primary theme color (e.g., indigo, blue, teal, deep orange) |
| **Accent Color** | `Text` | item | Accent theme color (e.g., light blue, amber, pink) |
| **Repo URL** | `Text` | item | URL to your GitHub repository (adds a top-right GitHub icon) |
| **Site Author** | `Text` | item | Name of the plugin author |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **YAML Config** | `Text` | item | The generated YAML string. Plug this into the MkDocs Exporter. |
