# EmailListChecker Postman Collection

[![Run in Postman](https://run.pstmn.io/button.svg)](https://god.gw.postman.com/run-collection/emaillistchecker-api-collection)

Official Postman Collection for the [EmailListChecker](https://emaillistchecker.io) email verification API.

## Features

- **Complete API Coverage** - All verification, finder, and account endpoints
- **Pre-configured Authentication** - Bearer token authentication ready to use
- **Environment Variables** - Easy configuration with variables
- **Detailed Documentation** - Each request includes descriptions and examples
- **Example Requests** - Ready-to-use request bodies
- **Multiple Formats** - JSON and CSV response examples

## Quick Start

### Import the Collection

#### Method 1: Import from GitHub URL

1. Open Postman
2. Click **Import** button
3. Select **Link** tab
4. Paste this URL:
```
https://raw.githubusercontent.com/Emaillistchecker-io/postman-collection/main/EmailListChecker-Postman-Collection.json
```
5. Click **Continue** and **Import**

#### Method 2: Download and Import

1. Download the [collection file](https://raw.githubusercontent.com/Emaillistchecker-io/postman-collection/main/EmailListChecker-Postman-Collection.json)
2. Open Postman
3. Click **Import** button
4. Drag and drop the file or click **Upload Files**
5. Click **Import**

### Configure Your API Key

After importing, you need to set your API key:

1. Click on the **EmailListChecker API** collection
2. Go to the **Variables** tab
3. Update the `api_key` variable with your actual API key
4. Click **Save**

**Get Your API Key**: Sign up at [platform.emaillistchecker.io](https://platform.emaillistchecker.io/register)

## Collection Structure

The collection is organized into 4 main folders:

### 📧 Email Verification
- **Verify Single Email** - Verify a single email address
- **Verify Single Email with Timeout** - Verify with custom timeout (5-60 seconds)
- **Submit Batch Verification** - Submit up to 10,000 emails for batch verification (JSON array)
- **Submit Batch Verification (File Upload)** - Upload CSV, TXT, or XLSX file for batch verification
- **Get Batch Status** - Check the progress of batch verification
- **Get Batch Results (JSON)** - Download results in JSON format
- **Get Batch Results (CSV)** - Download results in CSV format

### 🔍 Email Finder
- **Find Email by Name** - Find email by first name, last name, and domain
- **Find Emails by Domain** - Discover all emails for a specific domain
- **Find Emails by Company** - Find emails associated with a company name

### 💳 Account Management
- **Get Credits** - Check your current credit balance and plan
- **Get Usage Statistics** - View your API usage statistics

### 📋 List Management
- **Get All Lists** - Retrieve all your verification lists
- **Delete List** - Delete a verification list by ID

## Environment Variables

The collection uses these variables:

| Variable | Default Value | Description |
|----------|---------------|-------------|
| `base_url` | `https://platform.emaillistchecker.io/api/v1` | API base URL |
| `api_key` | `your_api_key_here` | Your EmailListChecker API key |

## Example Requests

### Verify Single Email

```json
POST {{base_url}}/verify

{
    "email": "test@example.com",
    "smtp_check": true
}
```

**Response:**
```json
{
    "data": {
        "email": "test@example.com",
        "result": "deliverable",
        "reason": "VALID",
        "score": 1.0,
        "disposable": false,
        "role": false,
        "free": false,
        "smtp_provider": "google",
        "mx_records": ["mx1.google.com"],
        "domain": "example.com"
    }
}
```

### Submit Batch Verification

**Method 1: JSON Array**
```json
POST {{base_url}}/verify/batch

{
    "emails": [
        "user1@example.com",
        "user2@example.com",
        "user3@example.com"
    ],
    "name": "My Campaign List",
    "auto_start": true
}
```

**Method 2: File Upload**
```
POST {{base_url}}/verify/batch/upload
Content-Type: multipart/form-data

file: [CSV, TXT, or XLSX file]
name: "My Email List" (optional)
auto_start: true (optional)
```

**Supported file formats:**
- CSV (.csv) - Comma-separated values
- TXT (.txt) - Plain text, one email per line
- Excel (.xlsx, .xls) - Excel spreadsheet

**Response:**
```json
{
    "data": {
        "id": 123,
        "status": "processing",
        "total_emails": 3,
        "filename": "emails.csv",
        "created_at": "2025-01-15T10:30:00Z"
    }
}
```

### Find Email by Name

```json
POST {{base_url}}/finder/email

{
    "first_name": "John",
    "last_name": "Doe",
    "domain": "example.com"
}
```

**Response:**
```json
{
    "data": {
        "email": "john.doe@example.com",
        "confidence": 95,
        "pattern": "{first}.{last}@{domain}",
        "verified": true
    }
}
```

## Authentication

All requests use **Bearer Token** authentication. The token is automatically added to all requests using the `{{api_key}}` variable.

**Header:**
```
Authorization: Bearer {{api_key}}
```

## Response Codes

| Code | Description |
|------|-------------|
| 200 | Success |
| 401 | Invalid API key |
| 402 | Insufficient credits |
| 422 | Validation error |
| 429 | Rate limit exceeded |
| 500 | Server error |

## Rate Limiting

API requests are rate-limited per API key. If you exceed the rate limit, you'll receive a `429` status code with a `Retry-After` header indicating when you can retry.

## Support

- **Documentation**: [platform.emaillistchecker.io/api](https://platform.emaillistchecker.io/api)
- **Email**: support@emaillistchecker.io
- **Issues**: [GitHub Issues](https://github.com/Emaillistchecker-io/postman-collection/issues)

## SDKs

Looking for SDKs? We have official libraries for:

- [Python](https://github.com/Emaillistchecker-io/emaillistchecker-python)
- [PHP](https://github.com/Emaillistchecker-io/emaillistchecker-php)
- [Node.js](https://github.com/Emaillistchecker-io/emaillistchecker-node)
- [Ruby](https://github.com/Emaillistchecker-io/emaillistchecker-ruby)
- [Go](https://github.com/Emaillistchecker-io/emaillistchecker-go)
- [.NET/C#](https://github.com/Emaillistchecker-io/emaillistchecker-dotnet)
- [JavaScript (Browser)](https://github.com/Emaillistchecker-io/emaillistchecker-js)

## License

MIT License - see [LICENSE](LICENSE) file for details.

---

Made with ❤️ by [EmailListChecker](https://emaillistchecker.io)
