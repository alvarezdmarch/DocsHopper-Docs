# Export HTML/CSS
**Nickname:** ExportHTML/CSS  
**Location:** DocsHopper > Export  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABkAAAAYCAYAAAAPtVbGAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAALSSURBVEhLvVbPTxpBFH6H2gYSEsO5PQiJcq9w4KAXmvRGm2w2Cyk/UnqQRSFwbi+EtY1EuXABKZpI7KEKN/gHkHjx0pRqW25c0BYVwqEU4zRvw5Bl+CE20S957OzMe983O/PmDQD3hCkA+HSHhvzwCAAqAPD0JjMYDG/wqdPpXOzYCENe5Jd/vrCfx+ChKIo7wWDwK774fL7y0tJSEgAesI4MkHeoyDsA2KE2PT29HwgEzi4vL0k0Gv2NfWtra/V6vU68Xm9NrVZ/Vvp34ylGihQBgKDNzs6S9fV1cnV1RRCRSETulyRJfu90OnJ7ZmZG7u8axlOMF1lYWCD5fF4mo2BFKLLZLDGbzbcSKXEcRyqVSh9Rs9kkbrdbJnI6nQSXT4lyuUysViuOHyi4BkXMZrM+FAo1W61WL/j6+poUi8U2z/MnALANAB8BYIvjuJNSqfQHxykajQZZXl5uzM/PPxkq4nA4rJlM5iddf0S73SYbGxunNpvthWJ2PQiC8DIWi52hHwXGp9PpE0EQng+IRCKRfXSiM8PPt9lsRKVSSSy5EiqV6r3dbu8tL41HvgERSZL2qFMqlSJGo5Fu5FuWmAGOyxu/u7vbE0G+sSKFQoFYLJZbiSwuLpJcLjdeJBwOZ5WfW6vViMfjIVqtNsqyKqHRaD64XC5SrVb7lgv5BkQEQXi2ubl5jAeMAjcxkUjUnU7nK5YcIQgCH4/HfyljsJ1MJo95nrcMiGDDZDI99vl8DUxFCpzZ0dHRX57nfyhSeJvjuO+Hh4dtNoUxHnm68xgU6eIADxVmlxLsYVROBDHxYexCLiuYLbiRSowqK+h327LSK5B6vZ6srq7K6zxMBPtxHP1ozKQifaVerVbviaJYOz8/7yv1FxcXWEJOcfx/Sv0wTHm93q2VlRX50vL7/d9EUcQkkK/WMegTmej6nZube41Peg1PYL3r917+SNw5/gHIC+D8eGKCvwAAAABJRU5ErkJggg==" alt="Export HTML/CSS Icon" width="24" height="24">

---

## Description
Generates a zero-dependency, static HTML/CSS website for your documentation.

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Plugin Name** | `Text` | item | Name of the plugin to document |
| **Main Description** | `Text` | item | Introductory text for the site index |
| **Output Directory** | `Text` | item | Base folder path (e.g., your local git repository path) |
| **Custom CSS** | `Text` | item | Optional CSS styles |
| **Run Export** | `Boolean` | item | Set to true to generate the site files |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **HTML/CSS Folder** | `Text` | item | HTML/CSS folder |
| **Status** | `Text` | item | Export status message |
