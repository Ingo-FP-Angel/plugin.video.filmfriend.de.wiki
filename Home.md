# Development

## Bundling the sources as ZIP for release

```
zip -D \
  -x "plugin.video.filmfriend.de/.git/*" \
  -x "plugin.video.filmfriend.de/.idea/*" \
  -x "plugin.video.filmfriend.de/.tokensave/*" \
  -x "plugin.video.filmfriend.de/tests/*" \
  -r plugin.video.filmfriend.de-1.0.4.zip \
  plugin.video.filmfriend.de
```

## Releasing a beta version

This is done manually for now and not uploaded to the Kodinerds Repo.

* Syntax for the version number: 1.1.0~beta1
* Create the ZIP file manually (see above)
* Generate release notes text: `sed -n "/^1.1.0~beta1/, /^v.*/{ /^v.*/!p }" changelog.txt`
* Create the release via https://github.com/Ingo-FP-Angel/plugin.video.filmfriend.de/releases/new
  * Tag: 1.1.0~beta1
  * Branch: the one to create the release from
  * Release title: 1.1.0~beta1
  * Describe the release: paste the changelog from above
  * Upload the ZIP file from above
  * check "Set as a pre-release"
  * uncheck "Set as the latest release"