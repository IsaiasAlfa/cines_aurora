# Cines Aurora: management system for a cinema chain

Capstone project for Software Engineering and Databases, University of Costa Rica, second semester of 2026.

## Description

A web application to manage a cinema chain called Cines Aurora. The chain needs to administer its employees, candy store products, movie listings, theaters and screenings, so that customers can buy tickets or snacks remotely and have an organized experience. The system also has customer accounts for a personalized service, and administrators can view the metrics of their assigned cinema to plan the business better.

## Authors

Developed as a team by the NID group:

- **Isaías Alberto Alfaro Ugalde** ([@IsaiasAlfa](https://github.com/IsaiasAlfa)): movie management and images in OCI, authentication and permissions with JWT, Google sign-in, seat selection, payments with ONVO and PayPal, email receipts and refunds.
- **Rair Darío Gómez Bernal**: branches, theaters, screenings, discounts, purchase history, recommendations, metrics and user profile.
- **Nathalie Alfaro** ([@NathalieAlfaroQ](https://github.com/NathalieAlfaroQ)): account creation, sign-in, password recovery and change, employee management and the initial website.

The commit history keeps the original author of every change.

### About this repository

This is a portfolio copy maintained by Isaías Alfaro. The original repository belongs to the team. The work logs, the course assignment and the local configuration files are left out here.

### Rights

The code belongs to its authors, each for their own contribution. It is published as an academic sample; no license to use, copy or distribute it is granted.

## Use of AI in this repository

Claude (Anthropic), through Claude Code, was used to prepare this portfolio copy from the team's repository:

- **History cleanup:** the local configuration files, the work logs, the course assignment and a Jira document were removed from every commit. The author and date of the remaining commits were kept; commits that only contained those files disappeared.
- **Security review:** the whole resulting history was searched for keys and sensitive files.
- **README:** the sections on authors, rights and use of AI were written with it, and the document was translated from Spanish. The summary of contributions was based on the commit messages. University ID numbers and the Jira link were also removed.
- **Configuration:** the SonarQube analysis was removed, since it depended on the original repository's account.

The application code was not modified in this preparation: it is the same as the team's final version.

## Low-fidelity prototype in Figma

https://www.figma.com/design/zvC2S2bIoiGgl8rrNnKPOt/Prototipo-baja-fidelidad-NID?node-id=0-1&t=AB4ugd05wKud1FHw-1

## Technologies

- **Client:** Vite, React and Tailwind CSS v4.
- **Server:** Node.js with Express (ESM modules) and the `oracledb` driver.
- **Database:** Oracle Autonomous Database on Oracle Cloud Infrastructure (OCI), connected through a Wallet.

## Project structure

The code lives in the `sistema-web/` folder, a monorepo with a root `package.json` that orchestrates the client and the server.

```
sistema-web/
├── cliente/            Web interface (Vite + React + Tailwind)
├── servidor/           API with Express
└── package.json        Scripts to install and run everything
```

## Requirements

- A recent LTS version of Node.js, and npm.
- A user and schema of your own in the project's Oracle database.
- The database Wallet, along with the password it was downloaded with.
- A Google project for third-party authentication.
- Test keys for the team's ONVO account (card payments).
- Credentials for the team's PayPal sandbox app and its test buyer account.
- SMTP email account details, to send emails (temporary password and purchase receipts).

## Database setup

Each member develops on their own schema, so tests and mistakes do not affect the cinema's official schema.

1. Open Database Actions with **your** user and open a SQL worksheet.
2. Run the contents of `sistema-web/servidor/baseDatos/esquema.sql`.
3. IDs are generated automatically (`IDENTITY`), so they are **not** sent in `INSERT` statements. The only exceptions are `PROVINCIAS` and `CANTONES`, where the ID can be set manually. The script only creates the structure; it does not include data.
4. Run `sistema-web/servidor/baseDatos/cambios_pago.sql` (see [Card payments](#card-payments-onvo)). It can be run several times: it only applies what is missing.

## Server setup

1. **Wallet.** Download it from the OCI console or request it from a team member over a private channel. Unzip it into `sistema-web/servidor/wallet/`.
2. **Environment variables.** Copy the template and fill in your details:

```bash
   cp sistema-web/servidor/.env.example sistema-web/servidor/.env
```

Each variable is explained in `.env.example`. Always use the user of **your** schema, never `ADMIN` or the official schema.

The wallet and the `.env` file contain credentials: **they must never be pushed to the repository**. Both are included in `.gitignore`.

## Movie images (OCI Object Storage)

Posters and banners are not stored in the database or in the repository. The images live in an OCI Object Storage bucket, and the database only stores the object's **key** (columns `CLAVE_POSTER` and `CLAVE_BANNER` of `PELICULAS`). The public URL is built from the bucket's base URL plus that key.

The bucket is public for reading, but **does not allow listing its contents**: an image can only be viewed by knowing its exact URL. Uploading and deleting require credentials, which only the server has.

### Local OCI Object Storage setup (each member)

Each member uses their **own** API key. Keys are not shared.

1. **Access.** Ask the tenancy administrator for a user and permissions on the development bucket.
2. **Generate your API key.** In the OCI console, go to the profile icon → *My profile* → *API keys* → *Add API key* → *Generate API key pair*. Download the private key (it can only be downloaded at that moment) and copy the *Configuration file preview* before closing the window.
3. **Store the key outside the project:**

```bash
   mkdir -p ~/.oci
   mv ~/Downloads/<file>.pem ~/.oci/nid_api_key.pem
   chmod 600 ~/.oci/nid_api_key.pem
```

4. **Create `~/.oci/config`** with what you copied, adjusting `key_file`:

```ini
   [DEFAULT]
   user=ocid1.user.oc1..<...>
   fingerprint=<...>
   tenancy=ocid1.tenancy.oc1..<...>
   region=us-ashburn-1
   key_file=~/.oci/nid_api_key.pem
```

   Then run `chmod 600 ~/.oci/config`. On Windows the folder is `C:\Users\<user>\.oci\`, and it is best to write the full path in `key_file`.

5. **Variables in `servidor/.env`** (the template is in `servidor/.env.example`):

```env
   OCI_CONFIG_PROFILE=DEFAULT
   OCI_REGION=us-ashburn-1
   OCI_NAMESPACE=<ask the team>
   OCI_BUCKET=<ask the team>
```

6. **Test it.** If any `OCI_*` variable is missing when the server starts, it stops with a message saying which ones.

| Code | When |
|---|---|
| `200` | Returns `{ "url": "..." }` with the public URL. |
| `400` | Invalid id or type, no file was sent, or the file is not a valid JPEG/PNG/WebP image. |
| `404` | The movie does not exist. |
| `413` | The image is larger than 5 MB. |

## Google sign-in

Google sign-in is **for customers only**. Employees and administrators still sign in with email and password. The Google button gives the client a token signed by Google; the server verifies it and, if it is valid, responds with the same JWT used by the rest of the system.

Google accounts are stored in the `CREDENCIALES_GOOGLE` table, separate from `CREDENCIALES`, because the latter requires a password hash and salt and these accounts have no password.

### Local Google setup (each member)

1. **Client ID.** Request it from the team over a private channel. It is the same for everyone and is not a secret, but it is not pushed to the repository either.
2. **Test user.** While the Google app is in "Testing" mode, only accounts added as *test users* on the OAuth consent screen can sign in. Ask for your Gmail address to be added.
3. **Environment variables.** Add the same value in both files (the templates are in the `.env.example` files):

```env
   # servidor/.env
   GOOGLE_ID_CLIENTE=<client-id>.apps.googleusercontent.com

   # cliente/.env
   VITE_GOOGLE_ID_CLIENTE=<client-id>.apps.googleusercontent.com
```

   If they do not match, the server rejects the tokens. After changing `cliente/.env`, **restart** `npm run dev`, because Vite only reads that file on startup.

4. **Test it.** With the server running, go to the sign-in page and press the Google button. Then enter the email address previously added to *test users*.

Google only accepts `http://localhost` or a domain with HTTPS as an authorized origin (it does not accept IP addresses). Google sign-in therefore works locally, while the virtual machine will need a domain with a valid certificate.

| Code | When |
|---|---|
| `200` | Returns `{ mensaje, token, usuario }`, in the same form as the regular sign-in. |
| `400` | The Google credential was not sent. |
| `401` | The credential is invalid, expired or from another application, or the email is not verified. |

## Card payments (ONVO)

Customers pay for their tickets with a credit or debit card through [ONVO](https://docs.onvopay.com), a Costa Rican payment gateway. The project uses the team's account in **test mode**: payments are real at a technical level, but no money moves.

A purchase works like this:

1. The browser registers the card **directly with ONVO** using the publishable key and receives a payment method id. The number and CVV **never** go through our server.
2. The client sends that id to the server (`POST /api/compras`), which validates the selection again and calculates the total.
3. The server saves the invoice and its tickets **without committing** the transaction, charges through ONVO and only then commits. If the seat has already been sold, the purchase stops **before** charging. If something fails after charging, the payment is refunded.
4. Once the purchase is saved, the receipt is emailed: a PDF with a QR code per ticket. If the email fails, the purchase is still valid and the customer can download the tickets on screen.

Only **customers** can buy. If the customer asks for it, the card is saved for future purchases (`METODOS_PAGO_CLIENTE` stores the id given by ONVO, the brand and the last 4 digits, never the full number).

### Local payment setup (each member)

1. **ONVO keys.** Request them from the team over a private channel. Use only test keys (they start with `onvo_test_`), never the `onvo_live_` ones.
2. **Email.** The server needs the `SMTP_*` variables to send receipts (the same ones used for the temporary password email).
3. **Environment variables** (the templates are in the `.env.example` files):

```env
   # servidor/.env
   ONVO_LLAVE_SECRETA=onvo_test_secret_key_...
   SMTP_HOST=<SMTP server>
   SMTP_PORT=587
   SMTP_USER=<user>
   SMTP_PASS=<password>
   SMTP_FROM="Cines Aurora <email@example.com>"

   # cliente/.env
   VITE_ONVO_LLAVE_PUBLICA=onvo_test_publishable_key_...
```

   The **secret** key only goes on the server: it can be used to charge and refund. The **publishable** key can go in the client.

   If `ONVO_LLAVE_SECRETA` or any `SMTP_*` variable is missing on startup, the server stops with a message saying which one. After changing `cliente/.env`, **restart** `npm run dev`.

4. **Dependencies.** The server uses `qrcode`, `pdfkit` and `dejavu-fonts-ttf` (the PDF font, because the standard fonts lack the ₡ symbol). They are installed with `npm run instalar-todo`.
5. **Test it.** Sign in with a **customer** account (if you already had a session open, sign out and back in), choose a screening, select seats and tickets, and pay with a test card.

### Test cards

Any name, any future expiration date and any CVV valid for the brand (3 digits; 4 for Amex).

| Number | Brand | Result |
|---|---|---|
| `4242 4242 4242 4242` | Visa | Payment approved |
| `5555 5555 5555 4444` | Mastercard | Payment approved |
| `3782 822463 10005` | American Express | Payment approved |
| `4000 0000 0000 0002` | Visa | Payment declined |
| `4000 0000 0000 0127` | Visa | ONVO rejects the card when registering it |
| `4000 0000 0000 0119` | Visa | Processor error |
| `4000 0000 0000 3220` | Visa | Requests 3DS authentication (treated as declined) |

Payments appear in the ONVO dashboard, in test mode.

### Routes

All of them require a session with the `CLIENTE` role.

| Route | What it does |
|---|---|
| `POST /api/compras` | Buys the tickets. Receives `{ idProyeccion, asientos, boletos }` plus `{ idMetodoPago, guardarMetodo }` for a new card, or `{ usarTarjetaGuardada: true }`. |
| `GET /api/compras/metodo-pago` | The customer's saved card (`{ metodoPago: null }` if there is none). |
| `GET /api/compras/:idFactura/boletos` | PDF of the tickets of one of the customer's purchases. |

| Code | When |
|---|---|
| `201` | Purchase completed. Returns `{ idFactura, total, referencia, correoEnviado, metodoGuardado }`. |
| `400` | Invalid data, there is no saved card, or the saved card has expired. |
| `401` | No session, or the session was started before this change (sign in again). |
| `402` | The card was declined. |
| `403` | The account is not a customer account. |
| `404` | The screening or purchase does not exist, or the purchase belongs to another customer. |
| `409` | A seat has already been sold. Nothing is charged. |
| `502` | Could not communicate with ONVO. |

### Common problems

- **The payment fails without reaching the server.** Check `VITE_ONVO_LLAVE_PUBLICA` and restart `npm run dev`. In the browser's developer tools (*Network* tab), the request to `api.onvopay.com` should respond with `200`.
- **`401` from ONVO.** The key was copied incorrectly or is a live-mode key.
- **"Tu sesión no es válida para comprar"** (your session is not valid for buying). The token predates the change that added `idCliente`: sign out and back in.
- **The purchase goes through, but the email does not arrive.** Check the `SMTP_*` variables and the server's terminal. The purchase is still valid and the tickets can be downloaded on screen.

## PayPal payments

Customers can also pay with their PayPal account. The project uses the PayPal **sandbox**: the accounts, money and payments are all for testing.

PayPal **does not accept Costa Rican colones**, so the charge is made in US dollars at a fixed exchange rate (`TIPO_CAMBIO_DOLAR`). The invoice is saved in colones, as with cards.

A purchase works like this:

1. When the PayPal button is pressed, the server validates the selection, converts the total to dollars and creates an **order** in PayPal (`POST /api/compras/paypal/ordenes`). Nothing is saved in the database yet.
2. The PayPal window opens and the customer **approves** the payment. Approving does not move money.
3. The server looks up the order and checks that it is approved, that the amount is as expected and that it matches the same selection (a fingerprint of the selection is stored in the order). It then saves the invoice without committing, **captures** the order (this is when the charge happens) and commits (`POST /api/compras/paypal/ordenes/:idOrden/captura`). If a seat was sold while the customer was in PayPal, the purchase stops **before** the capture.
4. The receipt is emailed, as with cards.

If the customer closes the PayPal window or cancels, or if PayPal declines the payment, they return to the payment screen with the message "La transacción fue cancelada o no pudo completarse." (the transaction was canceled or could not be completed) and nothing is charged.

### Local PayPal setup (each member)

1. **Credentials.** Request from the team, over a private channel, the sandbox app's *Client ID* and *Secret*, and the email and password of the **Personal test account** (`...@personal.example.com`). That account is used to sign in to the PayPal window to "pay"; never use a real account.
2. **Environment variables** (the templates are in the `.env.example` files):

```env
   # servidor/.env
   PAYPAL_ID_CLIENTE=<client-id>
   PAYPAL_SECRETO_CLIENTE=<secret>
   TIPO_CAMBIO_DOLAR=505

   # cliente/.env
   VITE_PAYPAL_ID_CLIENTE=<client-id>
```

   The *Client ID* is the same in both files and is not a secret. The *Secret* only goes on the server. `TIPO_CAMBIO_DOLAR` is the number of colones per dollar; update it when needed.

   If any of the three server variables is missing on startup, the server stops with a message saying which one. After changing `cliente/.env`, **restart** `npm run dev`.

3. **Dependencies.** The client uses `@paypal/react-paypal-js`. It is installed with `npm run instalar-todo`.
4. **Test it.** Sign in with a **customer** account, choose a screening and seats, select **PayPal** and press the yellow button. In the PayPal window, sign in with the Personal test account and approve. To test cancellation, close the window without approving.

### Routes

They require a session with the `CLIENTE` role. Both receive `{ idProyeccion, asientos, boletos }`.

| Route | What it does |
|---|---|
| `POST /api/compras/paypal/ordenes` | Creates the order in PayPal. Returns `{ idOrden }`. |
| `POST /api/compras/paypal/ordenes/:idOrden/captura` | Verifies the order and completes the purchase. Returns `{ idFactura, total, referencia, correoEnviado }`. |

| Code | When |
|---|---|
| `201` | Order created or purchase completed. |
| `400` | Invalid data, or the order does not match the selection (different amount or seats). |
| `402` | The payment was canceled, was not approved or was declined by PayPal. |
| `409` | A seat has already been sold. Nothing is charged. |
| `502` | Could not communicate with PayPal. |

### Common problems

- **The PayPal button does not appear.** Check `VITE_PAYPAL_ID_CLIENTE` and restart `npm run dev`; the browser console warns if it is missing.
- **The PayPal window does not open.** The browser may be blocking pop-ups for `localhost`.
- **"La orden de PayPal no corresponde a esta compra"** (the PayPal order does not match this purchase). The exchange rate or the selection changed between creating the order and capturing it. Press the PayPal button again.
- **The payment appears in dollars in PayPal.** This is expected: PayPal does not accept colones.

## Never push to the repository

- The private key (`.pem`) and `~/.oci/config`.
- The Google project ID.
- The ONVO keys, especially the secret one.
- The PayPal *Secret* and the credentials of the test accounts.
- Test images.

## Running the project

From the `sistema-web/` folder:

```bash
npm run instalar-todo   # installs the root, client and server dependencies
npm run dev             # starts the client and the server at the same time
```

By default, the client runs on `http://localhost:5173` and the server on port `5000`. Vite redirects API requests to the server through a proxy. Open `http://localhost:5173` in the browser.

To run them in separate terminals:

- In `sistema-web/servidor`, start the server with `node src/index.js`.
- In `sistema-web/cliente`, start the client with `npm run dev`.

## Credits

- **Email template** (`servidor/src/plantillas/plantillaCorreo.js`): based on [Free Responsive HTML Email Template](https://github.com/leemunroe/responsive-html-email-template) by Lee Munroe, under the MIT license. A header with the cinema's branding was added, and the call-to-action button and unsubscribe link were removed. The license notice is at the top of the file.
