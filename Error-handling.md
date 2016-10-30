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
    debug: "Please check your internet connection"
  },
  "your-errorCode-here": {  // format: <3 digit http-like error status>-<3 digit iterator> 
    message: "REQUIRED",    // what is the cause of the error
    debug: "optional"       // what the user can do to fix/workaround the error
  }
};
```