# Current Catalog Deployment

The catalog uses Vercel frontend/API hosting, Neon PostgreSQL, private Cloudflare R2 photographs, a Workers AI photo-reading gateway and separate hosted baseline date/region inference. The November 1 setup is documented in the application's [hosted guide](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/blob/main/docs/hosted-demo.md).

[Live catalog](https://artifact-webapp-demo.vercel.app) · [Source and local setup](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP) · [Deployment/test evidence](../Sprints/Sprint_5/Testing_Evidence.md)

The hosted photo workflow uses two vision readers and no dedicated OCR engine. Local photo/deep-model demonstrations use different services. Endpoint availability does not establish client acceptance, sustained uptime or verified recovery. Never put environment keys or connection strings in this repository.
