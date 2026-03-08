# DocsHopper Documentation

DocsHopper is a utility Grasshopper plugin that extracts component metadata directly from your loaded Grasshopper assemblies and generates static documentation websites. Whether you need a lightweight vanilla HTML page or a fully customized MkDocs Material site deployed to GitHub Pages, DocsHopper handles the entire pipeline within the Grasshopper canvas. 

## Key features

- Metadata Extraction: Automatically reads component names, categories, descriptions, and inputs/outputs from any loaded .gha assembly.

- Multiple Export Formats: Export your documentation as zero-dependency HTML/CSS, structured Markdown, raw JSON, or a complete MkDocs site.

- Advanced Customization: Inject custom CSS, MkDocs YAML configurations, and build rich homepage sections with text and screenshots natively in Grasshopper.

- Live Previewing: Spin up local Python servers for MkDocs or instantly open HTML exports in your default browser.

- One-Click Deployment: Automatically generate GitHub Actions .yml files to push your documentation straight to GitHub Pages.

- Embedded Templates: Right-click the Templates component to instantly drop pre-wired documentation setups onto your canvas.

![Key features](images/docshopper_img.png)

## Installation

DocsHopper is available via the Rhino Package Manager (YAK):

- Open Rhino.

- Type _PackageManager in the command line.

- Search for DocsHopper.

- Click Install and restart Rhino.



## Components by Subcategory
### Customize
| Name | Description |
|---|---|
| <img src="images/CustomMKDocs_icon.png" width="24" height="24" align="absmiddle"> [Custom MKDocs](components/CustomMKDocs.md) | Generates custom YAML configuration settings for the MkDocs Material theme. |
| <img src="images/CreateHomepageSection_icon.png" width="24" height="24" align="absmiddle"> [Create Homepage Section](components/CreateHomepageSection.md) | Creates a custom text/image section for the Advanced MkDocs homepage. |
| <img src="images/CustomCSS_icon.png" width="24" height="24" align="absmiddle"> [Custom CSS](components/CustomCSS.md) | Creates a custom CSS style string for the HTML documentation. |

### Deploy
| Name | Description |
|---|---|
| <img src="images/DeployMkDocs_icon.png" width="24" height="24" align="absmiddle"> [Deploy MkDocs](components/DeployMkDocs.md) | Creates a .yml file and pushes the repo to GitHub to trigger GitHub Pages. |

### Export
| Name | Description |
|---|---|
| <img src="images/ExportJSON_icon.png" width="24" height="24" align="absmiddle"> [Export JSON](components/ExportJSON.md) | Serializes component metadata and Base64 icons into a single headless .json file. |
| <img src="images/ExportMkDocsSite_icon.png" width="24" height="24" align="absmiddle"> [Export MkDocs Site](components/ExportMkDocsSite.md) | Extracts component metadata and generates a fully configured MkDocs static website. |
| <img src="images/ExportDocsHopper_icon.png" width="24" height="24" align="absmiddle"> [Export DocsHopper](components/ExportDocsHopper.md) | Extracts component metadata and exports it as structured Markdown documentation. |
| <img src="images/ExportAdvancedHTMLCSS_icon.png" width="24" height="24" align="absmiddle"> [Export Advanced HTML/CSS](components/ExportAdvancedHTMLCSS.md) | Extracts component metadata and generates a customized HTML/CSS static website. |
| <img src="images/ExportAdvancedMkDocsSite_icon.png" width="24" height="24" align="absmiddle"> [Export Advanced MkDocs Site](components/ExportAdvancedMkDocsSite.md) | Extracts component metadata and generates a customized MkDocs static website. |
| <img src="images/ExportHTMLCSS_icon.png" width="24" height="24" align="absmiddle"> [Export HTML/CSS](components/ExportHTMLCSS.md) | Generates a zero-dependency, static HTML/CSS website for your documentation. |

### Preview
| Name | Description |
|---|---|
| <img src="images/PreviewMkDocs_icon.png" width="24" height="24" align="absmiddle"> [Preview MkDocs](components/PreviewMkDocs.md) | Launches a local MkDocs server, opens your browser, and provides an option to install dependencies. |
| <img src="images/PreviewHTML_icon.png" width="24" height="24" align="absmiddle"> [Preview HTML](components/PreviewHTML.md) | Opens the generated HTML documentation in your default web browser. |

### Util
| Name | Description |
|---|---|
| <img src="images/DocsHopperTemplates_icon.png" width="24" height="24" align="absmiddle"> [DocsHopper Templates](components/DocsHopperTemplates.md) | Right-click this component to insert pre-made documentation templates onto your canvas. |
| <img src="images/PluginReader_icon.png" width="24" height="24" align="absmiddle"> [Plugin Reader](components/PluginReader.md) | Reads all the plugin information available. |

