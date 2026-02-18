# Enable API/GraphQL Services for Headless Use in Optimizely CMS

This guide provides step-by-step instructions for enabling headless capabilities in Optimizely CMS 12+ projects using Content Delivery API, Content Definitions API, and GraphQL.

> **Note:** This guide is based on the actual implementation in this project using:
> - .NET 6
> - Optimizely CMS 12.3.2
> - Content Delivery API 3.5.0
> - Content Definitions API 3.5.0

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Installation Steps](#installation-steps)
- [GraphQL Setup](#graphql-setup)
- [Configuration](#configuration)
- [Authentication & Security](#authentication--security)
- [CORS Configuration](#cors-configuration)
- [Testing Your APIs](#testing-your-apis)
- [Troubleshooting](#troubleshooting)

## Overview

Optimizely CMS offers multiple approaches for headless content delivery:

| API Type | Purpose | Use Case |
|----------|---------|----------|
| **Content Delivery API** | RESTful API for content retrieval | Standard headless implementations |
| **Content Definitions API** | Content type and property definitions | Schema discovery, type information |
| **GraphQL API** | Query-based content retrieval | Complex queries, flexible data fetching |
| **Content Management API** | Create/update content via API | Headless content editing |

## Prerequisites

- .NET 6 SDK or later
- Optimizely CMS 12.3+
- Visual Studio 2022 or VS Code
- NuGet package source configured for Optimizely feed

Add Optimizely NuGet feed if not already configured:
```xml
<!-- nuget.config -->
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="optimizely" value="https://nuget.optimizely.com/feed/packages.svc/" />
  </packageSources>
</configuration>
```

## Installation Steps

### Step 1: Install NuGet Packages

Add the following packages to your `.csproj` file:

```xml
<ItemGroup>
  <!-- Core CMS -->
  <PackageReference Include="EPiServer.CMS" Version="12.3.2" />
  
  <!-- Content Delivery API (RESTful) -->
  <PackageReference Include="EPiServer.ContentDeliveryApi.Cms" Version="3.5.0" />
  
  <!-- Content Definitions API -->
  <PackageReference Include="EPiServer.ContentDefinitionsApi" Version="3.5.0" />
  
  <!-- GraphQL (Optional) -->
  <PackageReference Include="EPiServer.ContentGraph" Version="3.5.0" />
  <PackageReference Include="EPiServer.ContentGraph.Cms" Version="3.5.0" />
  
  <!-- Search capability (Optional) -->
  <PackageReference Include="EPiServer.ContentDeliveryApi.Search" Version="3.5.0" />
</ItemGroup>
```

### Step 2: Add Global Usings (Optional)

Add common namespaces to your `.csproj`:

```xml
<ItemGroup>
  <Using Include="EPiServer" />
  <Using Include="EPiServer.Core" />
  <Using Include="EPiServer.DataAbstraction" />
  <Using Include="EPiServer.DataAnnotations" />
  <Using Include="EPiServer.ContentApi.Core.Configuration" />
</ItemGroup>
```

### Step 3: Update Startup.cs - ConfigureServices

Add the API services in your `ConfigureServices` method:

```csharp
using EPiServer.ContentApi.Cms;
using EPiServer.ContentDefinitionsApi;

public void ConfigureServices(IServiceCollection services)
{
    services
        .AddCmsAspNetIdentity<ApplicationUser>()
        .AddCms()
        .AddAlloy()  // Include if using Alloy templates
        .AddAdminUserRegistration()
        .AddEmbeddedLocalization<Startup>();

    // Enable Content Delivery API (RESTful)
    services.AddContentDeliveryApi();
    
    // Enable Content Definitions API
    services.AddContentDefinitionsApi();
    
    // Configure CORS for headless frontends
    services.AddCors(options =>
    {
        options.AddPolicy("AllowHeadlessFrontend", builder =>
        {
            if (_webHostingEnvironment.IsDevelopment())
            {
                builder.AllowAnyOrigin()
                       .AllowAnyMethod()
                       .AllowAnyHeader();
            }
            else
            {
                builder.WithOrigins("https://your-frontend.com")
                       .AllowAnyMethod()
                       .AllowAnyHeader()
                       .AllowCredentials();
            }
        });
    });
}
```

### Step 4: Update Startup.cs - Configure

The API endpoints are automatically registered. Ensure you have endpoint routing:

```csharp
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
    }

    app.UseStaticFiles();
    
    // Enable CORS before routing
    app.UseCors("AllowHeadlessFrontend");
    
    app.UseRouting();
    app.UseAuthentication();
    app.UseAuthorization();

    app.UseEndpoints(endpoints =>
    {
        endpoints.MapContent();
        // API endpoints are auto-registered by AddContentDeliveryApi() and AddContentDefinitionsApi()
    });
}
```

### Step 5: Configure appsettings.json

Add API configuration to your `appsettings.json`:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Warning",
      "Microsoft": "Warning",
      "EPiServer": "Warning",
      "EPiServer.ContentApi": "Information",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*",
  "EPiServer": {
    "ContentDeliveryApi": {
      "EnableAnonymousAccess": true,
      "SiteDefinitionApiEnabled": true,
      "FlattenPropertyModel": false,
      "IncludeEmptyContentProperties": true,
      "IncludeMasterLanguage": true,
      "IncludeSiteHosts": true,
      "ValidateTemplateForContentUrl": false
    },
    "ContentDefinitionsApi": {
      "Default": {
        "EnableAnonymousAccess": true
      }
    }
  }
}
```

## GraphQL Setup

### Install GraphQL Packages

```xml
<ItemGroup>
  <!-- Content Graph for GraphQL support -->
  <PackageReference Include="EPiServer.ContentGraph" Version="3.5.0" />
  <PackageReference Include="EPiServer.ContentGraph.Cms" Version="3.5.0" />
</ItemGroup>
```

### Configure GraphQL in Startup.cs

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // ... existing CMS setup ...

    // Add GraphQL
    services.AddGraphQL()
        .AddSystemTextJson()
        .AddErrorInfoProvider(opt => opt.ExposeExceptionStackTrace = true);
    
    // Add Content Graph
    services.AddContentGraph(config =>
    {
        config.EnableInlineEditing = true;
        config.EnableMultisite = true;
    });
}

public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    // ... existing configuration ...

    app.UseEndpoints(endpoints =>
    {
        endpoints.MapContent();
        
        // Add GraphQL endpoint
        endpoints.MapGraphQL("/api/content/graphql");
        
        // Optional: GraphQL Playground UI
        if (env.IsDevelopment())
        {
            endpoints.MapGraphQLPlayground("/api/content/graphql/playground");
        }
    });
}
```

### GraphQL Schema Example

Create a GraphQL schema for your content types:

```csharp
using GraphQL.Types;
using EPiServer.Core;
using EPiServer.ContentApi.Core.Serialization;

public class ContentGraphType : ObjectGraphType<IContent>
{
    public ContentGraphType(IContentApiSerializer serializer)
    {
        Name = "Content";
        Description = "Base content type";

        Field(x => x.ContentLink.ID).Description("Content ID");
        Field(x => x.Name).Description("Content name");
        Field(x => x.ContentGuid).Description("Content GUID");
        
        Field<StringGraphType>("url", 
            resolve: context => serializer.Serialize(context.Source));
    }
}

public class ContentQuery : ObjectGraphType
{
    public ContentQuery(IContentLoader contentLoader)
    {
        Field<ListGraphType<ContentGraphType>>(
            "content",
            arguments: new QueryArguments(
                new QueryArgument<IntGraphType> { Name = "id" }
            ),
            resolve: context =>
            {
                var id = context.GetArgument<int?>("id");
                if (id.HasValue)
                {
                    var content = contentLoader.Get<IContent>(
                        new ContentReference(id.Value));
                    return new[] { content };
                }
                return null;
            }
        );
    }
}
```

### Register GraphQL Schema

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // ... existing services ...

    services.AddSingleton<ContentGraphType>();
    services.AddSingleton<ContentQuery>();
    services.AddSingleton<ISchema, ContentSchema>();
}

public class ContentSchema : Schema
{
    public ContentSchema(IServiceProvider serviceProvider) 
        : base(serviceProvider)
    {
        Query = serviceProvider.GetRequiredService<ContentQuery>();
    }
}
```

## Configuration

### Content Delivery API Options

| Setting | Description | Default |
|---------|-------------|---------|
| `EnableAnonymousAccess` | Allow unauthenticated requests | `false` |
| `SiteDefinitionApiEnabled` | Enable site definition endpoint | `true` |
| `FlattenPropertyModel` | Flatten property structure | `false` |
| `IncludeEmptyContentProperties` | Include null/empty properties | `true` |
| `IncludeMasterLanguage` | Include master language info | `true` |
| `IncludeSiteHosts` | Include site host information | `false` |
| `ValidateTemplateForContentUrl` | Require templates for URL resolution | `true` |

### Advanced Configuration Example

```json
{
  "EPiServer": {
    "ContentDeliveryApi": {
      "EnableAnonymousAccess": false,
      "SiteDefinitionApiEnabled": true,
      "FlattenPropertyModel": false,
      "IncludeEmptyContentProperties": false,
      "IncludeMasterLanguage": true,
      "IncludeSiteHosts": true,
      "ValidateTemplateForContentUrl": true,
      "ExpansionSettings": {
        "MaximumExpansionDepth": 5,
        "ExpandablePropertyTypes": [
          "ContentReference",
          "ContentArea"
        ]
      }
    }
  }
}
```

## Authentication & Security

### Option 1: Bearer Token Authentication

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddAuthentication("Bearer")
        .AddJwtBearer("Bearer", options =>
        {
            options.Authority = "https://your-identity-server.com";
            options.Audience = "episerver-api";
            options.RequireHttpsMetadata = true;
        });

    services.AddContentDeliveryApi(options =>
    {
        options.RequireRole = "ApiUser";
    });
}
```

### Option 2: API Key Authentication

```csharp
public class ApiKeyAuthenticationHandler : AuthenticationHandler<AuthenticationSchemeOptions>
{
    private const string ApiKeyHeaderName = "X-API-Key";

    public ApiKeyAuthenticationHandler(
        IOptionsMonitor<AuthenticationSchemeOptions> options,
        ILoggerFactory logger,
        UrlEncoder encoder,
        ISystemClock clock) 
        : base(options, logger, encoder, clock)
    {
    }

    protected override Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        if (!Request.Headers.TryGetValue(ApiKeyHeaderName, out var apiKey))
        {
            return Task.FromResult(AuthenticateResult.Fail("API Key not found"));
        }

        // Validate API key (implement your logic)
        if (ValidateApiKey(apiKey))
        {
            var claims = new[] { new Claim(ClaimTypes.Name, "ApiUser") };
            var identity = new ClaimsIdentity(claims, Scheme.Name);
            var principal = new ClaimsPrincipal(identity);
            var ticket = new AuthenticationTicket(principal, Scheme.Name);

            return Task.FromResult(AuthenticateResult.Success(ticket));
        }

        return Task.FromResult(AuthenticateResult.Fail("Invalid API Key"));
    }

    private bool ValidateApiKey(string apiKey)
    {
        // Implement your API key validation logic
        return apiKey == Configuration["ApiKey"];
    }
}

// Register in Startup.cs
services.AddAuthentication("ApiKey")
    .AddScheme<AuthenticationSchemeOptions, ApiKeyAuthenticationHandler>("ApiKey", null);
```

### Disable Anonymous Access for Production

```json
{
  "EPiServer": {
    "ContentDeliveryApi": {
      "EnableAnonymousAccess": false
    },
    "ContentDefinitionsApi": {
      "Default": {
        "EnableAnonymousAccess": false
      }
    }
  }
}
```

## CORS Configuration

### Enable CORS for Headless Frontends

CORS (Cross-Origin Resource Sharing) is already configured in this project. The current implementation in `Startup.cs`:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // Add CORS
    services.AddCors(options =>
    {
        options.AddPolicy("AllowHeadlessFrontend", builder =>
        {
            if (_webHostingEnvironment.IsDevelopment())
            {
                // Allow any origin in development
                builder.AllowAnyOrigin()
                       .AllowAnyMethod()
                       .AllowAnyHeader();
            }
            else
            {
                // Configure specific origins for production
                builder.WithOrigins("https://your-frontend.com")
                       .AllowAnyMethod()
                       .AllowAnyHeader()
                       .AllowCredentials();
            }
        });
    });

    // ... other services ...
}

public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    // ... other middleware ...
    
    // Enable CORS before routing
    app.UseCors("AllowHeadlessFrontend");
    
    app.UseRouting();
    app.UseAuthentication();
    app.UseAuthorization();
    
    // ... endpoints ...
}
```

### Production Configuration

For production environments, update the CORS policy in `Startup.cs` to specify your frontend domain(s):

```csharp
builder.WithOrigins(
    "https://your-production-frontend.com",
    "https://www.your-production-frontend.com"
)
```

### Multiple Frontend Origins

If you have multiple frontend applications:

```csharp
options.AddPolicy("AllowHeadlessFrontend", builder =>
{
    builder
        .WithOrigins(
            "https://your-frontend.com",
            "https://your-admin-app.com",
            "http://localhost:3000",  // React/Next.js dev
            "http://localhost:4200",  // Angular dev
            "http://localhost:8080"   // Vue dev
        )
        .AllowAnyMethod()
        .AllowAnyHeader()
        .AllowCredentials();
});
```

## Testing Your APIs

### 1. Content Delivery API Examples

#### Get Content by ID
```bash
# GET request
curl -X GET "https://localhost:5000/api/episerver/v3.0/content/5" \
  -H "Accept: application/json"
```

**Response:**
```json
{
  "contentLink": {
    "id": 5,
    "workId": 0,
    "guidValue": "a58f6e7e-7e5d-4f36-8c4a-d0f4d5b6c7e8"
  },
  "name": "About Us",
  "language": {
    "name": "en",
    "displayName": "English"
  },
  "contentType": ["Page", "StandardPage"],
  "parentLink": {
    "id": 1,
    "workId": 0
  },
  "status": "Published",
  "properties": {
    "heading": "About Our Company",
    "mainBody": "<p>Welcome to our company...</p>",
    "mainImage": {
      "url": "/globalassets/about-hero.jpg"
    }
  }
}
```

#### Search Content
```bash
curl -X GET "https://localhost:5000/api/episerver/v3.0/search/content/?query=technology" \
  -H "Accept: application/json"
```

#### Get Children
```bash
curl -X GET "https://localhost:5000/api/episerver/v3.0/content/1/children" \
  -H "Accept: application/json"
```

#### Expand Properties
```bash
curl -X GET "https://localhost:5000/api/episerver/v3.0/content/5?expand=*" \
  -H "Accept: application/json"
```

### 2. Content Definitions API Examples

#### Get All Content Types
```bash
curl -X GET "https://localhost:5000/api/episerver/v3.0/contentTypes" \
  -H "Accept: application/json"
```

**Response:**
```json
[
  {
    "name": "StandardPage",
    "displayName": "Standard Page",
    "description": "A standard page type",
    "baseType": "PageData",
    "properties": [
      {
        "name": "Heading",
        "dataType": "String",
        "required": true
      },
      {
        "name": "MainBody",
        "dataType": "XhtmlString",
        "required": false
      }
    ]
  }
]
```

### 3. GraphQL Query Examples

#### Basic Query
```graphql
query {
  content(id: 5) {
    id
    name
    contentGuid
    properties {
      heading
      mainBody
    }
  }
}
```

#### Advanced Query with Fragments
```graphql
query GetPageWithChildren {
  content(id: 1) {
    ...PageFields
    children {
      ...PageFields
    }
  }
}

fragment PageFields on Content {
  id
  name
  contentType
  url
  properties {
    heading
    mainBody
  }
}
```

#### Mutation Example (Content Management)
```graphql
mutation CreatePage {
  createContent(input: {
    contentType: "StandardPage",
    parentId: 1,
    name: "New Page",
    properties: {
      heading: "Welcome",
      mainBody: "<p>Content</p>"
    }
  }) {
    id
    name
  }
}
```

### 4. Testing Tools

#### Postman Collection
Create a Postman collection for API testing:

```json
{
  "info": {
    "name": "Optimizely Content Delivery API",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "Get Content by ID",
      "request": {
        "method": "GET",
        "header": [
          {
            "key": "Accept",
            "value": "application/json"
          }
        ],
        "url": {
          "raw": "{{baseUrl}}/api/episerver/v3.0/content/{{contentId}}",
          "host": ["{{baseUrl}}"],
          "path": ["api", "episerver", "v3.0", "content", "{{contentId}}"]
        }
      }
    }
  ]
}
```

#### cURL Examples
```bash
# With authentication
curl -X GET "https://localhost:5000/api/episerver/v3.0/content/5" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Accept: application/json"

# With API Key
curl -X GET "https://localhost:5000/api/episerver/v3.0/content/5" \
  -H "X-API-Key: YOUR_API_KEY" \
  -H "Accept: application/json"
```

## Troubleshooting

### Common Issues

#### 1. 404 Not Found on API Endpoints

**Problem:** API endpoints return 404
**Solution:**
- Ensure packages are properly installed
- Verify `AddContentDeliveryApi()` is called in `ConfigureServices`
- Check that endpoint routing is configured
- Restart the application

#### 2. CORS Errors

**Problem:** Browser shows CORS policy errors
**Solution:**
```csharp
// Add before UseRouting
app.UseCors("YourPolicyName");
```

#### 3. Authentication Issues

**Problem:** 401 Unauthorized even with correct credentials
**Solution:**
- Verify authentication middleware order:
```csharp
app.UseRouting();
app.UseAuthentication();  // Must be before UseAuthorization
app.UseAuthorization();
```

#### 4. GraphQL Schema Not Loading

**Problem:** GraphQL endpoint returns empty schema
**Solution:**
- Register schema in DI container
- Ensure GraphQL types are registered as singletons
- Check schema builder configuration

### Enable Debug Logging

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "EPiServer": "Debug",
      "EPiServer.ContentApi": "Debug",
      "EPiServer.ContentGraph": "Debug"
    }
  }
}
```

### Health Check Endpoint

Add a health check for API availability:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddHealthChecks()
        .AddCheck("content_delivery_api", () => 
            HealthCheckResult.Healthy("Content Delivery API is operational"));
}

public void Configure(IApplicationBuilder app)
{
    app.UseEndpoints(endpoints =>
    {
        endpoints.MapHealthChecks("/health");
    });
}
```

## Performance Optimization

### Enable Response Caching

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddResponseCaching();
    services.AddContentDeliveryApi();
}

public void Configure(IApplicationBuilder app)
{
    app.UseResponseCaching();
    // ... other middleware
}
```

### Add Output Caching (.NET 7+)

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddOutputCache(options =>
    {
        options.AddPolicy("ApiCache", builder => 
            builder.Expire(TimeSpan.FromMinutes(5)));
    });
}

