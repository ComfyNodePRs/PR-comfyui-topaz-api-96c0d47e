# Changelog

What changed in each Topaz API release, newest first. Each release's [GitHub release page](https://github.com/bardisty/comfyui-topaz-api/releases) shows the same notes, with the list of merged pull requests under them.

## 0.1.0: Topaz Video Upscale, on its own

### Before you update

- If you used **FilmComp: Topaz Video Upscale (own API key)** from FilmComp 0.7.0 or earlier, replace it in saved workflows with **Topaz API: Video Upscale**. The inputs are the same, and so is the key setup: `TOPAZ_API_KEY` or `topaz_api_key.txt` in ComfyUI's user folder.

### New

- **Topaz API: Video Upscale** upscales and restores video through Topaz Labs' cloud Video API with your own key, billed to your Topaz account. It offers the Starlight and Astra generative models, Topaz's twelve Precision models, and Apollo, Chronos and Aion frame interpolation, at 4K, 1440p, 1080p, 2x or source size, encoded as H.265, H.264, ProRes 422 HQ or AV1.
- **Topaz API: Video Upscale** sends your key only to `api.topazlabs.com` and doesn't follow redirects with it. The copy in FilmComp 0.7.0 and earlier followed them, which could send the key to another host.
