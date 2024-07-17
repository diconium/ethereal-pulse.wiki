#### Database
- **MongoDB**: Hosted on an Azure Cosmos DB for MongoDB account (RU).

#### Web Application
- **Framework**: Remix
- **Hosting**: Deployed on Azure Container Apps

#### Server
- **Framework**: Nest.js
- **Hosting**: Deployed on Azure Container Apps

### Deployment Strategy

Both the WebApp and the server follow a unified deployment strategy:

1. **Azure login**: Github first logs in into azure via the ${{ secrets.AZURE_CREDENTIALS }} object declared in the action. This Credentials object is stored on GitHub secrets.	
2. **Code Push**: When a change is pushed to the `main` branch, the respective GitHub Action (`WebApp build and deploy` for the client or `Server build and deploy` for the server) is triggered.
3. **Docker Image**: These actions build the respective Docker images (located in `apps/server/Dockerfile` or `apps/client/Dockerfile`).
4. **Image Upload**: The Docker images are uploaded to the Azure Container Registry.
5. **Deployment**: The images are deployed to Azure Container Apps.

#### Secrets Management
- **WebApp**: No secrets are required.
- **Server**: Several secrets are required, including `PORT`, `DATABASE_URI`, `CLOUD_PROVIDER_NAME`, and `AZURE_CONNECTION_STRING`. These secrets should be registered in the Azure Container Apps secrets tab and referenced in the server GitHub Action, example: `DATABASE_URI=secretref:database-uri`.