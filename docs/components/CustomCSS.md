# Custom CSS
**Nickname:** CustomCSS  
**Location:** DocsHopper > Customize  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABkAAAAZCAYAAADE6YVjAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAOLSURBVEhLtZZfSFNRHMfPbbPdc+5qJVYiDGFvBQoKvVvoRIJ6CmyOdILCNi+ySicaolvUkw/hS6A+aVQShVn55EuEQUb00qTNgcx66EHE/21z+8XvsHs5+5d7sB/8ODvn/M73c/78zj0j5D+YSVGuUsbCMmP3tLYyQsiT43JJkp7LjP6hCgPulN7kYEJIjBBiP8otFksHloqiOHP70I0njfdlRn+YTKbXGkRmNKxBQuJyC5jU2dn5oL29ncc5HI7vHR0dg2IAY+waVVicizMakhl7LDOaPknpDezPhdwihOBeaj7Q1tb2LRqNHo6Nja1jG5YrKyvx1tbWL4QQv8FomJIZPdS3CFeg0K+SJK1m9PMgHwkhgE4phe7ubtja2gK0QCDA24PBIK9vbGyA3W7XhQVPUEqvZ3SLQ6xWK4yOjkIymeSChSALCwtgOXsmC4BblAGgFYfU19fDzMyMLq6Z3+/nkL6+Pni/8D4PwMwKGAwGUasg5ERLS8uvpaUlXTidTsPe3h4MDg4mqqurfxNC1s9fuLCpnDJnAU6fscDDRw+hsbERz00qBlG8Xu+bWCyWFmcfCoWSPT09Lwkhp3gwY3Y9iwTA/Pw8j49Goym3243xch5EVdVnOGOcOVoqlYKpqSloaGj4kJkVmuT2eH4GgkFxFek7d+/o47Dc3t4Gr9c7kwcJBAKvtKDNzU3weDxQUVGBZzCuEUyKcmV5eRnCkQjfGsyiE0bj28rKSvD5fLCzs6PDUO+fEEzbsrIyfsgi5OKli/O7u7uAIN9dX4wx1pLp5/FdXV2lQ+LxOIyMjIDNZtMhlNIqmdGNurq6p5TSy8LhjmO6DwwMwMHBwb8hHo9nGi+dFoQ2NzcHzc3Nn1HQbDafw6+HtqqMSU1NTZ9mZ2ezzgR1VFWdzoNg6Xa7X6yurqZ0CgCsra0d9vb2vqupqTkrqttsNouqqnORSCQrHsejjqgrQvjMMM8XFxf1QTiz/f19GB4e1u+J1Wr9jfcG28WV47ij7olmH2tra2FiYiJLAK2/v58nA5ZiH/6enJwEHJf5LGlWHIJCmJZDQ0OQSCR0sdxvFxr2Y1xVVZWWjaVDtLR0uVz83hSCYDv2C+leMiT3PfE7HI6v4XA4Kb4nWMd27M+Jx/GaFYUUMsnlco04nc7vWHE6nSGsCwdczLIgJb3x5eXlt8W3vgRHXQ451n8rBRz1/7/9BR2BCVrcFiIeAAAAAElFTkSuQmCC" alt="Custom CSS Icon" width="24" height="24">

---

## Description
Creates a custom CSS style string for the HTML documentation.

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Primary Color** | `Colour` | item | Main accent color (links, headers). Default: RBG(217, 76, 26). |
| **Background Color** | `Colour` | item | Site background color. Default: RBG(248, 250, 252). |
| **Text Color** | `Colour` | item | Main text color. Default: RBG(30, 41, 59). |
| **Border Color** | `Colour` | item | Table and divider border color. Default: RBG(226, 232, 240). |
| **Font Family** | `Text` | item | CSS Font family stack |
| **Max Width** | `Integer` | item | Maximum width of the container in pixels |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **CSS String** | `Text` | item | The generated CSS string. Plug this into the HTML Exporter. |
