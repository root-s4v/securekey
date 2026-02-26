# SecureKey Messenger

SecureKey Messenger is a simple and secure public key encrypted messaging application built with Streamlit and PyNaCl. It allows users to generate cryptographic keypairs, encrypt messages for specific recipients, and decrypt messages intended for them. All encryption and decryption happen locally in your browser.

## Features

* **Keypair Management**: Generate random X25519 keypairs, create deterministic keys from a passphrase, or import existing private keys.
* **Local Processing**: Your private key never leaves your device. All cryptographic operations are performed locally.
* **Public Key Sharing**: Easily share your public key via text or a generated QR code.
* **Message Encryption**: Encrypt text messages using the recipient's public key. The output is a downloadable JSON file.
* **Message Decryption**: Decrypt messages by uploading your private key and the encrypted JSON file.

## Prerequisites

Make sure you have Python 3.8 or higher installed on your system.

## Installation

1. Clone this repository or download the source code.
2. Navigate to the project directory:
   ```bash
   cd secure-key-main
   ```
3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

Start the application by running the following command:

```bash
streamlit run app.py
```

The application will open in your default web browser. You will see three main tabs:

### 1. Generate or Import Keypair
* Choose to generate a new random keypair, derive one from a secret passphrase, or import an existing `private_key.json` file.
* Once generated, download your private key and keep it safe. Do not share it with anyone.
* Share your public key with others so they can send you encrypted messages. You can copy the text or show them the QR code.

### 2. Encrypt and Send Message
* Paste the recipient's public key into the designated field.
* Type your message.
* Click to encrypt the message. You can then download the resulting `encrypted_message.json` file and send it to the recipient via email, file share, or any other method.

### 3. Decrypt Received Message
* To read a message sent to you, upload your `private_key.json` file.
* Upload the `encrypted_message.json` file you received.
* Click to decrypt and read your secure message.

## Security Overview

SecureKey Messenger uses the Curve25519 (X25519) algorithm for public key cryptography, implemented via the PyNaCl library. This ensures modern and robust security for your messages. 

Please remember that the security of your messages depends entirely on keeping your private key secret. If you lose your private key, you will not be able to decrypt any messages sent to you. If someone else gains access to your private key, they can read your messages.

## License

Please refer to the LICENSE file in the repository for more information.
