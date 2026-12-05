# Unraid templates

Unraid Community Applications templates by arif-banai.

| Template | Image | Guide |
|---|---|---|
| [JMusicBot](jmusicbot.xml) | `ghcr.io/arif-banai/musicbot` | [Run on Unraid](https://arif-banai.github.io/MusicBot/setup/unraid/) |

The JMusicBot template sets the bot token and owner from the template fields. That needs JMusicBot 0.10.0 or
newer. The Spotify fields need 0.11.0 or newer. The template uses the `latest` tag, which is the newest release.

## Install

Once the template is listed in Community Applications, search for **JMusicBot** on the **Apps** tab and install
the one by arif-banai.

To add the template by hand, run this in a terminal on the server, then pick **JMusicBot** from the
**Template** list under **Docker > Add Container**:

```bash
wget -O /boot/config/plugins/dockerMan/templates-user/my-JMusicBot.xml \
  https://raw.githubusercontent.com/arif-banai/unraid-templates/main/jmusicbot.xml
```

## Support

Open an issue on the app's own repository, for example
[arif-banai/MusicBot](https://github.com/arif-banai/MusicBot/issues). Problems with a template itself can go in
this repository's issues.
