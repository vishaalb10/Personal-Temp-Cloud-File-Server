# FileNest

**FileNest is a temporary file-sharing web application that allows users to upload files and access them from different devices using a five-digit passkey.**

Instead of requiring users to create an account or register, FileNest provides a simple way to share files through a passkey.

Upload a file, receive a passkey, and use that passkey whenever you need to access the uploaded file.

**Website:** https://filenest.eu.cc

## Overview

FileNest is designed to make temporary file sharing straightforward.

Users can upload files through a web interface and associate them with a five-digit passkey. The passkey can then be used to retrieve, view, open, or delete the associated files from another device.

FileNest does not require users to create an account. Recently used passkeys can also be kept on the current device for convenience.

The application uses Cloudinary for file storage and a Java Spring Boot backend to handle application requests.

## Features

- **Simple file uploads:** Upload files by dragging and dropping them into the web page.
- **Five-digit passkeys:** Receive an automatically generated passkey or choose your own.
- **Cross-device access:** Retrieve uploaded files from different devices using the associated passkey.
- **File management:** View, open, and delete files associated with a passkey.
- **Recent passkeys:** Keep recently used passkeys on the current device.
- **Theme selection:** Switch between light and dark themes.
- **No account required:** Use the application without creating an account.

## How It Works

The basic file-sharing process works as follows:

1. **Upload a file:** Open the FileNest website and select a file or drag and drop it into the upload area.
2. **Generate or choose a passkey:** FileNest provides an automatically generated five-digit passkey. Users can also choose their own.
3. **Share the passkey:** Give the passkey to the person who needs access to the uploaded file.
4. **Retrieve the file:** Open FileNest on another device and use the passkey to access the associated files.
5. **Manage your files:** View, open, or delete files using the same passkey.

**Important:** Anyone who knows a passkey can access the files associated with it. A passkey should not be treated as a private user account or a guarantee of secure access.

## Technology Stack

FileNest is built using the following technologies:

| Technology | Purpose |
| --- | --- |
| Java 25 | Main programming language |
| Spring Boot 4 | Backend application framework |
| Cloudinary | File storage |
| HTML | Web page structure |
| Tailwind CSS | Frontend styling |
| Docker | Containerized application deployment |

The frontend is implemented as a single HTML page styled using Tailwind CSS.

## Running Locally

You can run FileNest locally by configuring your Cloudinary credentials and starting the Spring Boot application.

### 1. Configure environment variables

Set the following environment variables:

```bash
export CLOUDINARY_CLOUD_NAME=your_cloud_name
export CLOUDINARY_API_KEY=your_api_key
export CLOUDINARY_API_SECRET=your_api_secret
```

Replace the placeholder values with your Cloudinary credentials.

### 2. Start the application

Run the following command from the project directory:

```bash
./mvnw spring-boot:run
```

### 3. Open the application

Once the application starts, visit:

http://localhost:8080

### Docker

The included Dockerfile listens on the `PORT` environment variable, which defaults to `8080`.

## API Reference

FileNest exposes the following API endpoints for file operations.

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/upload` | Upload a file. An optional `passkey` can be provided. |
| `GET` | `/files/{passkey}` | Retrieve the list of files associated with a passkey. |
| `DELETE` | `/files/{passkey}/{publicId}` | Delete a specific file associated with a passkey. |

### API Operations

**Upload a file**

The upload endpoint accepts a file and optionally a passkey. If a passkey is not provided, the application can generate one automatically.

**Retrieve files**

The retrieval endpoint uses a passkey to identify and list the files associated with it.

**Delete a file**

The deletion endpoint uses the passkey and the file's public ID to identify the file to be deleted.

## Limitations and Important Notes

- The application's upload limit is **50 MB**.
- Cloudinary's free plan limits most non-video files to **10 MB**. Actual upload limits may therefore depend on the Cloudinary plan.
- Anyone with a valid passkey can access the files associated with it. Avoid using easily guessable passkeys.
- Uploaded files are **not automatically deleted**.
- Users are advised to delete shared files within seven days.
- A passkey is an access mechanism, not a replacement for proper authentication or confidential file storage.

## Responsible Use and Disclaimer

FileNest is intended for legitimate, lawful, and responsible file sharing.

Users are responsible for the files they upload, share, access, and distribute through the application.

Do not use FileNest to upload, store, share, or distribute:

- Illegal content or files prohibited under applicable Indian laws.
- Copyrighted material without the necessary authorization.
- Malware, viruses, or other malicious software.
- Files intended to facilitate fraud, harassment, cybercrime, or other unlawful activities.
- Private or confidential information belonging to others without their permission.

By using FileNest, users are expected to comply with applicable laws and regulations in India, including relevant provisions of the Information Technology Act, 2000, and applicable copyright laws.

The developer does not encourage or endorse the misuse of this application. Users are responsible for ensuring that their activities comply with applicable laws.

**Disclaimer:** FileNest is provided as a file-sharing utility. It should not be used as a permanent backup service or as a platform for storing sensitive or confidential information.

## Development Note

AI was used to help write the front-end code. I primarily developed the backend myself, with some AI assistance to understand concepts and implementation details.

Through this project, I gained practical experience with Java, Spring Boot, REST APIs, Cloudinary integration, and Docker. I also learned how frontend and backend components communicate, how to handle file operations, and how to debug and troubleshoot issues.

AI was also used as a learning tool to understand unfamiliar concepts and improve my problem-solving skills.
