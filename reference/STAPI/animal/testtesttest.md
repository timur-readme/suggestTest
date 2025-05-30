---
title: TestTestTest
deprecated: false
hidden: false
metadata:
  robots: index
---
# Security

Learn how to set up the headers for making API requests, and encrypt sensitive information.

Each request to the dLocal API must include a signature. The signature is necessary to verify that the information that is being sent is valid and secure. 

# Signature

## Required information

- [x] **API credentials**. Access the dLocal Merchant Dashboard with your dLocal account to <a href="https://dashboard.dlocal.com/settings/integration" target="_blank">obtain your API keys credentials</a>.
- [x] **Custom information**. Calculate and complete the necessary data such as the payment date information.
- [x] **Hash**. Convert all the information (letters and numbers) into an encrypted output of a fixed length using the HMAC-SHA256 algorithm.

## How does it work

All calls to the Payins API should be signed using the HMAC-SHA256 algorithm, and the contents of the signature included in the `Authorization` header as documented below. This header should have as prefix the signature version and the hash function used, which is currently **V2-HMAC-SHA256**.

## Headers

<HTMLBlock>{`
<table style="width: 100%; border-collapse: collapse;">
<thead>
<tr>
  <th style="border: 1px solid #ddd; padding: 8px;">Header</th>
  <th style="border: 1px solid #ddd; padding: 8px;">Type</th>
  <th style="border: 1px solid #ddd; padding: 8px;">Description</th>
</tr>
</thead>
<tbody>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p><code>X-Date</code></p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>String</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>ISO8601 Datetime with Timezone. Eg: <code>2018-07-12T13:46:28.629Z</code>.</p>
</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p><code>X-Login</code></p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>String</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>Sent as a header to identify the merchant making the request. Find your keys in the <a href="https://dashboard.dlocal.com/settings/integration" target="_blank">Merchant Dashboard</a>.</p>
</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p><code>X-Trans-Key</code></p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>String</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>Sent as a header along with <code>x-login</code> to authenticate the request. Find your keys in the <a href="https://dashboard.dlocal.com/settings/integration" target="_blank">Merchant Dashboard</a>.</p>
</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p><code>Content-Type</code></p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>String</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>Always complete <code>application/json</code></p>
</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p><code>X-Version</code></p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>String</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>Current API Version number: <code> 2.1</code></p>
</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p><code>User-Agent</code></p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>String</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>Used to identify the application type, operating system, software vendor, or software version of the requesting software user agent.</p>
</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p><code>Authorization</code></p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>String</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>Use the <a href="ref:payins-security#required-information">required information</a> mentioned before and set this field with the following structure: V2-HMAC-SHA256, Signature: &lt;hmac(<code>secretKey</code>, &quot;<code>X-Login</code>+<code>X-Date</code>+<code>RequestBody</code>&quot;)&gt;</p>
</td>
</tr>
</tbody>
</table>
`}</HTMLBlock>


> ℹ️ Secret key credential
> 
> Do not forget to use your Secret key for masking your signature. Read more information in the [Get your API test credentials](doc:get-api-credentials) section.

## Example Request

```json
curl -X POST \
   -H 'X-Date: {x-date}' \
   -H 'X-Login: {x-login}' \
   -H 'X-Trans-Key: {x-trans-key}' \
   -H 'Content-Type: application/json' \
   -H 'X-Version: 2.1' \
   -H 'User-Agent: MerchantTest / 1.0 ' \
   -H 'Authorization: V2-HMAC-SHA256, Signature: {Signature}' \
   -d '{body}'
    https://api.dlocal.com/payments
```

## Examples of HMAC signature generation

Our GitHub repository hosts a variety of signature examples, which can be a valuable resource for understanding implementation details and for reference in your development process.

