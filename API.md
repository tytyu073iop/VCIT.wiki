| Method | Path           | Description                                                          |
| ------ | -------------- | -------------------------------------------------------------------- |
| GET    | `/`            | Instruction page explaining how to use the app.                      |
| GET    | `/:prompt`     | Starts an async render for `prompt`, returns a polling page.         |
| GET    | `/isready/:id` | Returns `{"ready": true                                              |
| GET    | `/site/:id`    | Returns the generated HTML for a site id, or `"no site"` if unknown. |