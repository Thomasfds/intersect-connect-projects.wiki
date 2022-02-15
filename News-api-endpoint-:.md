# Is required

* A link in https,
* The content of the articles must comply with the regulations ([see](https://github.com/Thomasfds/intersect-connect-projects/wiki/Regulations))

# Format

The content must be returned in JSON format, respecting this schema, any invalid schema will be denied access to the publication of its application.

```json
"success": true,
"data": [
  {
   "id": "id of news",
   "title": "News title",
   "content": "html content"
  }
]
```