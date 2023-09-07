**Chuanhu Chat** is translated to:

- English, by [ina111](https://github.com/ina111)
- Japanese, by [ina111](https://github.com/ina111)
- Korean, by [2p990i9hpral](https://github.com/2p990i9hpral)
- Swedish, by [PedroGruvhagen](https://github.com/PedroGruvhagen)
- Russian, by [bropines](https://github.com/bropines)

> **Note:** <br />
> Our development team will also use translation software and ChatGPT to supplement the translations of corresponding languages when adding or adjusting features. If there is anything inappropriate, welcome to submit issue and pull request.

To translate **Chuanhu Chat** to another language:
- Fork the main branch
- Make a branch for the new translation as follows: `translation-xx_YY` where `xx_YY` is the language code (ex: en_US, ja_JP, ...)
- Add a new localization `.json` file in the `local` folder (You can make a copy of `en_US.json` and rename it to your language code)
- Oh, in fact, there are some strings in the `localization.js` that also need to be translated: <br />
  https://github.com/GaiZhenbiao/ChuanhuChatGPT/blob/main/web_assets/javascript/localization.js
  > **Note:** <br />
  > The language in `.json` locale is determined by terminal environment language and config.json language setting, while the language in `localization.js` locale file is determined by browser language setting.
- Happy translating
- Add your language option notes in `config_example.json`
- Write a pull request on GitHub