[Check out signature examples on GitHub > ](https://github.com/tam-dlocal/Starter-Code-Examples)

```javascript Java
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.security.InvalidKeyException;
import java.security.NoSuchAlgorithmException;
import java.util.Formatter;
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;

public final class SignatureCalculator {

    private static final String HMAC_ALGORITHM = "HmacSHA256";
    private static final String CHARSET = "UTF-8";

    public static String calculateSignature(String x_Login, String x_Date, String secretKey, String body)
        throws IOException, InvalidKeyException, NoSuchAlgorithmException {

        // Create byte array with the required data for the signature.
        ByteArrayOutputStream bout = new ByteArrayOutputStream();
        bout.write(x_Login.getBytes(CHARSET));
        bout.write(x_Date.getBytes(CHARSET));
        bout.write(body.getBytes(CHARSET));

        // Calculate the signature.
        SecretKeySpec signingKey = new SecretKeySpec(secretKey.getBytes(), HMAC_ALGORITHM);
        Mac mac = Mac.getInstance(HMAC_ALGORITHM);
        mac.init(signingKey);
        byte[] signature = mac.doFinal(bout.toByteArray());

        // Create a String with the signature value.
        Formatter formatter = new Formatter();
        for (byte b : signature) {
            formatter.format("%02x", b);
        }
        return formatter.toString();
    }
}
```
```javascript PHP
$signature = hash_hmac("sha256", "$X-Login$X-Date$RequestBody", $secretKey);
```
```javascript Python
signature = hmac.new(secretKey, X-Login+X-Date+RequestBody, hashlib.sha256).hexdigest()
```
```javascript Ruby
signature = OpenSSL::HMAC.hexdigest('sha256', secretKey, $X-Login + $X-Date + RequestBody)

```
```typescript Typescript
import * as crypto from 'crypto';

class SignatureCalculator {
    calculateSignature(timestamp: string, body?: string): string {
        let message: string = process.env.DLOCAL_X_LOGIN + timestamp;

        if (body) {
            message += body;
        }

        const hmac = crypto.createHmac('sha256', process.env.DLOCAL_SECRET_KEY);
        hmac.update(message, 'utf-8');
        const signature: string = hmac.digest('hex');

        return `V2-HMAC-SHA256, Signature: ${signature}`;
    }
}

// Example usage
const calculator = new SignatureCalculator();
const timestamp = new Date().toISOString(); // Corrected the timestamp
const body = "yourRequestBody";
const result = calculator.calculateSignature(timestamp, body);
console.log(result);
```
```javascript Javascript
function calculateSignature(timestamp, body) {
    let message = process.env.DLOCAL_X_LOGIN + timestamp;

    if (body) {
        message += body;
    }

    const hmac = crypto.createHmac('sha256', process.env.DLOCAL_SECRET_KEY);
    hmac.update(message, 'utf-8');
    const signature = hmac.digest('hex');

    return `V2-HMAC-SHA256, Signature: ${signature}`;
}

// Example usage
const timestamp = new Date().toISOString(); // Set timestamp to current time
const body = "yourRequestBody";
const result = calculateSignature(timestamp, body);
console.log(result);
```
```csharp C#
static string SignatureCalculator(string x_Login, string x_Date, string secretKey, string body)
    {
        string concatenatedData = x_Login + x_Date + body;
        byte[] data = Encoding.UTF8.GetBytes(concatenatedData);
        byte[] keyBytes = Encoding.UTF8.GetBytes(secretKey);

        using (var hmacsha256 = new HMACSHA256(keyBytes))
        {
            byte[] hashBytes = hmacsha256.ComputeHash(data);
            StringBuilder signatureBuilder = new StringBuilder();

            foreach (byte b in hashBytes)
            {
                signatureBuilder.Append(b.ToString("x2"));
            }

            return signatureBuilder.ToString();
        }
    }
```

> ℹ️ Signature testing
> 
> We strongly suggest testing your generated signature by [making a test payment](doc:make-a-test-payment) to make sure your signature is working before moving forward with the integration.

***

# Sensitive data encryption

Credit Card data, such as `number` and `cvv`, can be encrypted inside the JSON Request Body using <a href="https://tools.ietf.org/html/rfc7516" target="_blank">JWE</a>. This standard is being widely used in the market, and <a href="https://tools.ietf.org/html/rfc7516" target="_blank">most programming languages have libraries</a> to support it.  
The following parameters can be encrypted and added to a `encrypted_data` field:

## Properties

| Property | Type   | Description               |
| :------- | :----- | :------------------------ |
| `cvv`    | String | Credit card security code |
| `number` | String | Credit card number        |

## Example Credit Card Encrypted Body

```json
"card": {
    "holder_name": "Thiago Gabriel",
    "expiration_month": 10,
    "expiration_year": 2040,
    "encrypted_data": "[encrypted JSON goes here]"
}
```

The encryption flow is the following: 

1. dLocal creates an RSA key pair and issue a certification with a 3rd party authority.
2. dLocal shares the public key to the merchant using an encrypted method.
3. The merchant uses this public key to encrypt the `number` and `cvv` into a JSON using JWE, and send it in the API request within the `encrypted_data` field. The rest of the requests can be sent unencrypted.
4. dLocal decrypts the message using the private key. 

***

# Additional request headers

## Idempotent Requests

To **ensure that a request is processed only once**, even if it is retried due to a timeout or network issue, you can include the `X-Idempotency-Key` header in your request.

**Idempotency keys are valid for 7 days.** During this period, repeated requests with the same key will return the original response, preventing duplicate operations. Once the key expires, subsequent requests will be treated as new and may trigger the operation again.

To perform an idempotent request, provide an additional  `X-Idempotency-Key` header to the request.

<HTMLBlock>{`
<table style="width: 100%; border-collapse: collapse;">
<thead>
<tr>
  <th style="border: 1px solid #ddd; padding: 8px;">Header</th>
  <th style="border: 1px solid #ddd; padding: 8px;">Type</th>
  <th style="border: 1px solid #ddd; padding: 8px;">Description</th>
</tr>
</thead>
<tbody>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p><code>X-Idempotency-Key</code></p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>String</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>A unique key used to make the request idempotent. Optional.<br><br>TTL: 7 days.<br>Max length: 42 characters.</p>
</td>
</tr>
</tbody>
</table>
`}</HTMLBlock>


### Example Request

```json
curl -X POST \
   -H 'X-Date: {x-date}' \
   -H 'X-Login: {x-login}' \
   -H 'X-Trans-Key: {x-trans-key}' \
   -H 'Content-Type: application/json' \
   -H 'X-Version: 2.1' \
   -H 'User-Agent: MerchantTest / 1.0 ' \
   -H 'X-Idempotency-Key: {Idempotency-Key}' \
   -H 'Authorization: V2-HMAC-SHA256, Signature: {Signature}' \
   -d '{body}'
    https://api.dlocal.com/payments
```

***

## Payment source

Include the `X-Dlocal-Payment-Source` header in your request to specify the entity managing the payment.

> Only for Payment Orchestrators, PSPs & Gateways.

<HTMLBlock>{`
<table style="width: 100%; border-collapse: collapse;">
<thead>
<tr>
  <th style="border: 1px solid #ddd; padding: 8px;">Header</th>
  <th style="border: 1px solid #ddd; padding: 8px;">Type</th>
  <th style="border: 1px solid #ddd; padding: 8px;">Description</th>
</tr>
</thead>
<tbody>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p><code>X-Dlocal-Payment-Source</code></p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>String</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>Used to identify the party requesting the payment. Should always have the same value.<br><br>Max. length: 100 characters.</p>
</td>
</tr>
</tbody>
</table>
`}</HTMLBlock>


### Example Request

```json
curl -X POST \
   -H 'X-Date: {x-date}' \
   -H 'X-Login: {x-login}' \
   -H 'X-Trans-Key: {x-trans-key}' \
    -H 'Content-Type: application/json' \
    -H 'X-Version: 2.1' \
    -H 'X-Dlocal-Payment-Source: {PaymentSourceName}', \
    -H 'User-Agent: MerchantTest / 1.0 ' \
   -H 'Authorization: V2-HMAC-SHA256, Signature: {Signature}' \
    -d '{body}'
    https://api.dlocal.com/payments
```