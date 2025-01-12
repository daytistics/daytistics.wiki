#### Prerequisites  
- **Complete Installation** of the Project  
- **Google Cloud Account** (for Google OAuth)  
- **Apple Business Connect Account** (for Apple OAuth)  

## Google OAuth Setup  

### 1. Create a Google Cloud Project  
Create a new Google Cloud project by visiting [Google Cloud Console](https://console.cloud.google.com/projectcreate).  

### 2. Configure the Google Auth Platform  
Set up Google Auth by following the steps at [Google Auth Overview](https://console.cloud.google.com/auth/overview/create).  

### 3. Create OAuth Clients  

You need to create 2–3 OAuth clients based on the platforms you want to support (preferably **iOS** and **Android**).  
Create the clients by visiting the [Google OAuth Clients Page](https://console.cloud.google.com/auth/clients/create).  

> [!IMPORTANT]
> Use the exact configuration shown in the images below (except for "Name" and "SHA-1 certificate fingerprint").  

#### Web Client Configuration  
![Web Client Example](https://github.com/user-attachments/assets/26d300a2-69a5-4b56-adf5-e6abbd0d4349)  

#### iOS Client Configuration  
![iOS Client Example](https://github.com/user-attachments/assets/3d9eb015-9497-4eed-82c2-69c632c0392d)  

#### Android Client Configuration  

Before creating the Android client:  
1. Open your terminal.  
2. Navigate to the `daytistics/android` directory in the repository.  
3. Run the following command:  

```sh
./gradlew signingReport
```  

You will see an output similar to the example below, printed multiple times.  

![SHA-1 Example](https://github.com/user-attachments/assets/e459bf49-7571-42df-bbc3-3e2bdb12d85a)  

Copy the `SHA-1` value (e.g., `12:34:56:78:9A:BC:DE:F0:12:34:56:78:9A:BC:DE:F0:12:34:56:78`). Use this value to configure the "SHA-1 certificate fingerprint" in your Android client settings.  

![Android Client Example](https://github.com/user-attachments/assets/afa021f9-4b87-4d2d-9339-d42ba90c5229)  

### 4. Configure Environment Variables  

To enable Google OAuth, set the required environment variables in the `daytistics/.env` file. You can find these values on the details page for each OAuth client.  

> [!TIP]
> The client ID and client secret are available in the "Details" section of each client.   

#### Variables to Configure  

- **`SUPABASE_AUTH_EXTERNAL_GOOGLE_WEB_ID`**  
  Set this to the client ID of your **web client**.  

- **`SUPABASE_AUTH_EXTERNAL_GOOGLE_WEB_SECRET`**  
  Set this to the client secret of your **web client**.  

- **`SUPABASE_AUTH_EXTERNAL_GOOGLE_IOS_ID`**  
  Set this to the client ID of your **iOS client**.  

- **`SUPABASE_AUTH_EXTERNAL_GOOGLE_IOS_ID_REVERSED`**  
  Reverse the client ID of your **iOS client**.  

**Example:**  

If your client ID is:  
```
558497355278-iha786876tzm87xmn1ruatm49n87123.apps.googleusercontent.com  
```  
The reversed value will be:  
```
com.googleusercontent.apps.558497355278-iha786876tzm87xmn1ruatm49n87123  
```  

### 5. Run the Application  

Run the Flutter application with the following additional argument:  

```sh
--dart-define-from-file=.env
```  

---

🎉 **Done!** Google OAuth should now be fully configured.