public void Configure(IApplicationBuilder app)
{
    app.UseOutputCache();
}
```

### Content Delivery API Caching

```csharp
services.AddContentDeliveryApi(options =>
{
    options.EnableCaching = true;
    options.CacheDuration = TimeSpan.FromMinutes(10);
});
```

## Example Headless Frontend Integration

### React/Next.js Example

```typescript
// lib/optimizely-api.ts
const API_BASE = 'https://your-cms.com/api/episerver/v3.0';

export async function getContent(contentId: number) {
  const response = await fetch(`${API_BASE}/content/${contentId}`, {
    headers: {
      'Accept': 'application/json',
      'Authorization': `Bearer ${process.env.API_TOKEN}`
    }
  });
  return response.json();
}

export async function getChildren(parentId: number) {
  const response = await fetch(`${API_BASE}/content/${parentId}/children`);
  return response.json();
}

// GraphQL query
export async function graphqlQuery(query: string) {
  const response = await fetch(`${API_BASE}/content/graphql`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({ query })
  });
  return response.json();
}
```

### Vue.js Example

```javascript
// services/contentService.js
import axios from 'axios';

const apiClient = axios.create({
  baseURL: 'https://your-cms.com/api/episerver/v3.0',
  headers: {
    'Accept': 'application/json',
    'Authorization': `Bearer ${process.env.VUE_APP_API_TOKEN}`
  }
});

