# Export DocsHopper
**Nickname:** ExportDocs  
**Location:** DocsHopper > Export  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABkAAAAYCAYAAAAPtVbGAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAKASURBVEhLvZZBaBpREIbnYovHWrykHrx5SyHFgmjAg8SLN0mIIGqJpwUv8SI0QiD05iEVZVGoRhSLLIJQWFAwikq9pGmrrmygBIpEzEEqEmxsMVOeVDFGWyXRgX/Z2Z2Zj/fmvbcLsCQTAMD7BYrUh8cA8A0AXixApC6p37+Uxof3QEbqToQ4ASB8D5H8gU2FFAAA76GPACABgCcLg2xsbNSz2WzTbrfnFgbR6XR1RMTDw8P0PJDPAPBuRKEx/9PcEJFI9GVvbw+3trbQYDBgKBRqud3usl6v1+3u7sZisdh3mqa/mkwmA4kXCoVvzGYzBoNBPDg4QLVa3f4vRCwWV87PzzGZTGKpVMJisXhNkuLx+AXP871yuXxFfI/Hw5GNZrVauW63i+12G09OTohuZoY0Gg1UKBS4urqaqNVq2Ol0cGdnJ7K+vm7hef5XLpf7AQDPGYZpE4BWq0WpVIp+v//nzJBEIjGY57enp6edarXak0gkLwHgKcuylxzH9VZWVl7xPH+TzWZRIBD04202W3NmiM/nG0BchUKhlc/nWwAgBYBHDMPUCFSlUr2u1+tI0/Sw8Xq9vjEzxOv13oJkMpkmADwbhYjFYkulUukdHx8PIf8cCUVRtMvlSsrl8osxSDmTyXRTqdT131M1GA6HrziOuwEA9ujoqNtqtXB7extlMhlGIpHpPSEPyUuNRtMcg2A6nUaWZYd+IBDAarXav9/c3OwvCrLCzs7OMBqN/ib+RAhFUR8CgUBFqVReOp1ONBqNo1OAFEUNfYvFgg6HY+iTWALe39/HtbW1htfr5Um9O5BBTybs+HlF8gc2FbKUo/4h7RZk4Z/fpfxILNz+AJ6dWk9rhvIvAAAAAElFTkSuQmCC" alt="Export DocsHopper Icon" width="24" height="24">

---

## Description
Extracts component metadata and exports it as structured Markdown documentation.

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Plugin Name** | `Text` | item | Name of the plugin to document (e.g., 'Kangaroo2') |
| **Main Description** | `Text` | item | Introductory text for the README.md |
| **Output Directory** | `Text` | item | Base folder path to save the documentation |
| **Run Export** | `Boolean` | item | Set to true to generate files |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Status** | `Text` | item | Export status message |
