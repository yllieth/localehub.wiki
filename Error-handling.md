A quick note about error handling.

# Request errors

**Handle the error**
```typescript
  import { ErrorService } from '../+services/error.service';
  ...

  constructor(private errorService: ErrorService) {}

  this.projectsService.getProjectList()
    .then(projectsList => this.projectsList = projectsList)
    .catch(error => this.errorService.handleHttpError('404-001', error));
```

**Define the error**

Add error definition in the `ERRORS` object contained in `app/+models/application-error.ts`

```typescript
const ERRORS = {
  "404-001": {
    message: "Unable to fetch the list of projects",
    debug: "Please check your internet connection",
    redirections: [
      { name: 'List of projects', route: '/projects' }
    ],
    refresh: false
  }
};
```

The `ERRORS` is composed by:
- keys: `<3 digit http-like error status>`-`<3 digit iterator>`
- values: objects formatted as below

| Property       | Required     | type    | Default | description                                              |
|----------------|--------------|---------|---------|----------------------------------------------------------|
| `message`      | **Required** | string  |         | what is the cause of the error                           |
| `debug`        | *Optional*   | string  |         | what the user can do to fix/workaround the error         |
| `redirections` | *Optional*   | array   | []      | a list of object(s) used to create links and navigate through the app from the error page |
| `refresh`      | *Optional*   | boolean | false   | **COMING SOON** Adds a link (like a redirection) to return to the previous page |
