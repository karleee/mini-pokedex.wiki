# Backend Routes
## HTML

| HTTP Verb          | Route      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `GET`                      | `/`       | `StaticPagesController#root`      |

## API Endpoints
### `pokemon`
| HTTP Verb          | Route      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `GET`                      | `/api/pokemon`       | returns all pokemon information      |
| `GET`                      | `/api/pokemon/:id`       | returns a single pokemon's information      |