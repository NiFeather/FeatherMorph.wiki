Language files are stored under the `messages` directory in JSON format. Once this plugin gets enabled, it will check these files and update missing translations.

You can edit them like [the one in resource packs](https://minecraft.fandom.com/wiki/Resource_pack#Language), then use `/fm reload message` to apply changes. **Any changes made will keep until someone removed them.** However, you can use the `/fm reload update_message` to forcibly update them ignoring the current changes.

If a language is not supported, you might find out it doesn't exist or it's an empty file. For this situation, you can copy the contents in `en_us.json` to make translations.

If you find out your language is not supported or needs some tweaks, [feel free to contribute your translations!](https://github.com/XiaMoZhiShi/MorphPlugin/pulls)