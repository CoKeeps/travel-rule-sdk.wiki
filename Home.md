# Travel SDK - Documentation

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Core Concepts](#core-concepts)
4. [Installation](#installation)
5. [Getting Started](#getting-started)
6. [Configuration](#configuration)
7. [Authentication](#authentication)
8. [Message Operations](#message-operations)
9. [API Reference](#api-reference)
10. [Advanced Usage](#advanced-usage)
11. [Type Definitions](#type-definitions)
12. [Troubleshooting](#troubleshooting)
---

## Overview

Travel Rule SDK for VASPs, it provides a secure, standardized way for Virtual Asset Service Providers (VASPs) to exchange transaction information in compliance with international regulations such as FATF's Travel Rule.

### Key Features

- **IVMS101 Compliance** - Supports the IVMS101 data model standard

---

## Architecture

### Component Structure

```
travel-sdk/
├── src/
│   ├── index.ts          
│   ├── client.ts         
│   ├── types.ts         
│   ├── errors.ts        
│   └── utils/
│       ├── validate.ts   
│       ├── generate.ts   
│       ├── decrypt.ts   
│       └── type.ts      
```

### Dependencies

- **axios**: HTTP client for API requests
- **jose**: JWT/JWE operations (signing, encryption, decryption)
- **zod**: Runtime type validation
- **uuid**: Unique identifier generation for JWT claims

---

## Core Concepts

### VASP (Virtual Asset Service Provider)

A VASP is any entity that provides services related to virtual assets (cryptocurrencies). The SDK requires VASP keys for authentication and encryption.

**VASP Keys Structure:**
```typescript
{
  vasp_id: string;           
  sig: {                     
    priv: JWK;              
    pub: JWK;               
  };
  dpop: {                    
    priv: JWK;
    pub: JWK;
  };
  enc: {                     
    priv: JWK;
    pub: JWK;
  };
}
```

### OAuth 2.0 Client Credentials Flow

The SDK uses OAuth 2.0 with client credentials grant type:

1. **Client Assertion**: A JWT signed with the signature private key (`sig.priv`)
2. **Token Request**: Sent to `/api/oauth/token` with the client assertion
3. **Access Token**: Received and used for subsequent API calls

### DPoP (Demonstrating Proof-of-Possession)

DPoP is a security mechanism that binds access tokens to a specific key pair, preventing token theft and replay attacks.

**DPoP Proof Generation:**
- Uses the DPoP private key (`dpop.priv`)
- Includes the target URL (`htu`)
- Includes HTTP method (`htm`)
- Optionally includes access token hash (`ath`) for token binding
- Signed as a JWT with `typ: "dpop+jwt"`

### JWE (JSON Web Encryption)

Messages are encrypted using JWE before transmission:

- **Encryption Algorithm**: RSA-OAEP-256 (default) or as specified in `enc.priv.alg`
- **Payload Format**: Compact JWE (string) or Flattened JWE (object)
- **Decryption**: Uses the encryption private key (`enc.priv`)

### IVMS101 Data Model

The SDK follows the IVMS101 (InterVASP Messaging Standard) for travel rule messages, including:

- Transfer information (direction, asset, amount, addresses)
- VASP identifiers (originating and beneficiary)
- Originator and beneficiary personal/legal entity information
- Geographic addresses and national identification
- Contact information for compliance

---

## Installation

### Prerequisites

- Node.js 18 or higher
- npm, yarn, or pnpm
- TypeScript

### Install from npm

```bash
# Using npm
npm install @cokeeps/travel-rule-sdk

# Using yarn
yarn add @cokeeps/travel-rule-sdk

# Using pnpm
pnpm add @cokeeps/travel-rule-sdk
```

### Install Specific Version

```bash
# Install a specific version
npm install @cokeeps/travel-rule-sdk@0.0.1

# Install latest version
npm install @cokeeps/travel-rule-sdk@latest
```

---

## Getting Started

### Basic Setup

```typescript
import { createTravelSDK } from '@cokeeps/travel-rule-sdk';

// Create SDK client
const client = createTravelSDK({
  endpoint: 'https://api.example.com',
  debug: true, // Enable debug logging
});
```

### Complete Example

```typescript
import { createTravelSDK, ValidationError, SDKError } from '@cokeeps/travel-rule-sdk';
import type { VaspKeys, MessageFormData } from '@cokeeps/travel-rule-sdk';

async function main() {
  // Initialize client
  const client = createTravelSDK({
    endpoint: 'https://api.example.com',
    timeout: 30000,
    debug: true,
  });

  // Prepare VASP keys
  const vaspKeys: VaspKeys = {
    vasp_id: 'your-vasp-id',
    sig: {
      priv: { /* JWK private key */ },
      pub: { /* JWK public key */ },
    },
    dpop: {
      priv: { /* JWK private key */ },
      pub: { /* JWK public key */ },
    },
    enc: {
      priv: { /* JWK private key */ },
      pub: { /* JWK public key */ },
    },
  };

  try {
    // Send a message
    const sendResponse = await client.sendMessageWithAuth(vaspKeys, {
      ivms101Version: '1.0',
      messageId: 'msg-123',
      createdAt: new Date().toISOString(),
      transfer: {
        direction: 'OUTBOUND',
        asset: 'USDT',
        amount: '1000.00',
        network: 'TRC20',
        txHash: '0x...',
        originatingAddress: 'TWallet...',
        beneficiaryAddress: 'TWallet...',
      },
      originatingVasp: { vaspName: 'My VASP' },
      beneficiaryVasp: { vaspName: 'Partner VASP' },
      originator: {
        type: 'NATURAL',
        name: {
          nameIdentifier: [{
            primaryIdentifier: 'John',
            nameIdentifierType: 'LEGL',
          }],
        },
      },
      beneficiary: {
        type: 'NATURAL',
        name: {
          nameIdentifier: [{
            primaryIdentifier: 'Jane',
            nameIdentifierType: 'LEGL',
          }],
        },
      },
    });

    console.log('Message sent:', sendResponse.messageId);

    // Retrieve the message
    const message = await client.getMessageWithAuth(vaspKeys, sendResponse.messageId);
    console.log('Retrieved message:', message);
  } catch (error) {
    if (error instanceof ValidationError) {
      console.error('Validation error:', error.message, error.field);
    } else if (error instanceof SDKError) {
      console.error('SDK error:', error.message, error.cause);
    }
  }
}

main();
```

---

## Configuration

### SDKConfig Interface

```typescript
interface SDKConfig {
  endpoint: string;                    
  timeout?: number;                     
  headers?: Record<string, string>;    
  debug?: boolean;                     
  logger?: (message: string, data?: any) => void; 
}
```

### Configuration Options

#### endpoint (Required)

The base URL of the Travel Rule API. Must be a valid HTTPS URL.

```typescript
const client = createTravelSDK({
  endpoint: 'https://api.travelrule.com', 
});
```

#### timeout (Optional)

Request timeout in milliseconds. Default: 30000 (30 seconds).

```typescript
const client = createTravelSDK({
  endpoint: 'https://api.example.com',
  timeout: 60000, // 60 seconds
});
```

#### headers (Optional)

Additional HTTP headers to include in all requests.

```typescript
const client = createTravelSDK({
  endpoint: 'https://api.example.com',
  headers: {
    'X-Custom-Header': 'value',
    'User-Agent': 'MyApp/1.0',
  },
});
```

#### debug (Optional)

Enable debug logging. When `true`, logs all requests and responses to console.

```typescript
const client = createTravelSDK({
  endpoint: 'https://api.example.com',
  debug: true,
});
```

#### logger (Optional)

Custom logger function. Overrides default console logging when debug is enabled.

```typescript
const client = createTravelSDK({
  endpoint: 'https://api.example.com',
  debug: true,
  logger: (message, data) => {
    // Custom logging logic
    myLogger.info(`[TravelSDK] ${message}`, data);
  },
});
```

---

## Authentication

### Authentication Flow

The SDK supports two authentication patterns:

1. **Manual Authentication**: Set keys, get token, use token
2. **Automatic Authentication**: SDK handles authentication internally

### Manual Authentication

```typescript
// Step 1: Set VASP keys
client.setVaspKeys(vaspKeys);

// Step 2: Get access token
const tokenResponse = await client.getAccessToken();
console.log('Access token:', tokenResponse.access_token);
console.log('Expires in:', tokenResponse.expires_in, 'seconds');

// Step 3: Use token for API calls
const message = await client.getMessage(tokenResponse.access_token, <message-id>);
```

### Automatic Authentication

```typescript
// Authenticate and get token in one call
const tokenResponse = await client.authenticate(vaspKeys);

// Or use convenience methods that handle auth automatically
const message = await client.getMessageWithAuth(vaspKeys, <message-id>);
const response = await client.sendMessageWithAuth(vaspKeys, messageData);
```

### Access Token Response

```typescript
interface AccessTokenResponse {
  access_token: string;   
  token_type: string;   
  expires_in: number;      
  scope: string;          
}
```

### Client Assertion

The client assertion is a JWT that proves the client's identity:

**Claims:**
- `jti`: Unique JWT ID (UUID)
- `iss`: Issuer (client_id/vasp_id)
- `sub`: Subject (client_id/vasp_id)
- `aud`: Audience (token endpoint URL)
- `iat`: Issued at (Unix timestamp)
- `exp`: Expiration (iat + 300 seconds)

**Header:**
- `alg`: Algorithm (from `sig.priv.alg`, default: ES256)
- `kid`: Key ID (from `sig.priv.kid`)
- `typ`: "JWT"

```typescript
// Generate client assertion manually
const assertion = await client.getClientAssertion(<your-vasp-id>);
```

### DPoP Proof

DPoP proof binds the request to a specific key pair:

**Claims (without access token):**
- `htu`: HTTP URI (target URL)
- `htm`: HTTP method (POST for token, GET for messages)
- `jti`: Unique JWT ID (UUID)
- `iat`: Issued at (Unix timestamp)

**Claims (with access token):**
- All above claims, plus:
- `ath`: Access token hash (SHA-256, base64url encoded)

**Header:**
- `alg`: Algorithm (from `dpop.priv.alg`, default: ES256)
- `typ`: "dpop+jwt"
- `jwk`: Public key (JWK, without private parameters)

```typescript
// Generate DPoP proof for token endpoint
const dpopProof = await client.getDpopProof('token');

// Generate DPoP proof for message endpoint with access token
const dpopProof = await client.getDpopProof(
  'get-message',
  accessToken,
  messageID
);
```

---

## Message Operations

### Sending Messages

#### Message Data Structure

Messages follow the IVMS101 standard. Required fields:

```typescript
interface MessageFormData {
  ivms101Version: string;             
  messageId: string;                 
  createdAt: string;
  transfer: {
    direction: 'OUTBOUND' | 'INBOUND';
    asset: string;                     
    amount: string;                    
    network: string;                   
    txHash: string;                    
    originatingAddress: string;       
    beneficiaryAddress: string;      
    memoOrTag?: string;                
    internalRef?: string;              
  };
  originatingVasp: {
    vaspName: string;
    vaspIdentifier?: {
      type: 'LEI' | 'BIC' | 'LOCAL' | 'OTHER';
      value: string;
    };
  };
  beneficiaryVasp: {
    vaspName: string;
    vaspIdentifier?: {
      type: 'LEI' | 'BIC' | 'LOCAL' | 'OTHER';
      value: string;
    };
  };
  originator: {
    type: 'NATURAL' | 'LEGAL';
    name: {
      nameIdentifier: Array<{
        primaryIdentifier: string;
        secondaryIdentifier?: string;
        nameIdentifierType: 'LEGL' | 'ALIA' | 'TRAD';
      }>;
    };
    customerIdentification?: string;
    accountNumber?: string;
    geographicAddress?: Array<{
      addressType?: 'HOME' | 'BIZZ' | 'GEOG';
      streetName?: string;
      buildingNumber?: string;
      townName?: string;
      countrySubDivision?: string;
      postCode?: string;
      country: string;
    }>;
    nationalIdentification?: Array<{
      nationalIdentifier: string;
      nationalIdentifierType?: 'ARNU' | 'CCPT' | 'DRLC' | 'NIDN' | 'TXID' | 'SOCS' | 'RAID' | 'LEIX';
      countryOfIssue: string;
    }>;
    dateAndPlaceOfBirth?: {
      birthDate?: string;               // YYYY-MM-DD format
      cityOfBirth?: string;
      countryOfBirth?: string;
    };
  };
  beneficiary: {
    type: 'NATURAL' | 'LEGAL';
    name: {
      nameIdentifier: Array<{
        primaryIdentifier: string;
        secondaryIdentifier?: string;
        nameIdentifierType: 'LEGL' | 'ALIA' | 'TRAD';
      }>;
    };
    customerIdentification?: string;
    accountNumber?: string;
  };
  contact?: {
    complianceEmail: string;
    supportReference: string;
  };
}
```

#### Send Message Example

```typescript
const messageData: MessageFormData = {
  ivms101Version: '1.0',
  messageId: `msg-${Date.now()}`,
  createdAt: new Date().toISOString(),
  transfer: {
    direction: 'OUTBOUND',
    asset: 'USDT',
    amount: '1000.00',
    network: 'TRC20',
    txHash: '0x1234567890abcdef...',
    originatingAddress: 'TWalletAddress123...',
    beneficiaryAddress: 'TWalletAddress456...',
    memoOrTag: 'Payment for services',
    internalRef: 'TXN-2024-001',
  },
  originatingVasp: {
    vaspName: 'My VASP Inc.',
    vaspIdentifier: {
      type: 'LEI',
      value: 'LEI123456789',
    },
  },
  beneficiaryVasp: {
    vaspName: 'Partner VASP LLC',
    vaspIdentifier: {
      type: 'BIC',
      value: 'BIC987654321',
    },
  },
  originator: {
    type: 'NATURAL',
    name: {
      nameIdentifier: [{
        primaryIdentifier: 'John',
        secondaryIdentifier: 'Doe',
        nameIdentifierType: 'LEGL',
      }],
    },
    geographicAddress: [{
      addressType: 'HOME',
      streetName: '123 Main St',
      buildingNumber: '123',
      townName: 'New York',
      countrySubDivision: 'NY',
      postCode: '10001',
      country: 'US',
    }],
    nationalIdentification: [{
      nationalIdentifier: '123-45-6789',
      nationalIdentifierType: 'ARNU',
      countryOfIssue: 'US',
    }],
    dateAndPlaceOfBirth: {
      birthDate: '1990-01-01',
      cityOfBirth: 'New York',
      countryOfBirth: 'US',
    },
  },
  beneficiary: {
    type: 'NATURAL',
    name: {
      nameIdentifier: [{
        primaryIdentifier: 'Jane',
        secondaryIdentifier: 'Smith',
        nameIdentifierType: 'LEGL',
      }],
    },
  },
  contact: {
    complianceEmail: 'compliance@myvasp.com',
    supportReference: 'SUPPORT-123',
  },
};

// Method 1: Automatic authentication
const response = await client.sendMessageWithAuth(vaspKeys, messageData);

// Method 2: Manual authentication
const token = await client.authenticate(vaspKeys);
const response = await client.sendMessage(messageData, token.access_token);
```

#### Send Message Response

```typescript
interface SendMessageResponse {
  messageId: string;       
  createdAt: string;        
}
```

### Receiving Messages

#### Get Message Example

```typescript
// Method 1: Automatic authentication
const message = await client.getMessageWithAuth(vaspKeys, 'message-id-123');

// Method 2: Manual authentication
const token = await client.authenticate(vaspKeys);
const message = await client.getMessage(token.access_token, 'message-id-123');
```

#### Message Retrieval Process

1. **Request**: GET `/api/messages/{messageId}` with DPoP authorization
2. **Response**: Returns encrypted JWE payload
3. **Decryption**: SDK automatically decrypts using `enc.priv`
4. **Result**: Returns decrypted `MessageFormData`

#### Raw Message Response

```typescript
interface GetMessageRawResponse {
  messageId: string;       
  payloadJwe: string;
}
```

The SDK automatically decrypts `payloadJwe` and returns the decrypted `MessageFormData`.

---

## API Reference

### TravelSDKClient Class

#### Constructor

```typescript
new TravelSDKClient(config: SDKConfig): TravelSDKClient
```

Creates a new SDK client instance.

#### Configuration Methods

##### `updateEndpoint(endpoint: string): string`

Updates the API endpoint URL.

```typescript
const newEndpoint = client.updateEndpoint('https://new-api.example.com');
```

##### `getEndpoint(): string`

Returns the current endpoint URL.

```typescript
const endpoint = client.getEndpoint();
```

#### VASP Keys Methods

##### `setVaspKeys(vaspKeys: VaspKeys): void`

Sets the VASP keys for authentication and encryption. Must be called before making authenticated requests.

```typescript
client.setVaspKeys(vaspKeys);
```

**Throws:** `ValidationError` if keys are invalid.

##### `getVaspKeys(): VaspKeys | undefined`

Returns the currently set VASP keys, or `undefined` if not set.

```typescript
const keys = client.getVaspKeys();
```

##### `validateVaspKeys(data: unknown): VaspKeys`

Validates VASP keys structure and returns typed keys if valid.

```typescript
try {
  const validKeys = client.validateVaspKeys(unknownData);
} catch (error) {
  // Handle validation error
}
```

#### Authentication Methods

##### `getAccessToken(): Promise<AccessTokenResponse>`

Obtains an OAuth 2.0 access token using client credentials flow.

**Prerequisites:** VASP keys must be set via `setVaspKeys()`.

```typescript
const token = await client.getAccessToken();
```

##### `authenticate(vaspKeys: VaspKeys): Promise<AccessTokenResponse>`

Convenience method that sets VASP keys and gets access token in one call.

```typescript
const token = await client.authenticate(vaspKeys);
```

##### `getClientAssertion(client_id: string): Promise<string>`

Generates a client assertion JWT for OAuth authentication.

```typescript
const assertion = await client.getClientAssertion(<your-vasp-id>);
```

##### `getDpopProof(purpose, accessToken?, messageID?, htm?): Promise<string>`

Generates a DPoP proof JWT.

**Parameters:**
- `purpose`: `'token' | 'get-message' | 'send-message'`
- `accessToken`: Optional access token (for token binding)
- `messageID`: Required for `'get-message'` purpose
- `htm`: Optional HTTP method override (default: POST for token, GET for messages)

```typescript
// For token endpoint
const dpop = await client.getDpopProof('token');

// For message endpoint
const dpop = await client.getDpopProof('get-message', accessToken, messageID);
```

#### Message Methods

##### `sendMessage(messageData: MessageFormData, accessToken: string): Promise<SendMessageResponse>`

Sends a travel rule message.

```typescript
const response = await client.sendMessage(messageData, accessToken);
```

##### `sendMessageWithAuth(vaspKeys: VaspKeys, messageData: MessageFormData): Promise<SendMessageResponse>`

Sends a message with automatic authentication.

```typescript
const response = await client.sendMessageWithAuth(vaspKeys, messageData);
```

##### `getMessage(accessToken: string, messageID: string): Promise<MessageFormData>`

Retrieves and decrypts a travel rule message.

```typescript
const message = await client.getMessage(accessToken, <message-id>);
```

##### `getMessageWithAuth(vaspKeys: VaspKeys, messageID: string): Promise<MessageFormData>`

Retrieves a message with automatic authentication.

```typescript
const message = await client.getMessageWithAuth(vaspKeys, <message-id>);
```

### Factory Function

#### `createTravelSDK(config: SDKConfig): TravelSDKClient`

Convenience function to create a new SDK client.

```typescript
import { createTravelSDK } from '@cokeeps/travel-rule-sdk';

const client = createTravelSDK({
  endpoint: 'https://api.example.com',
});
```
---

## Advanced Usage

### Custom Logger

```typescript
import winston from 'winston';

const logger = winston.createLogger({
  level: 'info',
  format: winston.format.json(),
  transports: [new winston.transports.File({ filename: 'travel-sdk.log' })],
});

const client = createTravelSDK({
  endpoint: 'https://api.example.com',
  debug: true,
  logger: (message, data) => {
    logger.info(message, data);
  },
});
```

### Token Caching

Implement token caching to avoid unnecessary authentication:

```typescript
let cachedToken: AccessTokenResponse | null = null;
let tokenExpiry: number = 0;

async function getCachedToken(client: TravelSDKClient, vaspKeys: VaspKeys): Promise<string> {
  const now = Date.now() / 1000;
  
  if (cachedToken && tokenExpiry > now + 60) {
    // Token still valid (with 60 second buffer)
    return cachedToken.access_token;
  }
  
  // Get new token
  cachedToken = await client.authenticate(vaspKeys);
  tokenExpiry = now + cachedToken.expires_in;
  
  return cachedToken.access_token;
}

// Usage
const token = await getCachedToken(client, vaspKeys);
const message = await client.getMessage(token, messageID);
```

### Retry Logic

Implement retry logic for transient failures:

```typescript
async function sendMessageWithRetry(
  client: TravelSDKClient,
  vaspKeys: VaspKeys,
  messageData: MessageFormData,
  maxRetries: number = 3
): Promise<SendMessageResponse> {
  let lastError: Error | undefined;
  
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await client.sendMessageWithAuth(vaspKeys, messageData);
    } catch (error) {
      lastError = error as Error;
      
      // Don't retry validation errors
      if (error instanceof ValidationError) {
        throw error;
      }
      
      // Wait before retry (exponential backoff)
      if (attempt < maxRetries) {
        await new Promise(resolve => setTimeout(resolve, 1000 * attempt));
      }
    }
  }
  
  throw lastError || new Error('Failed to send message after retries');
}
```

### Batch Operations

Process multiple messages:

```typescript
async function sendMultipleMessages(
  client: TravelSDKClient,
  vaspKeys: VaspKeys,
  messages: MessageFormData[]
): Promise<SendMessageResponse[]> {
  // Authenticate once
  const token = await client.authenticate(vaspKeys);
  
  // Send all messages
  const promises = messages.map(message =>
    client.sendMessage(message, token.access_token)
  );
  
  return Promise.all(promises);
}
```

---

## Type Definitions

### Exported Types

```typescript
// Configuration
interface SDKConfig {
  endpoint: string;
  timeout?: number;
  headers?: Record<string, string>;
  debug?: boolean;
  logger?: (message: string, data?: any) => void;
}

// VASP Keys
interface VaspKeys {
  vasp_id: string;
  sig: KeyEntry;
  dpop: KeyEntry;
  enc: KeyEntry;
}

interface KeyEntry {
  priv?: JWK & { kid?: string; alg?: string };
  pub?: JWK & { kid?: string; alg?: string };
}

// Responses
interface AccessTokenResponse {
  access_token: string;
  token_type: string;
  expires_in: number;
  scope: string;
}

interface SendMessageResponse {
  messageId: string;
  createdAt: string;
}

interface GetMessageRawResponse {
  messageId: string;
  payloadJwe: string;
}

// Message Data (see Message Operations section for full structure)
type MessageFormData = z.infer<typeof MessageFormDataSchema>;
```

### Type Imports

```typescript
import type {
  SDKConfig,
  AccessTokenResponse,
  SendMessageResponse,
  GetMessageRawResponse,
  VaspKeys,
  MessageFormData
} from '@cokeeps/travel-rule-sdk';
```
---

## Troubleshooting

### Debug Mode

Enable debug logging to troubleshoot issues:

```typescript
const client = createTravelSDK({
  endpoint: 'https://api.example.com',
  debug: true, // Enables detailed logging
});
```

Debug output includes:
- Request method and URL
- Request headers
- Response status
- Error details

---

## Version History
- **0.0.4**: Errors and Verify
  - Added better error handling, and a build verification strip.
- **0.0.3**: prepublishOnly Update
  - Added prepublishOnly script to publish latest build.
- **0.0.2**: Bundler update
  - Added tsdown bundler
  - Dual build output (ESM + CJS)
- **0.0.1**: Initial release
  - OAuth 2.0 authentication
  - DPoP support
  - JWE encryption/decryption
  - IVMS101 message support
  - Full TypeScript support

---

## License

Travel Rule SDK is released under the [MIT License](https://opensource.org/licenses/MIT).

---

*Last updated: 2026*

