# API Testing Guide - Optimizely CMS Headless Setup

## Overview
Your Optimizely CMS project has been configured with headless API capabilities. This guide helps you test the enabled APIs.

## Enabled APIs

### 1. Content Delivery API (RESTful)
Base URL: `/api/episerver/v3.0/`

### 2. Content Definitions API
Base URL: `/api/episerver/v3.0/contentTypes`

## Quick Test Endpoints

### Get Content by ID
```bash
curl -X GET "https://localhost:5000/api/episerver/v3.0/content/1" \
  -H "Accept: application/json"
```

### Get Site Definition
```bash
curl -X GET "https://localhost:5000/api/episerver/v3.0/site" \
  -H "Accept: application/json"
```

### Get Content Types
```bash
curl -X GET "https://localhost:5000/api/episerver/v3.0/contentTypes" \
  -H "Accept: application/json"
```

### Get Children of a Content Item
```bash
curl -X GET "https://localhost:5000/api/episerver/v3.0/content/1/children" \
  -H "Accept: application/json"
```

### Search Content
```bash
curl -X GET "https://localhost:5000/api/episerver/v3.0/search/content/?query=yourSearchTerm" \
  -H "Accept: application/json"
```

## Configuration Summary

### Current Settings (appsettings.json)
- **EnableAnonymousAccess**: `true` - No authentication required (Development only!)
- **SiteDefinitionApiEnabled**: `true` - Site information available via API
- **ValidateTemplateForContentUrl**: `false` - URLs resolved without template requirement
- **CORS**: Enabled for development (all origins allowed)

### Security Note
?? For production, you should:
1. Set `EnableAnonymousAccess` to `false`
2. Configure specific CORS origins in `Startup.cs`
3. Implement authentication (Bearer Token or API Key)

## Next Steps

### 1. Test Basic Endpoints
Start your application and visit:
- `https://localhost:5000/api/episerver/v3.0/site`
- `https://localhost:5000/api/episerver/v3.0/content/1`

### 2. Add GraphQL (Optional)
To enable GraphQL support, add these packages to your `.csproj`:
```xml
<PackageReference Include="EPiServer.ContentGraph" Version="3.5.0" />
<PackageReference Include="EPiServer.ContentGraph.Cms" Version="3.5.0" />
```

Then update `Startup.cs` ConfigureServices:
```csharp
services.AddGraphQL()
    .AddSystemTextJson();
```

And in Configure method:
```csharp
app.UseEndpoints(endpoints =>
{
    endpoints.MapContent();
    endpoints.MapGraphQL("/api/content/graphql");
});
```

### 3. Connect a Frontend
Example React/Next.js integration:
```typescript
// lib/api.ts
const CMS_API = 'https://localhost:5000/api/episerver/v3.0';

export async function getContent(id: number) {
  const res = await fetch(`${CMS_API}/content/${id}`);
  return res.json();
}

export async function getChildren(parentId: number) {
  const res = await fetch(`${CMS_API}/content/${parentId}/children`);
  return res.json();
}
```

### 4. API Documentation
Full documentation available at:
- Content Delivery API: https://docs.developers.optimizely.com/content-cloud/v12.0.0-content-cloud/docs/content-delivery-api
- Content Definitions API: https://docs.developers.optimizely.com/content-cloud/v12.0.0-content-cloud/docs/content-definitions-api

## Troubleshooting

### Issue: 404 on API endpoints
- Ensure packages are restored: `dotnet restore`
- Rebuild the solution
- Check that the application started successfully

### Issue: CORS errors in browser
- Verify CORS is configured before `UseRouting()` in Startup.cs
- Check browser console for specific origin errors
- Update allowed origins in production settings

### Issue: Empty response
- Verify content exists with the requested ID
- Check CMS database is properly initialized
- Review logs in Output window (View ? Output ? Show output from: Build/Debug)

## Example Response

### Content by ID Response
```json
{
  "contentLink": {
    "id": 1,
    "workId": 0,
    "guidValue": "your-guid-here"
  },
  "name": "Start",
  "language": {
    "name": "en",
    "displayName": "English"
  },
  "contentType": ["Page", "StartPage"],
  "status": "Published",
  "properties": {
    // Your page properties
  }
}
```

## Support Resources
- HEADLESS_API_SETUP_GUIDE.md - Comprehensive setup guide
- Optimizely World: https://world.optimizely.com/
- Documentation: https://docs.developers.optimizely.com/
