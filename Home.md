# How to Make an mTLS Request Through Your Browser

Mutual Transport Layer Security (mTLS) is a security protocol that provides authentication and encryption between clients and servers. With mTLS, both the client and server authenticate each other using digital certificates. This ensures that only authorized parties can communicate, making it an effective security measure for online transactions.

In this blog post, we'll provide you with a step-by-step guide on how to perform an mTLS connection from your browser.



If you have a server that requires you to authenticate with your certificates, you can easily make a request via curl. However, if you want to use your browser to make the request, you'll need to import the certificates into your certificate store.

Here are the steps to make an mTLS request through your browser:

## Step 1: Convert the Certificates
To use your certificates with your browser, you'll need to convert them into the pfx/pkcs12 format. You can do this using the following commands in Ubuntu 16.04:

`cat /path/to/cert.pem /path/to/key.pem > pkcs12.pem # combine both private & public key.`
`openssl pkcs12 -in /path/to/pkcs12.pem -export -out pkcs12.p12 # convert it into pkcs12 format`

## Step 2: Import the Certificates
Once you have converted your certificates, you'll need to import them into your browser's certificate store.

### In Google Chrome:

Open the Chrome menu and select "Settings".
Click "Advanced" at the bottom of the page.
Under "Privacy and security", click "Manage certificates".
Click "Import".
Browse to the location where you saved the pkcs12.p12 file.
Enter the password you used to encrypt the file.
Click "OK" to import the certificate.

### In Mozilla Firefox:

Open the Firefox menu and select "Options".
Click "Privacy & Security" on the left-hand side.
Scroll down to the "Certificates" section and click "View Certificates".
Click "Import".
Browse to the location where you saved the pkcs12.p12 file.
Enter the password you used to encrypt the file.
Click "OK" to import the certificate.

### In macOS:

Double-click the pkcs12.p12 file to open it.
Enter the password you used to encrypt the file.
The certificate will open in Keychain Access.
Drag and drop the certificate to the "System" keychain under "My Certificates".

## Step 3: Make the Request
Now that you have imported your certificates into your browser, you can make the mTLS request by navigating to the URL that requires authentication. When you access the API via your browser (e.g., https://my-mtls.server.net/api), you will be asked to choose the certificate to use for authentication. Simply select the certificate you imported in Step 2 and click "OK".

By following these simple steps, you can make an mTLS request through your browser and access secure resources on the server.
