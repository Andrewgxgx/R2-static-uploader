# R2-static-uploader
I got tired of trying to find a simple yet effective UI just for a catbox style drag and drop and copy link service to host. So I made my own!

It is a vibecoded application, which can be deployed on any serverless service, vercel is recommended but I tried it on coolify and it works! Btw I just needed like a quick UI for sharing memes, got tired of using catbox.moe and their unreliable service. I will probably make a better app later this year but uhhh i lowk need this right now - 9th May 


# Quick Setup

1. clone or fork this repo
2. go to ur serverless service or add .env files

```python
R2_ACCESS_KEY_ID =  # ur key id
R2_SECRET_ACCESS_KEY=  # ur api access key
R2_ENDPOINT= # ur endpoint
R2_BUCKET_NAME= # ur bucket name 
R2_PUBLIC_DOMAIN= # public domain
UPLOAD_SECRET= # user set password
R2_BASE_FOLDER=all-file #  This is your root directory. You can set it to whatever u want, no spaces.
```

for .gitignore 
```txt

# build output
dist/
# generated types
.astro/

# dependencies
node_modules/

# logs
npm-debug.log*
yarn-debug.log*
yarn-error.log*
pnpm-debug.log*


# environment variables
.env
.env.production

# macOS-specific files
.DS_Store

# jetbrains setting folder
.idea/
.vercel
```

3. `npm install`
4. `npm install @aws-sdk/client-s3 @aws-sdk/s3-request-presigner @astrojs/vercel`

5. Go to ur r2 dashboard and configure everything. 
![ins 1](public/1.png)

6. CORS Policy
```
[
  {
    "AllowedOrigins": [
      "example.com", // Your custom domain here
      "http://localhost:4321"
    ],
    "AllowedMethods": [
      "PUT",
      "GET"
    ],
    "AllowedHeaders": [
      "Content-Type"
    ],
    "ExposeHeaders": [],
    "MaxAgeSeconds": 3000
  }
]
```

7. deploy and start enjoying ur new service 
PS ADD UR DOMAIN