export default {
  getContent(id) {
    return apiClient.get(`/content/${id}`);
  },
  searchContent(query) {
    return apiClient.get(`/search/content/?query=${query}`);
  }
};
```

## Additional Resources

- [Optimizely Developer Documentation](https://docs.developers.optimizely.com/)
- [Content Delivery API Reference](https://docs.developers.optimizely.com/content-cloud/v12.0.0-content-cloud/docs/content-delivery-api)
- [GraphQL Documentation](https://docs.developers.optimizely.com/content-cloud/v12.0.0-content-cloud/docs/graphql)
- [Content Graph](https://docs.developers.optimizely.com/content-cloud/v12.0.0-content-cloud/docs/content-graph)
- [Headless CMS Guide](https://docs.developers.optimizely.com/content-cloud/v12.0.0-content-cloud/docs/headless-overview)
- [API Samples on GitHub](https://github.com/episerver/content-delivery-api-net)

## Support

For issues and questions:
- [Optimizely World Forums](https://world.optimizely.com/forum/)
- [GitHub Issues](https://github.com/episerver)
- [Developer Support](https://support.optimizely.com/)

---

**Last Updated:** 2024
**CMS Version:** Optimizely CMS 12.3.2+
**API Version:** 3.5.0+
**.NET Version:** .NET 6
