# Security Policy

## Reporting a vulnerability

If you find a security issue in Topaz API, please report it privately through GitHub's [private vulnerability reporting](https://github.com/bardisty/comfyui-topaz-api/security/advisories/new) rather than opening a public issue.

## API keys

**Topaz API: Video Upscale** reads your Topaz API key from the `TOPAZ_API_KEY` environment variable or `<ComfyUI user dir>/topaz_api_key.txt`. It never stores keys in node widgets, saved workflows, or output metadata.

- The key goes only to `api.topazlabs.com`, in the `X-API-Key` header. The node doesn't follow redirects on those requests, so a redirect can't send the key to another host.
- Video goes up to, and comes back from, the presigned URLs Topaz returns for each job. These requests carry no key, and the node accepts only https URLs for them. The upload doesn't follow redirects either, so your video goes only to the host Topaz named.
- Error messages leave out the presigned URLs, which work as short-lived credentials.

Please don't paste API keys into bug reports or exported workflows.
