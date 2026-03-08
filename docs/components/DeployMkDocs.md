# Deploy MkDocs
**Nickname:** DeployMkD  
**Location:** DocsHopper > Deploy  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAZCAYAAAArK+5dAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAM6SURBVEhLvZZfSFNRHMd/FRIqjcqniU/lS3vYnvRBfdCBIig6DHSbs8QnHxSxpk19UBwiEyeIEwcpiGaUSiN8KAgTx2bNYMPQjRw0ScNNMqew0rntF7/L7mXuj+2h9YXffTi/c76fc8499/wuwH9QBgDoUxTkDbcAwAEA4n8c5EnezONj9LIidF0ulz9Wq9WGoaGhtzqdzjgwMPBGLpd3AsDt6M4RIs+4gFYAUAJAh0QieT86Ouo+ODgIhUIhjIyjoyOcn58/rq+v/wQAT8JjaCyrhAAvAGBtbS16PB78m7xeLzY3NyOPx8PwWFaJAY2NjXhychLtlVCBQAD7+vowPT39OMInPqCsrOyMZkXb0N7ejr29vbiwsIB7e3u4tbWFFosFnU4nOhwOVKlUSJPx+/1MyGQy/6WAgoKCu7Ozs0Ga1eHhIYpEIlq2CwA+5+bmfs3MzPwCAHYej7ednZ3tpFxWVhba7XZmJRsbGyGFQvEgIUCpVD4/Pz9nOq+trWFaWhoB7kfMKlqUQ5PJxIyhVavV6tfhXCxgbGzsA3UijY+Pk3lSgP7+fg4wNTVlB4Cr8QA8g8HwnQW0tLQkDZBKpRxgfX3dBwD3YgA5OTn5m5ubARagUCiSBlRUVHAAq9X6CwAEMQAA4C8vL/9gAV1dXUkDJBIJBzCbzXRU78QDXJment5mAXq9PmnA4OAgB1hcXPwGADfiAWBkZMTMAuhbkMlkBJBGu7LKyMh4WFNTg263mwNoNJp34XQsoKGh4dHu7i6dBJycnGQgPT09Z6WlpfsAYAMAazhsJSUl+1qt1n96esqYk3w+HzY1NWkSAgDgWkdHR2BnZwcLCwtRq9Uy14DRaEQ+n89uGRMGg4EzZjU8PBwUiUQ3LwOAQCDw2Ww2XF1dRaFQiNXV1SgWiy+YU8zNzV0wd7lcmJeXRyeIVXwAXXbFxcW4srKCS0tL2N3djZWVlTGAiYkJzpy2taqqitqTuk2ZelBUVPRsZmbmMBgM0jv5CQBUYOjOZ0Kn03lo+0wm0++6ujoL1Y9k6wGn8vJyoUqletna2vqCjnFkrq2t7WlnZ+crsVicH9keoQuAlNbklP9VpFR/AIBTx6zbJkN2AAAAAElFTkSuQmCC" alt="Deploy MkDocs Icon" width="24" height="24">

---

## Description
Creates a .yml file and pushes the repo to GitHub to trigger GitHub Pages.

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Documentation Directory** | `Text` | item | Generated documentation folder path (Git repository root). |
| **Run Deploy** | `Boolean` | item | Set to true to generate the action and push to GitHub |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Status** | `Text` | item | Deployment status message |
